# 🔐 Production MongoDB EBS Encryption Plan
### Zero Downtime | 3-Node Replica Set | 1.4TB per Node

> **Cluster:** `rs0` | **Region:** `ap-south-1` | **Strategy:** Oplog-based sync (no full resync)


## PRE-REQUISITES

### Step 0.1 — Verify RS Health
**What:** Check all 3 nodes are healthy before starting anything.
**Why:** Never start encryption if any node is unhealthy — it can cause data loss.
**Action:** Run `rs.status()` on PRIMARY — all nodes must show `health: 1` and either `PRIMARY` or `SECONDARY` state.

### Step 0.2 — Resize Oplog to 10GB on All 3 Nodes
**What:** Increase the oplog size from default to 10GB on each node.
**Why:** 1.4TB data means a lot of write operations. A larger oplog gives the new encrypted node more time window to sync without falling behind. If oplog is too small, the new node may miss operations and need a full resync.
**Action:** Run `db.adminCommand({ replSetResizeOplog: 1, size: Double(10240) })` on each node and verify with `rs.printReplicationInfo()`.

---

## PHASE 1 — Encrypt Both Secondaries

> **Why secondaries first?** Secondaries don't serve writes so there is zero impact on the application. We can safely snapshot and replace them one at a time while the Primary keeps serving traffic.

---

### Step 1 — fsyncLock on Secondary-0 and Secondary-1
**What:** Lock both secondaries against new write operations temporarily.
**Why:** `fsyncLock()` flushes all pending data from memory to disk and pauses writes. This ensures the snapshot we take in Step 2 is 100% consistent — no partial writes, no corruption.
**Action:** SSH into each secondary and run `db.fsyncLock()` in mongosh. You will see `"info": "now locked against writes"` in the response.
**Duration:** Only a few seconds — unlock immediately after snapshot is triggered.

---

### Step 2 — Create EBS Snapshot of Secondary-0 and Secondary-1 Volumes
**What:** Take a point-in-time snapshot of the EBS volume attached to each secondary.
**Why:** This snapshot is the source of truth — it contains all MongoDB data up to the moment of the lock. We will use this to create an encrypted copy.
**Action:** Run `aws ec2 create-snapshot` for `volume-id` (Secondary-0) and `volume-id` (Secondary-1). Note both Snapshot IDs.

---

### Step 3 — fsyncUnlock Immediately on Both Secondaries
**What:** Release the write lock on both secondaries.
**Why:** The lock must be released as fast as possible. Keeping it on too long causes the secondary to fall behind the primary (replication lag). As soon as the snapshot is triggered in AWS, unlock immediately.
**Action:** Run `db.fsyncUnlock()` on each secondary. You will see `"info": "unlock completed"`.

---

### Step 4 — Wait for Both Snapshots to Complete
**What:** Poll AWS until both original snapshots reach `State: completed` and `Progress: 100%`.
**Why:** We cannot copy a snapshot that has not finished yet. The copy in Step 5 requires the source snapshot to be fully complete.
**Action:** Run `aws ec2 wait snapshot-completed` for both snapshot IDs. This may take 10-30 minutes for 1.4TB volumes.

---

### Step 5 — Copy Both Snapshots With Encryption Enabled
**What:** Create an encrypted copy of each completed snapshot using AWS KMS.
**Why:** AWS does not allow direct encryption of an existing EBS volume. The only way to encrypt data is to copy the snapshot with the `--encrypted` flag. This produces a brand new snapshot that is fully encrypted at rest.
**Action:** Run `aws ec2 copy-snapshot --encrypted --kms-key-id alias/aws/ebs` for each snapshot. Note both new encrypted Snapshot IDs.

---

### Step 6 — Wait for Both Encrypted Snapshots to Complete
**What:** Poll AWS until both encrypted snapshots reach `State: completed`.
**Why:** The AMI registration in Step 7 requires the snapshot to be fully ready. Starting this before completion will cause an error.
**Action:** Run `aws ec2 wait snapshot-completed` for both encrypted snapshot IDs.

---

