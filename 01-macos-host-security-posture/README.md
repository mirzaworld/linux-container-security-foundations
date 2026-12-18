# macOS Host Security Posture Assessment and Hardening Plan
> Assessed a personal MacBook across six control areas against NIST SP 800-179 guidance, ranked the weaknesses, and proposed configuration changes with the rationale and cost trade-off for each.

| | |
|---|---|
| **Domain** | Endpoint security, host hardening, security configuration review |
| **Environment** | MacBook Pro 14-inch (Apple M3 Pro, 18 GB RAM, 500 GB SSD), macOS Sequoia 15.1 |
| **Tools** | macOS System Settings (Users & Groups, Network Firewall, FileVault, Time Machine, iCloud Keychain), Security & Privacy panel |
| **Frameworks** | NIST SP 800-179 (Guide to Securing macOS, draft Rev. 1); NIST SP 800-53 IA-5, SC-7, SC-28, SI-3, CP-9 |

## Executive summary
The workstation was reviewed across six areas: user accounts and password policy, host firewall, disk encryption, malware protection, backup, and password management. FileVault encryption, the firewall and iCloud Keychain were already active and gave a sound baseline. The gaps were a weak password policy (observed minimum length of four characters), no protection beyond built-in macOS defences, no backup beyond iCloud sync, and reliance on a single vendor-managed credential store. Each gap has a proposed fix, and the deferred items are recorded with their cost reasons.

## Objectives and scope
- **Scope:** one personal workstation, local configuration only. No network testing and no changes to other systems.
- **Objective:** identify configuration weaknesses in six areas, propose improvements, and state the residual risk where a change was deferred.

## Methodology
1. Recorded hardware and OS details from System Information.
2. Reviewed Users & Groups: number of accounts, administrator rights and the password policy.
3. Reviewed the firewall state, the incoming-connection permissions per application, and stealth mode.
4. Verified FileVault status, the encryption algorithm and how the recovery key is held.
5. Checked the Security & Privacy panel for malware protection and update status.
6. Reviewed backup configuration and what iCloud synchronises.
7. Reviewed the password manager's encryption, storage and master-credential model.
8. For each weakness, wrote a configuration improvement with rationale, then recorded the outcome (applied, or deferred with the reason).

## Findings

| Area | Observed state | Weakness | Proposed improvement |
|---|---|---|---|
| User accounts and password policy | Two accounts (one administrator, one standard). Policy enforces a minimum length of four characters only. | Short, unrestricted passwords are exposed to brute force. | Minimum 12 characters with upper, lower, digits and symbols; 90-day expiry; no reuse of recent passwords. |
| Firewall | Enabled, but some applications may accept incoming connections. | Malware that is allowed to listen inherits inbound reach. | Deny inbound by default and open only the ports that applications need. Enable stealth mode. |
| Disk encryption | FileVault enabled, XTS-AES-128 with a 256-bit key. Recovery key held in iCloud and offline. | The iCloud copy ties disk recovery to the Apple ID. | Keep one offline recovery-key copy stored outside the device. Review whether iCloud escrow is acceptable. |
| Malware protection | No third-party antivirus. Security & Privacy shows no managed protection. | Malware that passes the firewall is not detected by a managed product. | Install an endpoint product with real-time scanning and daily signature updates. **Deferred for cost.** |
| Backup | Only iCloud sync of documents, photos, contacts and notes. No Time Machine. | No point-in-time restore against corruption, deletion or ransomware. | Time Machine to an external drive or NAS, following the 3-2-1 rule. **Deferred for storage cost.** |
| Password manager | iCloud Keychain. AES-256 with end-to-end encryption, keys in the Secure Enclave, protected by the Apple ID and two-factor authentication. | Single-vendor dependency, and limited sharing with non-Apple users. | Long, unique Apple ID password with 2FA on all devices. Consider a cross-platform manager (1Password or Bitwarden). |

![Password policy dialog before changes](assets/macos-password-policy-initial.png)
*Figure 1. Password policy requirements before the proposed change.*

![Password policy dialog after the proposed update](assets/macos-password-policy-updated.png)
*Figure 2. Password policy after the proposed update.*

![Firewall settings](assets/macos-firewall-settings.png)
*Figure 3. Firewall enabled.*

![Firewall incoming connections](assets/macos-firewall-incoming-connections.png)
*Figure 4. Per-application incoming-connection permissions.*

![FileVault status](assets/macos-filevault-status.png)
*Figure 5. FileVault enabled on the startup disk.*

![Security and Privacy panel](assets/macos-security-privacy-panel.png)
*Figure 6. Security and Privacy panel as captured during the assessment.*

![Time Machine not configured](assets/macos-time-machine-not-configured.png)
*Figure 7. Time Machine not configured.*

*Evidence note: the hardware summary, Users & Groups and password-manager screenshots are withheld from this public copy. They show a serial number, account names and a credential list. The facts they recorded are stated in the Findings table.*

**Outcome.** The password policy change is shown in Figures 1 and 2. Antivirus and Time Machine were deferred because of cost and storage requirements. Both deferrals are recorded as accepted residual risk.

## Detection and mitigation
- **Detection:** review firewall state and application permissions after installing software; confirm FileVault status and the Time Machine last-backup date on a schedule; check that the Security & Privacy panel reports current updates.
- **Mitigation:** the controls above (strong password policy, default-deny inbound firewall, FileVault with offline recovery key, tested backups, unique credentials per account).

**Accuracy note.** macOS includes built-in malware protection (XProtect and Gatekeeper). The gap assessed here is managed endpoint detection and update monitoring, not the absence of all malware protection.

## Lessons learned
- Built-in controls (FileVault, the firewall, iCloud Keychain) were a strong baseline. Most of the residual risk came from defaults that were never changed, and from backup and detection gaps.
- Each deferred control should carry a written reason and a residual-risk statement. Cost and storage were the deciding factors here.
- A password manager is only as strong as the Apple ID that protects it. Account-level 2FA and recovery planning matter as much as the vault's encryption.

## Skills demonstrated
macOS hardening, FileVault, host firewall configuration, password policy, backup strategy (3-2-1), endpoint security posture, NIST SP 800-179, NIST SP 800-53 control mapping, risk acceptance, security configuration review

## References
1. Apple. macOS Sequoia security features. https://support.apple.com/guide/security/welcome/web
2. Apple. Use FileVault to encrypt your Mac startup disk. https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac
3. Apple. Block connections to your Mac with a firewall. https://support.apple.com/guide/mac-help/block-connections-to-your-mac-with-a-firewall-mh34041/mac
4. NIST. Guide to Securing macOS 10.12 Systems for IT Professionals, SP 800-179 (draft Rev. 1). https://csrc.nist.gov/CSRC/media/Publications/sp/800-179/rev-1/draft/documents/sp800-179r1-draft.pdf
5. Leancrew. System Manager's Manual, pwpolicy. https://leancrew.com/all-this/man/man8/pwpolicy.html
