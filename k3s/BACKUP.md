# k3s backups (#53)

What can't be rebuilt from git, and where its copies live. Everything in `k8s/apps/` is rebuilt by ArgoCD;
this page covers what isn't.

| What | Where (on the VMs) | Copy 1 | Copy 2 |
|---|---|---|---|
| Cluster state (etcd) | `/var/lib/rancher/k3s/server/db/` on k3s01–03; k3s snapshots it to `db/snapshots/` every 12 h, keeping 5 | nightly vzdump → `fenway-pbs` | weekly vzdump → `boston-backups` |
| CAs and keys | inside etcd, encrypted with the server token (also `server/tls/` on disk) | same | same |
| **Server token** | `/var/lib/rancher/k3s/server/token` | Vaultwarden, by hand | none: it never changes |
| PVC data (`local-path`) | `/var/lib/rancher/k3s/storage/pvc-*` on whichever node holds it | nightly vzdump → `fenway-pbs` | weekly vzdump → `boston-backups` |

fenway is on pve01's own SSD: good for "I broke it", useless if pve01 dies. boston is the proxmox host's disk,
another machine, so it covers a dead pve01 (boston has no redundancy of its own: see agent-bus thread 008).

**Status 2026-10-03:** both jobs exist (`bin/pve01 jobs`); split into one job per VM on #94. The first fenway copy of 201–203 finished at 04:18. The weekly boston job can't write yet: pve01 mounts boston read-only (#57). Token in Vaultwarden and the restore test: still open.

## 1. The backup jobs (Brandon, root on pve01, once)
One job per VM, staggered, with a bandwidth cap (#94). Never snapshot all three etcd members at once: they share
one DRAM-less SSD with the PBS datastore, and on 2026-12-01 the back-to-back 201/202/203 snapshots starved etcd of
fsyncs until k3s01 lost leader election and Rancher went down. One member at a time leaves two healthy for quorum.
```bash
B='--storage fenway-pbs --mode snapshot --bwlimit 51200 --enabled 1 --notes-template {{guestname}}'   # 50 MiB/s
pvesh create /cluster/backup --id k3s-nightly-fenway-201 --schedule '02:30' --vmid 201 $B
pvesh create /cluster/backup --id k3s-nightly-fenway-202 --schedule '02:45' --vmid 202 $B
pvesh create /cluster/backup --id k3s-nightly-fenway-203 --schedule '03:00' --vmid 203 $B
W='--storage boston-backups --mode snapshot --compress zstd --prune-backups keep-last=2 --bwlimit 51200 --enabled 1 --notes-template {{guestname}}'
pvesh create /cluster/backup --id k3s-weekly-boston-201 --schedule 'sun 03:30' --vmid 201 $W
pvesh create /cluster/backup --id k3s-weekly-boston-202 --schedule 'sun 03:50' --vmid 202 $W
pvesh create /cluster/backup --id k3s-weekly-boston-203 --schedule 'sun 04:10' --vmid 203 $W
pvesh delete /cluster/backup/k3s-nightly-fenway   # the old all-three jobs; their backups stay on the storage
pvesh delete /cluster/backup/k3s-weekly-boston
cat /etc/pve/jobs.cfg                  # six k3s-* jobs, one vmid each, bwlimit 51200
```
- The nightly copies are incremental (about 2.3 GiB read each, ~97% reused), so 50 MiB/s is under a minute per VM
  and 15 minutes apart is plenty of room. The weekly boston copies are full reads, hence 20 minutes apart.
- How to tell it worked: the k3s journal's nightly 09:xx UTC burst of etcd `apply request took too long` lines
  (20–50 a night before the change, 3,635 on 2026-12-01) shrinks, `systemctl show k3s -p NRestarts` stays put,
  and `argocd-repo-server` stops gaining restarts. Peter checks it for a week and records it on #94.
- fenway already prunes to the last 3 per VM (PBS `fenway-prune`, PVE01.md step 6), so the nightly job sets no pruning of its own.
- The VMs have no qemu-guest-agent (`systemctl is-active qemu-guest-agent`: inactive), so a snapshot backup is
  crash-consistent, like pulling the plug. etcd copes with that, and the k3s snapshot files inside are complete copies anyway.
- Size: each VM uses about 5 GB of its 40 GB disk (k3s01 `df /`: 4.9G). Expect a few GB per VM after zstd.

Check (Peter): `bin/pve01 jobs`, `bin/pve01 vzdump-logs`.

If fenway backups fail with `fingerprint … not verified`, PBS's certificate changed (the Tailscale cert, #48). Fix: `pvesm set fenway-pbs --fingerprint <sha256 of /etc/proxmox-backup/proxy.pem>`.

## 2. The server token (Brandon, once)
k3s keeps its CAs in etcd, encrypted with this token, so **restoring a snapshot without it means a new cluster**.
It's the one secret here worth a password-manager entry. On k3s01:
```bash
sudo cat /var/lib/rancher/k3s/server/token
```
Paste it into Vaultwarden as **"k3s server token (k3s01–03)"**. Peter never reads it.

## 3. Restore test (Peter, after the first backup)
k3s01's latest fenway backup is restored to a scratch VMID (291), with its NIC unplugged so it can't join the live
cluster or take 10.0.0.201. It should boot, and `k3s etcd-snapshot list` should show the snapshots. Then it's
destroyed (Brandon). The result is recorded on #53, with the date. Never run it alongside VM 901 (pve01 has 15 GiB).

## Rebuilding from scratch (outline; the runbook is #54)
1. Restore 201–203 from the newest backup (`qmrestore`, or from the PVE UI under the storage).
2. If only etcd is lost: on k3s01, `k3s server --cluster-reset --cluster-reset-restore-path=<snapshot> --token <token>`,
   then rejoin k3s02/03 (`k3s/join-server.sh`).