### Step 7 — Register New AMI From Each Encrypted Snapshot
**What:** Create a bootable Amazon Machine Image from each encrypted snapshot.
**Why:** To launch a new EC2 instance with an encrypted volume, we need an AMI that references the encrypted snapshot. This AMI is what we use to launch the replacement servers.
**Action:** Run `aws ec2 register-image` with `--architecture arm64` and the encrypted snapshot ID for each secondary. Note both AMI IDs.

---

### Step 8 — Launch New Encrypted EC2 for Secondary-0
**What:** Start a new EC2 instance using the encrypted AMI created for Secondary-0.
**Why:** This new instance will replace the old unencrypted Secondary-0. It boots with an encrypted EBS volume (gp3, 1440GB) containing the same data.
**Action:** Run `aws ec2 run-instances` with `instance-type t4g.2xlarge`, `subnet-cc7f13b7`, `sg-id`, and the Secondary-0 encrypted AMI. Note new Instance ID and Private IP.

---

### Step 9 — Launch New Encrypted EC2 for Secondary-1
**What:** Start a new EC2 instance using the encrypted AMI created for Secondary-1.
**Why:** Same reason as Step 8 — this replaces the old unencrypted Secondary-1 with an encrypted one.
**Action:** Run `aws ec2 run-instances` with `instance-type t4g.2xlarge`, `subnet-dfa9f393`, `sg-0c9b049a07440914f`, and the Secondary-1 encrypted AMI. Note new Instance ID and Private IP.

---

### Step 10 — Delete local.* Files on Both New Instances
**What:** SSH into each new instance, stop MongoDB, delete the `local.*` files from `/var/lib/mongodb/`, then restart MongoDB.
**Why:** This is the key step for oplog-based sync. The `local` database contains the replica set identity and oplog of the old node. By deleting it, we tell MongoDB "this is a fresh node — sync from the PRIMARY using oplog only." Without this step, MongoDB would attempt a full 1.4TB initial sync which could take many hours.
**Action:**
```
sudo systemctl stop mongod
sudo rm /var/lib/mongodb/local.*
sudo systemctl start mongod
```

---

### Step 11 — Add Both New Nodes to Replica Set From PRIMARY
**What:** Register both new encrypted instances as members of the `rs0` replica set.
**Why:** Until we add them to the RS, MongoDB on the new nodes is running in standalone mode. Adding them makes them official replica set members and starts replication.
**Action:** On PRIMARY, run `rs.add({ host: '<new-ip>:27017', priority: 0, votes: 1 })` for Secondary-0 and `rs.add({ host: '<new-ip>:27017', priority: 0, votes: 0 })` for Secondary-1. Keep `priority: 0` so they cannot accidentally become PRIMARY during sync.

---

### Step 12 — Wait for Oplog Sync — Lag Must Be 0 Seconds on Both
**What:** Monitor replication lag until both new nodes are fully caught up with the PRIMARY.
**Why:** We must not remove the old secondaries until the new ones have all the data. If we remove old nodes while new ones are still syncing, we risk data loss and RS instability. Since we deleted `local.*`, this sync will be fast — only oplog operations since the snapshot.
**Action:** Run `rs.printSecondaryReplicationInfo()` repeatedly until both new nodes show `0 secs (0 hrs) behind the primary`.

---

### Step 13 — Remove Old Secondary-0 From Replica Set
**What:** Formally remove the old unencrypted Secondary-0 from `rs0`.
**Why:** The new encrypted Secondary-0 is now fully synced and ready. The old unencrypted node is no longer needed. Removing it from RS ensures no traffic or replication goes to it.
**Action:** On PRIMARY, run `rs.remove('mongo.secondary.0.prod.internal:27017')`.

---

### Step 14 — Remove Old Secondary-1 From Replica Set
**What:** Formally remove the old unencrypted Secondary-1 from `rs0`.
**Why:** Same reason as Step 13 — new encrypted node is ready, old one is redundant.
**Action:** On PRIMARY, run `rs.remove('mongo.secondary.1.prod.internal:27017')`.

---

