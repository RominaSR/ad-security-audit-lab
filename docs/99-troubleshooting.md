# 99 · Troubleshooting

Three real problems met while building the lab, each from symptom to root cause.

## 1. The DC cannot reach its gateway

| | |
| --- | --- |
| **Symptom** | `ping 192.168.54.254` fails. |
| **Diagnosis** | `ipconfig /all` shows a `169.254.x.x` address: APIPA (Automatic Private IP Addressing), the address Windows gives itself when it gets no configuration. A second adapter was also on VirtualBox **NAT**. |
| **Root cause** | The VM's adapter was attached to NAT, VirtualBox's own private router, not to the `NORYVEXA-SERVERS` internal network. The static address was set on an adapter that could not see the firewall, and the NAT adapter offered a way out that bypassed it. |
| **Fix** | VirtualBox → Settings → Network: adapter 1 on internal network `NORYVEXA-SERVERS`, NAT adapter disabled. Then the four layered tests. |
| **Lesson** | Check the layers in order: cable/adapter → address → gateway → Internet → DNS. In a segmented network, a server must have no exit other than the firewall. |

![APIPA and NAT adapter](../images/01-domain-controller/07_diagnosis_apipa_and_nat_adapter.png)
![Fixed: internal network](../images/01-domain-controller/08_fix_internal_network_servers.png)

## 2. Bulk creation fails: "the object name has bad syntax"

| | |
| --- | --- |
| **Symptom** | Every `New-ADUser` of the CSV script fails. |
| **Diagnosis** | The OU path in the error reads `OU=Etudiants,OU=NORYVEXA,` with nothing after the comma. |
| **Root cause** | `$dn` had been defined in an earlier PowerShell window. Variables live only in the session that created them; in the new window it was empty. |
| **Fix** | Redefine `$dn = (Get-ADDomain).DistinguishedName` and `$mdp` at the top of the script, so it no longer depends on a previous session. |
| **Lesson** | A script must declare everything it uses. Reading the error message to the end usually points straight to the cause. |

![Empty variable](../images/01-domain-controller/27_problem_bulk_creation_empty_variable.png)

## 3. Hyper-V refuses to install inside the VM

| | |
| --- | --- |
| **Symptom** | Adding the Hyper-V role fails: the processor lacks the required virtualisation support. |
| **Root cause** | The DC is itself a VirtualBox VM. Running a hypervisor inside it needs **nested virtualisation**, which this host's CPU (Intel Core i5 660, 2010) and VirtualBox configuration do not provide. |
| **Decision** | Abandoned in this lab. Hyper-V belongs on a physical host or a recent CPU with nested virtualisation enabled. |
| **Lesson** | Recognise a hardware limit early instead of fighting it, and document the decision. |

![Hyper-V refused](../images/01-domain-controller/29_problem_hyperv_nested_virtualisation.png)
