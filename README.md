---

<div align="center">

# ACTIVE DIRECTORY SECURITY LAB

</div>

A hands-on Active Directory security lab where misconfigured access controls have real consequences for client confidentiality.

Scenario: a fictional law firm running Windows Server 2025 and Windows 11 workstations on an isolated VMware network.

---

### Environment

| VM     | Role                   | OS                  | Address          | Assignment |
|--------|------------------------|---------------------|------------------|------------|
| DC01   | Domain controller, DNS | Windows Server 2025 | 192.168.190.10   | Static     |
| WS01   | Domain workstation     | Windows 11          | 192.168.190.128  | DHCP       |
| WS02   | Domain workstation     | Windows 11          | 192.168.190.129  | DHCP       |
| KALI01 | Attacker               | Kali Linux          | 192.168.190.11   | Static     |

Domain: ad.pearsonspecterlitt.com (PSL)

Network: VMware host-only (VMnet1), no external routes

<div align="center">

<img src="overview.png" alt="Lab topology" width="700">

</div>

---

### What was built

- Windows Server 2025 domain controller promoted from scratch.
- OU structure based on departments: Legal, Administration,
  Finance-Billing, IT.
- 8 employee accounts (plus a delegated IT-support admin account), security groups, and scoped IT delegation
  (password reset and unlock without full admin rights).
- Account lockout policy with delegated unlock validation.
- Targeted audit GPOs on DC01 and WS01 separately.

---

## Security scenarios

### Scenario 1: SMB share over-permission
[`docs/2026-09-09.md`](docs/2026-09-09.md), [`docs/2026-09-11.md`](docs/2026-09-11.md)

The PSL-Support-Private share on WS01 granted read access to
Domain Users. An associate account (kbennett) with no support
role connected from KALI01 and read a mock confidential file.

**Evidence:** Events 4624 and 5145 on WS01

**Fix:** Revoked Domain Users from share and NTFS permissions

**Verified:** kbennett receives ACCESS_DENIED while the support group
retains access

### Scenario 2: AS-REP roasting
[`docs/2026-09-13.md`](docs/2026-09-13.md)

A dedicated test account was created with Kerberos
preauthentication disabled. Impacket's GetNPUsers captured the encrypted
AS-REP hash without credentials. Hashcat cracked it offline.

**Evidence:** Events 4738 (flag change) and 4768 (AS-REP issued)

**Fix:** Re-enabled preauthentication, reset password

**Verified:** GetNPUsers can no longer capture a hash

### Scenario 3: Excessive local administrator access
[`docs/2026-09-14.md`](docs/2026-09-14.md)

An associate (kbennett) was a member of WS01's local
Administrators group. She connected from KALI01 via NTLM and
authenticated to C$.

**Evidence:** Event 4732 (added to local Administrators) and 4672 (elevated token, with SeDebugPrivilege and more) on the exploit; 4733 on removal

**Fix:** Removed kbennett from local Administrators

**Verified:** C$ access returns NT_STATUS_ACCESS_DENIED

---

### Build logs

All sessions are in [`docs/`](docs/). Each file contains timestamps,
commands, real output, dead ends, and the reasoning behind
decisions - not a clean walkthrough written from memory.

---

<br>

<div align="center">

*Fictional firm, Suits-inspired naming. Stated here to avoid ambiguity.*

</div>