### Step 15 — Update Route 53 DNS for Secondary-0 and Secondary-1
**What:** Update the internal DNS records to point to the new encrypted instance IPs.
**Why:** Applications and other RS members reference secondaries by DNS name. Updating DNS ensures all traffic automatically routes to the new encrypted nodes without any application config changes.
**Action:** Run `aws route53 change-resource-record-sets` to update `mongo.secondary.0.prod.internal` and `mongo.secondary.1.prod.internal` to the new IPs.

---

### Step 16 — Terminate Old Secondary-0 and Secondary-1 Instances
**What:** Permanently delete the old unencrypted Secondary-0 and Secondary-1 EC2 instances.
**Why:** Old instances are no longer in the RS, no longer serving traffic, and contain unencrypted data. They must be terminated to complete the encryption migration.
**Action:** Run `aws ec2 terminate-instances` for `instance-id` and `instance-id`. Wait 24-48 hours before terminating as a safety buffer.

---

### Step 17 — Verify RS Healthy With 3 Nodes
**What:** Confirm the replica set is back to full health with all 3 nodes visible and healthy.
**Why:** Before touching the PRIMARY in Phase 2, we must confirm the RS is stable. If any node shows unhealthy here, stop and fix it before proceeding.
**Action:** Run `rs.status()` — must show PRIMARY + 2 SECONDARY nodes all with `health: 1`.

---

## PHASE 2 — Encrypt Primary

> **Why after secondaries?** The Primary serves all writes. We can only safely replace it after the secondaries are encrypted and healthy, and after we elect a new PRIMARY from the encrypted nodes via `rs.stepDown()`.

---

### Step 18 — Update RS Priorities on New Encrypted Secondaries
**What:** Change the priority of both new encrypted secondaries from `0` to `1` in the RS config.
**Why:** Currently both new secondaries have `priority: 0` which means they can NEVER become PRIMARY — `rs.stepDown()` will fail because there is no eligible node to take over. We must give at least one secondary `priority >= 1` so it can be elected as the new PRIMARY when the current Primary steps down.
**Action:** Run `rs.reconfig()` on PRIMARY updating `priority: 1` for both new encrypted secondaries.

---

### Step 19 — Verify Replication Lag = 0 on Both Secondaries
**What:** Confirm both secondaries are fully caught up with zero lag before stepdown.
**Why:** `rs.stepDown()` without force only works when at least one secondary is fully caught up. If lag is not 0, stepdown will fail with an error. This check prevents that.
**Action:** Run `rs.printSecondaryReplicationInfo()` — both nodes must show `0 secs (0 hrs) behind the primary`.

---

### Step 20 — rs.stepDown() on PRIMARY — Smooth, No Force
**What:** Ask the current PRIMARY to voluntarily step down and trigger an election.
**Why:** We cannot snapshot the Primary while it is actively serving writes at full capacity without impacting the application. By stepping it down to SECONDARY, it stops accepting writes, a new PRIMARY is elected from the encrypted secondaries, and we can safely snapshot the old Primary.
**Action:** Run `rs.stepDown(120)` — the `120` gives 120 seconds for a new PRIMARY to be elected. No force flag needed since priorities and lag are correct.

---

### Step 21 — Verify New PRIMARY Elected From Encrypted Nodes
**What:** Confirm one of the new encrypted secondaries has been elected as the new PRIMARY.
**Why:** We must verify the election succeeded before proceeding. The application is now writing to an encrypted node. The old Primary is now a Secondary and safe to snapshot.
**Action:** Run `rs.status()` — one of the new encrypted nodes must show `PRIMARY`, old `IP` must show `SECONDARY`.

---

### Step 22 — fsyncLock on Old Primary (Now Secondary)
**What:** Lock the old Primary (now acting as Secondary) against writes.
**Why:** Even as a Secondary, the node is still receiving replication operations from the new PRIMARY. `fsyncLock()` flushes everything to disk and pauses replication writes, ensuring a crash-consistent snapshot.
**Action:** SSH into `172.31.35.162` and run `db.fsyncLock()`.

