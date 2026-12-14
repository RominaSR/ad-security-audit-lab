# 02 · Security audit with PingCastle: from 45 to 5

**Problem:** a freshly promoted domain works, but default settings leave weaknesses an attacker looks for first.
**Goal:** measure, fix the most serious rules first, prove each fix, measure again.

## The tool

[PingCastle](https://www.pingcastle.com) (free for internal audits) reads the directory as an ordinary domain user and scores four categories: *Stale objects*, *Privileged accounts*, *Trusts* and *Anomalies*. Each matched rule adds points; **the global score is the worst category** (0 is best, 100 worst). Every rule in the HTML report explains the risk, the fix and the documentation.

## 0. Prepare

1. Take a VM snapshot of the DC.
2. Download PingCastle, extract it, run `PingCastle.exe` → **1-healthcheck** → Enter (current domain).
3. Keep the first report as the **baseline**.

![Initial audit: 45/100](../images/02-security-audit/30_initial_score_45.png)

## Phase 1 · Quick fixes (45 → 15)

### 1.1 Windows LAPS · `A-LAPS-Not-Installed` (15 points)

*Risk:* identical local administrator passwords on every computer; one stolen password opens them all.
LAPS (Local Administrator Password Solution) gives each computer a unique, rotated password stored in Active Directory.

```powershell
Update-LapsADSchema                     # adds the LAPS attributes to the schema
Set-LapsADComputerSelfPermission -Identity "OU=Ordinateurs,OU=NORYVEXA,DC=ad,DC=noryvexa,DC=test"
                                        # lets each computer write its own password
```

Then a GPO **NORYVEXA - LAPS** linked to the *Ordinateurs* OU: *Computer Configuration → Administrative Templates → System → LAPS*:

- *Configure password backup directory* = **Active Directory** (not Azure AD);
- *Password Settings*: length 20, age 30 days.

![LAPS schema and permission](../images/02-security-audit/31_laps_schema_and_permissions.png)

### 1.2 AD Recycle Bin · `P-RecycleBin` (10 points)

*Risk:* a deleted object (user, OU) cannot be restored with its attributes and groups.
*GUI:* Active Directory Administrative Center → domain → **Enable Recycle Bin**.

```powershell
Enable-ADOptionalFeature -Identity "Recycle Bin Feature" -Scope ForestOrConfigurationSet -Target "ad.noryvexa.test" -Confirm:$false
```

### 1.3 Empty Schema Admins · `P-SchemaAdmin` (10 points)

*Risk:* the schema is changed only a few times in a domain's life; a permanent member is an unnecessary target.
Done **after** the LAPS schema update, which needed it.

```powershell
$schema = Get-ADGroup -Filter "SID -eq '$((Get-ADDomain).DomainSID)-518'"   # 518: Schema Admins, whatever the language
Remove-ADGroupMember -Identity $schema -Members Administrateur -Confirm:$false
```

### 1.4 Protect the administrator account · `P-Delegated` (20 points)

*Risk:* a compromised server trusted for delegation could act as the domain administrator.
*GUI:* account properties → Account tab → **Account is sensitive and cannot be delegated**, and the two AES options.

```powershell
Set-ADAccountControl -Identity Administrateur -AccountNotDelegated $true
Set-ADUser -Identity Administrateur -KerberosEncryptionType AES128,AES256
```

![Sensitive account with AES](../images/02-security-audit/35_admin_account_sensitive_aes.png)

### 1.5 Machine account quota · `S-ADRegistration` (10 points)

*Risk:* by default any user can join 10 computers to the domain, and so create computer accounts usable in attacks (for example Resource-Based Constrained Delegation).

```powershell
Set-ADDomain -Identity "ad.noryvexa.test" -Replace @{"ms-DS-MachineAccountQuota"="0"}
```

Computers are then joined by administrators, or pre-created in the *Ordinateurs* OU.

### 1.6 Subnets · `S-DC-SubnetMissing` (5 points)

*Risk:* without declared subnets, clients cannot find their closest DC.
*GUI:* Active Directory Sites and Services → Subnets → New.

```powershell
New-ADReplicationSubnet -Name "192.168.54.0/24"  -Site "Default-First-Site-Name"
New-ADReplicationSubnet -Name "192.168.229.0/24" -Site "Default-First-Site-Name"
```

### 1.7 Password length · `A-MinPwdLen` (10 points)

*Risk:* short passwords fall to brute force.
*GUI:* Group Policy Management → **Default Domain Policy** → *Account Policies → Password Policy* → minimum length **12**.

```powershell
gpupdate /force
Get-ADDefaultDomainPasswordPolicy   # MinPasswordLength : 12
```

## Phase 2 · Dedicated security GPOs

Instead of editing the default GPOs, one GPO per purpose, with an explicit name:

- **NORYVEXA-Durcissement domaine** ("domain hardening"), linked to the domain;
- **NORYVEXA-Audit_DC**, linked to the *Domain Controllers* OU.

![Dedicated GPOs](../images/02-security-audit/39_dedicated_gpos.png)

### 2.1 NTLMv2 only · `S-OldNtlm` (15 points)

*Risk:* LM and NTLMv1 responses can be cracked or relayed.
*Security Options* → *Network security: LAN Manager authentication level* = **Send NTLMv2 response only. Refuse LM & NTLM**. In production, first check that no old device depends on them.

### 2.2 Hardened UNC paths · `A-HardenedPaths` (5 points)

*Risk:* a computer could receive forged group policies from a fake server.
*Administrative Templates → Network → Network Provider → Hardened UNC Paths* = Enabled:

| Value name | Value |
| --- | --- |
| `\\*\SYSVOL` | `RequireMutualAuthentication=1, RequireIntegrity=1` |
| `\\*\NETLOGON` | `RequireMutualAuthentication=1, RequireIntegrity=1` |

### 2.3 DC auditing · `A-AuditDC` (10 points)

*Risk:* without auditing there is no trace of account creation, logons or changes to admin groups.
In NORYVEXA-Audit_DC: enable *Audit: Force audit policy subcategory settings…*, then *Advanced Audit Policy Configuration*. The exact expected subcategories are listed in the *Details* of rule `A-AuditDC` in the report.

### 2.4 Verify

```powershell
gpupdate /force
gpresult /r /scope computer       # both GPOs must be listed as applied
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\Lsa -Name LmCompatibilityLevel   # 5 = NTLMv2 only
auditpol /get /category:*         # audit active per subcategory
```

![NTLMv2 only](../images/02-security-audit/41_ntlmv2_only_lmcompat5.png)

Second audit: **15/100**.

## Phase 3 · Last fixes (15 → 5)

### 3.1 Complete the audit policy · `A-AuditDC`

The second report listed two missing subcategories. In NORYVEXA-Audit_DC:

- *Detailed Tracking* → **Audit DPAPI Activity** = Success (event 4692: export of the domain's DPAPI backup key, a typical sign of attack);
- *Logon/Logoff* → **Audit Logoff** = Success (event 4634: needed to rebuild the length of a session during an investigation).

```powershell
gpupdate /force
auditpol /get /subcategory:"Activité DPAPI","Fermer la session"   # French names on a French system; both: Success
```

![DPAPI and logoff auditing](../images/02-security-audit/45_audit_dpapi_logoff.png)

### 3.2 AES keys for the administrator · `S-AesNotEnabled`

AES was declared on the account, but the rule stayed: the password had been set **before** promotion, when the account was still local, and Kerberos generates AES keys only when a password is set. **Changing the password** (12 characters minimum under the new policy) cleared the rule.

## Final result

![Final audit: 5/100](../images/02-security-audit/44_final_score_5.png)

| Remaining rule | Points | Decision |
| --- | --- | --- |
| A-NotEnoughDC | 5 | One DC only. **Accepted and documented** in the lab for lack of host memory. In production: at least two DCs on two separate physical hosts. |

Next: the informational rules (0 points): disabling LLMNR, the "Pre-Windows 2000 Compatible Access" group, PowerShell logging, Defender ASR rules, protecting OUs from accidental deletion.

## Lessons

- Measure before fixing, then measure again: the score makes progress verifiable.
- Fix the heaviest rules first.
- One GPO per purpose, with an explicit name, rather than piling settings into the default policies.
- A setting is not a fix until it is verified on the machine (`gpresult`, registry, `auditpol`).
- Never publish the full report: it is a map of the domain's weaknesses.
