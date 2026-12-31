# Project 05 — Backup and Disaster Recovery

## Objective

Back up the Ubuntu server, prove the backup works by restoring it, keep a copy off the host, and automate a nightly backup with a retention limit.

A backup was only counted as good once it had been restored, booted and logged in to.

## Environment

| System | Role | Lab address |
|---|---|---:|
| Proxmox host | Hypervisor and backup storage | `192.168.0.100` |
| Ubuntu `lab-srv01` (VM 103) | Server being protected | `192.168.1.10` |
| Restored copy (VM 903) | Temporary test VM, since deleted | `192.168.1.104` |
| Kali Linux | SSH test client | `192.168.1.100` |
| MacBook Pro | Off-host backup copy | — |

The host has one physical SSD. VM snapshots and local backups both sit on it, so neither survives that drive failing.

## Implementation

**1. Manual backup** on the Proxmox host, with the VM stopped for a consistent copy:

```bash
vzdump 103 --storage local --mode stop --compress zstd
```

**2. Restore to a separate VM**, leaving the original untouched:

```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-103-2026_12_16-15_09_12.vma.zst 903 --storage local-lvm --unique 1
```

`--unique` gives the copy a new MAC address, so it cannot clash with the original on the network.

**3. Off-host copy** to the MacBook, compared with the original using SHA-256.

**4. Nightly job** at 02:00:

```bash
pvesh create /cluster/backup --vmid 103 --storage local --schedule "02:00" --mode snapshot --compress zstd --prune-backups keep-last=3,keep-weekly=2 --enabled 1
```

## Results

| Measure | Result |
|---|---|
| Backup time | 31 seconds |
| Backup size | 1.63 GB from a 20 GB virtual disk |
| Restore time | 40.8 seconds, before boot and login checks |
| Copy to MacBook | About 4 minutes 18 seconds; SHA-256 matched |
| Scheduled backups created | 17 and 31 December 2026, both at 02:00 |

### Checks on the restored server

- It booted with the hostname `lab-srv01`
- Users `aisha` and `omar` were in the correct groups
- Shared directories kept their ownership and setgid permissions
- SSH was running, and a login from Kali succeeded

## Finding: 13 missed backups

The backup folder had nothing from 18 to 30 December. The boot history showed the host had been powered off from the evening of 17 December until the evening of 30 December, so 13 nightly runs never happened.

The job itself was healthy. The real problem was that nothing reported the gap, and it was only found by a manual check.

## Recovery decisions

- **Restoring for real:** if the original server is gone, restore without `--unique`. The server keeps its MAC address, so the pfSense reservation gives it `192.168.1.10` again.
- **Testing beside the original:** use `--unique`. The copy received `192.168.1.104` because the reservation belongs to the original MAC address.
- **Data loss:** with the host running, up to about 24 hours of changes can be lost. If the SSD fails, recovery goes back to the newest copy stored off the host.
- **Retention:** at about 1.7 GB a night, unlimited backups would fill the free space in roughly a month. That storage shares a volume with Proxmox itself, so a full disk would affect the host as well as the backups.

## Limitations and next steps

- [ ] Confirm that retention removes the oldest backup once a fourth exists
- [ ] Alert when the newest backup is more than a day old
- [ ] Copy new backups off the host automatically; this is currently manual
- [ ] Add an off-site copy

## Security considerations

- A backup contains the whole server, including password hashes, so it needs the same protection as the server.
- Backup files, credentials and full checksums are not stored in this repository.

## Troubleshooting

Access problems met during the project are recorded in [Lost credentials during a restore test](../../troubleshooting/lost-credentials-during-restore.md).

## What I learned

- Why a snapshot on the same disk is not a backup
- How to prove a backup by restoring and testing it
- How MAC addresses and DHCP reservations affect a restored server
- How a retention limit protects the host as well as the backups
- Why a scheduled job needs monitoring, even when it is configured correctly