---

### Step 23 — Create EBS Snapshot of Old Primary Volume
**What:** Take a point-in-time snapshot of the old Primary EBS volume `volume-id`.
**Why:** This 1440GB snapshot contains all production data. It is the source for creating the new encrypted Primary node.
**Action:** Run `aws ec2 create-snapshot` for `volume-id`. Note the Snapshot ID.

---

### Step 24 — fsyncUnlock Immediately on Old Primary
**What:** Release the write lock on the old Primary.
**Why:** The old Primary is now a Secondary — keeping it locked causes replication lag and RS instability. Release immediately after the snapshot is triggered.
**Action:** Run `db.fsyncUnlock()` on the old Primary node.

---

### Step 25 — Wait for Snapshot to Complete
**What:** Poll AWS until the old Primary snapshot reaches `State: completed`.
**Why:** Cannot copy an incomplete snapshot. Must wait for 100% before proceeding.
**Action:** Run `aws ec2 wait snapshot-completed` for the snapshot ID from Step 23.

---

### Step 26 — Copy Snapshot With Encryption Enabled
**What:** Create an encrypted copy of the completed Primary snapshot.
**Why:** Same reason as Step 5 — AWS requires a copy operation to enable encryption on a snapshot.
**Action:** Run `aws ec2 copy-snapshot --encrypted --kms-key-id alias/aws/ebs`. Note new encrypted Snapshot ID.

---

### Step 27 — Wait for Encrypted Snapshot to Complete
**What:** Poll AWS until the encrypted Primary snapshot is fully ready.
**Why:** AMI registration in Step 28 requires the snapshot to be complete.
**Action:** Run `aws ec2 wait snapshot-completed` for the encrypted snapshot ID.

---

### Step 28 — Register New AMI From Encrypted Primary Snapshot
**What:** Create a bootable AMI from the encrypted Primary snapshot.
**Why:** The new Primary EC2 instance will be launched from this AMI, ensuring it boots with an encrypted 1440GB EBS volume.
**Action:** Run `aws ec2 register-image` with `--architecture arm64`, `--instance-type r6g.8xlarge` specs, and the encrypted snapshot ID. Note AMI ID.

---

### Step 29 — Launch New Encrypted EC2 for Primary
**What:** Start a new EC2 instance using the encrypted Primary AMI.
**Why:** This will become the new permanent Primary node with an encrypted volume. Must use `r6g.8xlarge` to match the original Primary instance type.
**Action:** Run `aws ec2 run-instances` with `instance-type`, `subnet`, `sg`, and the encrypted Primary AMI. Note new Instance ID and Private IP.

---

### Step 30 — Delete local.* on New Primary Instance
**What:** Stop MongoDB, delete `/var/lib/mongodb/local.*`, restart MongoDB on the new Primary instance.
**Why:** Same reason as Step 10 — deletes the old RS identity and oplog so MongoDB performs oplog-only sync instead of a full 1.4TB initial sync when joining the RS.
**Action:**
```
sudo systemctl stop mongod
sudo rm /var/lib/mongodb/local.*
sudo systemctl start mongod
```

---

### Step 31 — Add New Primary Node to RS With Highest Priority
**What:** Add the new encrypted instance to `rs0` with `priority: 2` and `votes: 1`.
**Why:** Setting `priority: 2` (higher than existing members at `priority: 1`) ensures this node will naturally become PRIMARY once it is fully synced. It joins as SECONDARY first, syncs via oplog, then wins the next election automatically.
**Action:** On current PRIMARY, run `rs.add({ host: '<new-primary-ip>:27017', priority: 2, votes: 1 })`.

---

### Step 32 — Wait for Oplog Sync — Lag Must Be 0 Seconds
**What:** Monitor the new Primary node until its replication lag reaches 0 seconds.
**Why:** Must be fully caught up before we remove the old Primary or trigger an election. If we rush this step, the new node becomes PRIMARY with stale data.
**Action:** Run `rs.printSecondaryReplicationInfo()` until new node shows `0 secs (0 hrs) behind the primary`.

