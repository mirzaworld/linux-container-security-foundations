# Linux System Setup, Hardening and Access Control
> Built an Ubuntu Server VM with full-disk encryption, created administrator and standard accounts, enforced least-privilege file access with ACLs, verified the controls by testing them as a standard user, reviewed authentication logs, applied security updates, and protected a directory with eCryptfs.

| | |
|---|---|
| **Domain** | Operating system security, system administration, access control |
| **Environment** | Ubuntu Server 24.04 LTS (arm64) virtual machine under UTM on macOS |
| **Tools** | `adduser`, `usermod`, `groupadd`, `chmod`, `setfacl` / `getfacl`, `ls -l`, `grep` on `/var/log/auth.log`, `apt`, `mount -t ecryptfs`, `umount` |
| **Frameworks** | NIST SP 800-53 AC-2, AC-3, AC-6, AU-2, AU-6, SI-2, SC-28; CIS Ubuntu Linux Benchmark (account management, logging, patching, file permissions) |

## Executive summary
A Linux server VM was built with full-disk encryption and used to demonstrate a complete access-control lifecycle: account creation, least-privilege permissions, verification by a standard user, audit log review, patching and at-rest protection of a directory. Each control was tested for its expected outcome, including the cases that were expected to fail. The standard user could read the shared file but could not create or delete files in the directory, and the encrypted directory was unreadable without its mount, even for root.

## Objectives and scope
- Install and harden a Linux server VM with encryption at install time.
- Create separate administrator and standard accounts.
- Apply directory-level access control and prove it with negative tests.
- Review authentication events and keep the system patched.
- Protect a directory with eCryptfs and show that plaintext is unavailable when unmounted.

Scope: one VM on a local hypervisor, built for this work.

## Methodology
1. **Install.** Installed UTM on macOS and booted the Ubuntu Server image with the installer's LVM encryption option enabled. This is the full-disk encryption step in the test.
2. **Verify login.** Confirmed the first boot prompt and a successful login.
3. **Create accounts.** Created two administrator accounts (both added to a `superusers` group) and one standard account:
   ```bash
   sudo adduser <admin-1>
   sudo groupadd superusers
   sudo usermod -aG superusers <admin-1>
   getent group superusers
   ```
4. **Set directory access.** Created a directory owned by an administrator, with group `superusers` and mode `770`. Granted the standard account read and execute access with an ACL:
   ```bash
   sudo chgrp superusers /home/<admin-1>/<shared-dir>
   sudo chmod 770 /home/<admin-1>/<shared-dir>
   sudo setfacl -m u:<standard-user>:rx /home/<admin-1>/<shared-dir>
   sudo setfacl -d -m g:superusers:rwx /home/<admin-1>/<shared-dir>
   getfacl /home/<admin-1>/<shared-dir>
   ```
5. **Positive and negative tests.** As the administrator, created a text file in the directory and checked its permissions. As the standard user, attempted to read (expected to succeed), write a new file (expected to fail) and delete the file (expected to fail).
6. **Audit review.** Searched `/var/log/auth.log` for `sudo` and session events:
   ```bash
   sudo grep -E "Accepted|FAILED|session opened| sudo" /var/log/auth.log | tail -n 40
   ```
7. **Patch.** Refreshed package indexes and applied all pending updates:
   ```bash
   sudo apt update
   sudo apt full-upgrade -y
   ```
8. **Encrypt a directory.** Installed `ecryptfs-utils` and mounted a directory with AES, a 32-byte key and default options. Wrote a file while mounted, unmounted the directory, and tested access as the user and as root:
   ```bash
   sudo apt install -y ecryptfs-utils
   sudo mount -t ecryptfs ~/<vault> ~/<vault>
   sudo umount ~/<vault>
   ```

## Findings and results

| # | Test | Expected | Observed (from the original writeup) |
|---|---|---|---|
| 1 | Two administrator accounts and one standard account | Separate roles | Created and listed |
| 2 | Directory permissions for admin and standard user | Admin rwx, standard r-x | Set with `chmod` and `setfacl`, verified with `getfacl` |
| 3 | Standard user reads an admin file | Allowed | Succeeded |
| 4 | Standard user creates a file in the directory | Denied | Denied, no write permission |
| 5 | Standard user deletes a file | Denied | Denied, no write permission |
| 6 | Login events in auth log | Visible | Authentication and sudo events present |
| 7 | Patch run | Repositories refreshed and updates applied | Command run as documented (Figure 2) |
| 8 | Read a file in a mounted eCryptfs directory | Plaintext | Readable |
| 9 | Read the same file after unmount | Unreadable | Ciphertext or error |
| 10 | Root reads the file after unmount | Unreadable | Not accessible without the mount |

The positive and negative results match the expected outcomes for each test.

![Ubuntu installer storage configuration with encryption](assets/ubuntu-installer-summary.png)
*Figure 1. Installer summary with the LVM encryption option used for full-disk encryption.*

![Security updates applied](assets/apt-update-full-upgrade.png)
*Figure 2. Repository refresh and full upgrade.*

*Evidence note: the remaining screenshots (account listings, ACL and permission output, auth-log and eCryptfs output) are withheld from this public copy because they show the author's name in account names and file contents, and one shows a typed credential. The results in the table are taken from the original writeup. The terminal recording is also withheld for the same reason.*

## Detection and mitigation
- **Detection:** review `/var/log/auth.log` for `FAILED` logins and unexpected `sudo` use. Forward it to a central collector where one exists. Audit ACLs with `getfacl -R` on shared paths. Confirm that unattended security updates are enabled.
- **Mitigation:**
  - Least privilege: standard accounts get read-only ACL entries. Write access goes through a group that is granted deliberately.
  - Separate administrator accounts, with `sudo` or group membership rather than shared logins.
  - Encryption at install (LVM encryption), plus encryption at rest for sensitive directories.
  - Regular full upgrades. The CIS Ubuntu Linux Benchmark covers the same account, logging and patch controls in more depth.

## Lessons learned
- **Test the denial, not just the grant.** Both the standard user's read and the denied write and delete tests are needed. A passing grant alone proves nothing about the boundary.
- **Directory ACLs and file modes interact.** Read access to a file also depends on execute permission on its directory. The default ACL (`setfacl -d`) controls what new files inherit.
- **Encryption-at-rest has an operational cost.** eCryptfs protects contents from root without the mount, but the passphrase and mount state are a new failure mode. Plan for key handling and automated mounts.
- **eCryptfs is a legacy option.** For new systems, consider fscrypt, which is the kernel-native per-directory encryption.

## Skills demonstrated
Linux administration, user and group management, POSIX permissions and ACLs (`setfacl`, `getfacl`), least privilege, access-control testing, auth log review, `apt` patch management, full-disk encryption (LVM), eCryptfs, Ubuntu Server 24.04, NIST SP 800-53 AC-3/AC-6/AU-6/SI-2/SC-28, CIS Ubuntu Linux Benchmark alignment

## Ethics and scope
All work was performed on a local virtual machine built for this work. No external systems were accessed.
