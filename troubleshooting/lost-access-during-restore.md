# Incident — Lost Credentials During a Restore Test

## Symptom

During Project 05, the passwords for the Proxmox host, the restored Ubuntu copy and Kali were not available. A later SSH login to the restored server also failed with `Permission denied`.

## Investigation

Console access was available for all three systems, so their passwords could be reset locally.

For the SSH failure, the server log was checked:

```bash
sudo journalctl -u ssh --no-pager
```

It contained `Invalid user` entries.

## Root cause

- The passwords had not been stored in a password manager.
- The SSH failure was a mistyped username, not a wrong password or a faulty restore.

## Resolution

- Reset the passwords from the console using the GRUB and recovery boot options. Kali's rescue mode was unusable because its root account is locked, so it was booted with `init=/bin/bash` instead.
- Repeated the SSH login with the correct username.

## Validation

Console logins worked on each system, and SSH from Kali to the restored server succeeded.

## Prevention

- Store administrator credentials in a password manager, separate from the systems they unlock.
- Read the server log before assuming a password is wrong.
- Treat console access as privileged, because it allows a password reset.