---

### Step 33 — Remove Old Primary From Replica Set
**What:** Remove old unencrypted Primary `IP` from `rs0`.
**Why:** New encrypted node is fully synced and ready. Old unencrypted Primary is no longer needed in the RS. Removing it triggers a new election — the new node with `priority: 2` wins and becomes PRIMARY.
**Action:** On current PRIMARY, run `rs.remove('mongo.primary.prod.internal:27017')`.

---

### Step 34 — Update Route 53 DNS for Primary
**What:** Update `mongo.primary.prod.internal` DNS record to point to the new encrypted Primary IP.
**Why:** Applications use the DNS name to connect to MongoDB. Updating DNS ensures all connections automatically route to the new encrypted Primary. No application restart or config change needed.
**Action:** Run `aws route53 change-resource-record-sets` to update `mongo.primary.prod.internal` to the new IP.

---

### Step 35 — Terminate Old Primary Instance
**What:** Permanently delete the old unencrypted Primary EC2 instance `instance-id`.
**Why:** Old Primary is out of RS, DNS no longer points to it, and it holds unencrypted data. Must be terminated to complete the migration. Keep it stopped (not terminated) for 24-48hrs as rollback buffer.
**Action:** Run `aws ec2 terminate-instances` for `instance_id`.

---

### Step 36 — Verify All 3 Volumes Are Encrypted
**What:** Check AWS that all 3 new EBS volumes show `Encrypted: true`.
**Why:** Final confirmation that the encryption migration completed successfully for all nodes.
**Action:** Run `aws ec2 describe-volumes` for all 3 new instance IDs — all must show `"Encrypted": true`.

---

### Step 37 — Verify RS Fully Healthy
**What:** Final RS health check — all 3 nodes healthy, correct roles, zero lag.
**Why:** Confirms the production cluster is stable, encrypted, and fully operational with zero downtime achieved.
**Action:** Run `rs.status()` — must show 1 PRIMARY + 2 SECONDARY all with `health: 1`. Run `rs.printSecondaryReplicationInfo()` — both secondaries must show `0 secs behind`.

---

## Summary Flow

```
PRE-REQ  →  RS health check + Oplog resize to 10GB (all 3 nodes)

PHASE 1  →  fsyncLock both secondaries
         →  Snapshot both secondary volumes
         →  fsyncUnlock both immediately
         →  Copy both snapshots with encryption
         →  Register 2 new encrypted AMIs
         →  Launch 2 new encrypted EC2 instances
         →  Delete local.* on both (triggers oplog sync)
         →  Add both to RS (priority:0)
         →  Wait for lag = 0 on both
         →  Remove both old secondaries from RS
         →  Update Route 53 DNS for both secondaries
         →  Terminate old secondary instances
         →  Verify RS healthy ✅

PHASE 2  →  Update secondary priorities to 1 (enable election)
         →  Verify lag = 0 on both secondaries
         →  rs.stepDown(120) — smooth election
         →  Verify new PRIMARY elected from encrypted node
         →  fsyncLock old Primary (now Secondary)
         →  Snapshot old Primary volume
         →  fsyncUnlock immediately
         →  Copy snapshot with encryption
         →  Register new encrypted AMI
         →  Launch new encrypted r6g.8xlarge EC2
         →  Delete local.* (triggers oplog sync)
         →  Add to RS (priority:2 — will win election)
         →  Wait for lag = 0
         →  Remove old Primary from RS
         →  Update Route 53 DNS for primary
         →  Terminate old Primary instance
         →  Verify all 3 volumes Encrypted: true ✅
         →  Verify RS fully healthy ✅
```

---

## Final State

| Node | Before | After |
|---|---|---|
| Primary | `IP` ❌ Unencrypted | New IP ✅ Encrypted |
| Secondary-0 | `IP` ❌ Unencrypted | New IP ✅ Encrypted |
| Secondary-1 | `IP` ❌ Unencrypted | New IP ✅ Encrypted |
| App Config | No change needed | DNS names stay same ✅ |
| Downtime | — | Zero ✅ |
