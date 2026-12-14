# Active Directory Build & Security Audit Lab

An enterprise Active Directory built from scratch behind a segmented firewall, then audited with PingCastle and hardened until its risk score dropped **from 45 to 5 out of 100**, with every step and command explained so that anyone can reproduce it.

![PingCastle risk score before and after](images/02-security-audit/43_score_before_after.png)

## Overview

| | |
| --- | --- |
| **What** | A Windows Server 2025 domain controller (`ad.noryvexa.test`) added to my own segmented lab, organised like a school, then measured and hardened with [PingCastle](https://www.pingcastle.com). |
| **Method** | ① build → ② audit and keep the baseline report → ③ fix the highest-scoring rules first → ④ verify each setting → ⑤ re-audit and compare. |
| **Tools** | Windows Server 2025, Active Directory, DNS, Group Policy, PowerShell, Windows LAPS, advanced audit policy, PingCastle, OPNsense, VirtualBox |
| **Frameworks** | Each fix follows ANSSI guidance for Active Directory; PingCastle maps its rules to MITRE ATT&CK. |
| **Soft skills** | Layered network troubleshooting, reading error messages to the root cause, risk acceptance with a written justification, documentation that teaches. |

## Results at a glance

| Measurement | Privileged accounts | Stale objects | Anomalies | Trusts | **Global** |
| --- | --- | --- | --- | --- | --- |
| Initial audit (14 Dec 2026) | 40 | 40 | 45 | 0 | **45** |
| After phases 1–2 | 0 | 10 | 15 | 0 | **15** |
| Final (15 Dec 2026) | 0 | 0 | 5 | 0 | **5** |

PingCastle adds the points of the rules matched in each category; **the global score is the worst category**, so every category had to improve. The remaining 5 points are a single domain controller: a risk accepted in the lab for lack of memory, and documented.

| Rule | Points | Fix |
| --- | --- | --- |
| P-Delegated | 20 | Administrator account marked *sensitive and cannot be delegated* |
| S-OldNtlm | 15 | GPO: NTLMv2 only, LM and NTLMv1 refused |
| A-LAPS-Not-Installed | 15 | Windows LAPS schema, OU permission and GPO |
| P-RecycleBin | 10 | Active Directory Recycle Bin enabled |
| P-SchemaAdmin | 10 | Schema Admins emptied (after the LAPS schema update) |
| S-AesNotEnabled | 10 | AES enabled, then password reset to generate AES keys |
| S-ADRegistration | 10 | `ms-DS-MachineAccountQuota` set to 0 |
| A-MinPwdLen | 10 | Minimum password length 12 in the Default Domain Policy |
| A-AuditDC | 10 | Dedicated advanced audit GPO on the Domain Controllers OU |
| S-DC-SubnetMissing | 5 | Subnets declared in Sites and Services |
| A-HardenedPaths | 5 | Hardened UNC paths for SYSVOL and NETLOGON |
| A-NotEnoughDC | 5 | **Accepted**: one DC in the lab; two on separate hosts in production |

## The infrastructure, in brief

```
                 Internet
                    │
         ┌──────────┴──────────┐
         │   OPNsense firewall │  routing, filtering, NAT
         └──┬───────┬───────┬──┘
   SERVERS  │ USERS │ MANAGEMENT
192.168.54.0/24  192.168.229.0/24  192.168.109.0/24
   DC01 (.20)    Windows 11 clients   firewall administration
   Ubuntu (.10)  Kali (audit)
```

- **Hypervisor:** VirtualBox on a Windows 11 host (Intel Core i5, 16 GB RAM), administered remotely.
- **Segmentation:** each zone is a separate VirtualBox internal network; the firewall is the only gateway between zones and to the Internet.
- **Domain:** `ad.noryvexa.test` (NetBIOS `NORYVEXA`), forest and domain functional level Windows Server 2025. `.test` is reserved for testing and never resolves on the Internet.

Details: [00 · Infrastructure](docs/00-infrastructure.md).

## What I did

1. **Built the domain controller** in the server zone: static addressing, promotion to a new forest, integrated DNS with a forwarder to the firewall. → [01 · Domain controller](docs/01-domain-controller.md)
2. **Organised the directory** like a school: organisational units, global security groups, accounts created by hand, from a template account and in bulk from a CSV file with PowerShell. → [01 · Domain controller](docs/01-domain-controller.md)
3. **Audited it with PingCastle** and fixed eleven rules in three phases, each with the risk explained, the graphical path, the PowerShell equivalent and a verification. → [02 · Security audit](docs/02-security-audit.md)
4. **Diagnosed three real problems** on the way, from symptom to root cause. → [99 · Troubleshooting](docs/99-troubleshooting.md)

This lab is the defensive, build-and-measure counterpart of [ad-hardening-lab](https://github.com/RominaSR/ad-hardening-lab), where I attack an existing domain and then harden it technique by technique.

## How to use this repository

| If you want to… | Start here |
| --- | --- |
| Get the big picture in 2 minutes | This page |
| Rebuild the domain controller | [01 · Domain controller](docs/01-domain-controller.md) |
| Audit and harden your own domain | [02 · Security audit](docs/02-security-audit.md) |
| Fix something that broke | [99 · Troubleshooting](docs/99-troubleshooting.md) |

```
.
├── README.md
├── docs/
│   ├── 00-infrastructure.md
│   ├── 01-domain-controller.md
│   ├── 02-security-audit.md
│   └── 99-troubleshooting.md
└── images/           # one folder per chapter
```

The Windows VMs are in French, so screenshots show French interface names. Each chapter gives the English equivalent of every setting.

## Legal & ethical notice

Everything shown here was done in a lab that I own and control. The organisation, domain and accounts are fictitious, and passwords are never shown. The full PingCastle report is deliberately not published: it describes every weakness of the domain, and only the scores and the fixed rules are shared.

LinkedIn: https://www.linkedin.com/in/romina-romay-78497142/
