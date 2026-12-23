# MOP: etcd Snapshot Backup and Restore (Kubernetes)

## Purpose

Take a restorable etcd snapshot of a kubeadm Kubernetes cluster, store it with the encryption key and certificates needed to use it, and restore the control plane from it when etcd is lost.

> A snapshot without its encryption key is not a backup. With encryption at rest enabled, Secrets in the snapshot are encrypted bytes; the restored API server cannot read them without the key that was in use at snapshot time.

## Prerequisites

- Root/sudo access on a control plane node
- `etcdctl` installed (matching the etcd version)
- Certificate paths (kubeadm default): `/etc/kubernetes/pki/etcd/ca.crt`, `server.crt`, `server.key`
- Off-node backup storage (object storage or backup server) — never store the only copy on the control plane node
- Maintenance window for the restore part

## Part A — Take the snapshot

1. Set the endpoint and certificate variables:

   ```bash
   export ETCDCTL_API=3
   CACERT=/etc/kubernetes/pki/etcd/ca.crt
   CERT=/etc/kubernetes/pki/etcd/server.crt
   KEY=/etc/kubernetes/pki/etcd/server.key
   ```

2. Save the snapshot with a timestamped name:

   ```bash
   etcdctl snapshot save /backup/etcd-snapshot-$(date +%F-%H%M).db \
     --endpoints=https://127.0.0.1:2379 \
     --cacert=$CACERT --cert=$CERT --key=$KEY
   ```

3. Verify the snapshot — do not trust it until status succeeds:

   ```bash
   etcdctl snapshot status /backup/etcd-snapshot-YYYY-MM-DD-HHMM.db --write-out=table
   ```

   Expected: hash, revision, and total keys are shown.

4. Copy the matching recovery material from the same point in time:
   - Encryption configuration and key (for example `/etc/kubernetes/encryption-config.yaml` — path varies by cluster)
   - `/etc/kubernetes/pki/etcd/` certificates
   - `/etc/kubernetes/manifests/` static pod manifests
   - kubeadm/cluster configuration

5. Upload the snapshot off-node. Store the encryption key separately from the snapshot — losing the key makes the snapshot useless; leaking both exposes every Secret.

6. Record in the backup log: date/time, snapshot filename, hash, revision, key version, storage location.

## Part B — Restore (single control plane)

1. Confirm the snapshot file and the matching encryption key/config are available.
2. Stop the API server and etcd static pods by moving their manifests:

   ```bash
   mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
   mv /etc/kubernetes/manifests/etcd.yaml /tmp/
   ```

   Wait until both containers are gone (`crictl ps` or `docker ps`).

3. Back up the current (broken) data directory before touching it:

   ```bash
   mv /var/lib/etcd /var/lib/etcd-broken-$(date +%F-%H%M)
   ```

4. Restore the snapshot into a new data directory:

   ```bash
   ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
     --data-dir=/var/lib/etcd
   ```

5. Confirm the encryption configuration/key on the node is the version from snapshot time. If the key was rotated after the snapshot, restore the old key material first.
6. Put the manifests back:

   ```bash
   mv /tmp/etcd.yaml /etc/kubernetes/manifests/
   mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
   ```

7. Wait for the static pods to come up, then verify:

   ```bash
   kubectl get nodes
   kubectl get pods -A
   kubectl get secret -A   # Secrets must be readable
   ```

   Expected: node Ready, control plane pods Running, Secrets readable. If Secrets fail to decrypt, the encryption key does not match the snapshot — stop and fix the key before proceeding.

## Part C — Restore (HA control plane, 3 etcd members)

1. Restore the same snapshot on every member; do not mix snapshots.
2. Rebuild membership with `--initial-cluster`, `--initial-cluster-token`, and `--initial-advertise-peer-urls` per the etcd disaster recovery procedure.
3. Start etcd on all members, then the API servers.
4. Verify quorum (`etcdctl endpoint health --cluster`) and run the Part B verification steps.

## Part D — Restore rehearsal (quarterly)

1. Restore the latest snapshot into a test cluster or VM.
2. Verify: node Ready, workloads start, a known Secret is readable.
3. Record the restore duration (RTO) and any missing material.
4. Fix gaps in Part A before the next backup cycle.

## Rollback

If the restore fails, move the manifests out again, remove the restored `/var/lib/etcd`, move `/var/lib/etcd-broken-*` back into place, and return the manifests. The cluster returns to its pre-restore state for further diagnosis.

## Common mistakes

- Storing the snapshot only on the control plane node.
- Backing up the snapshot without the encryption key/config.
- Rotating the encryption key and discarding the old key while old snapshots still exist.
- Trusting a cron job without checking `snapshot status`.
- Never rehearsing a restore.

## References

- Kubernetes: Operating etcd clusters — https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/
- etcd: Disaster recovery — https://etcd.io/docs/latest/op-guide/recovery/
- Kubernetes: Encrypting Secret Data at Rest — https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/
