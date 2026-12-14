# 01 · Building the domain controller

**Goal:** turn a fresh Windows Server 2025 VM into the domain controller (DC) of `ad.noryvexa.test`, inside the SERVERS zone, then organise the directory like a school.

Each step shows the graphical path first, then the PowerShell equivalent.

## 1. Install Windows Server

- Edition: **Windows Server 2025 Standard Evaluation (Desktop Experience)**. The edition without "Desktop Experience" is Server Core, managed from the command line only.
- VM: 2 vCPU, 4 GB RAM (later 6 GB), 60 GB dynamic disk, network adapter on the internal network `NORYVEXA-SERVERS`.
- VirtualBox's unattended installation was **skipped**: it can pick the Core edition and its "domain name" field is only a DNS suffix, not an Active Directory domain.

![Edition choice](../images/01-domain-controller/02_install_edition_desktop_experience.png)

## 2. Give the server a static address

A DC must never change address: every computer of the domain looks for it.

| Setting | Value | Why |
| --- | --- | --- |
| IP address | 192.168.54.20 | In the SERVERS network, free, easy to remember |
| Mask | 255.255.255.0 (/24) | Must match the firewall's interface |
| Gateway | 192.168.54.254 | The firewall, the only way out of the zone |
| DNS | 192.168.54.254 | Temporary: after promotion the DC is its own DNS |

- **GUI:** `ncpa.cpl` → adapter → Properties → *Internet Protocol Version 4*.
- **PowerShell:**

```powershell
Get-NetAdapter                                    # find the adapter name
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.54.20 -PrefixLength 24 -DefaultGateway 192.168.54.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.54.254
```

**Verify layer by layer**, the same method used in user support:

```powershell
ipconfig /all              # 1. own configuration
ping 192.168.54.254        # 2. gateway (TTL=64: a BSD/Linux system answers)
ping 8.8.8.8               # 3. Internet by IP, through the firewall
nslookup microsoft.com     # 4. name resolution
```

![Layered tests](../images/01-domain-controller/09_layered_tests_gateway_internet_dns.png)

## 3. Rename the server

Rename **before** promotion: afterwards the name is registered in DNS and Active Directory.

- **GUI:** Server Manager → Local Server → computer name → *Change…* (the "Computer description" field does not rename the machine).
- **PowerShell:** `Rename-Computer -NewName "NORYVEXA-DC01" -Restart`

## 4. Install AD DS and promote the server

- **GUI:** Server Manager → *Add Roles and Features* → **Active Directory Domain Services**. Then the yellow flag → *Promote this server to a domain controller*:
  - **Add a new forest**, root domain `ad.noryvexa.test`;
  - functional level Windows Server 2025, **DNS server** and **Global Catalog** checked, DSRM (Directory Services Restore Mode) password stored in a password manager;
  - the DNS delegation warning is expected: no parent zone exists for `noryvexa.test`;
  - NetBIOS name changed from the proposed `AD` to **`NORYVEXA`**;
  - *View script* shows the PowerShell equivalent.

![Promotion: new forest](../images/01-domain-controller/12_promotion_new_forest.png)
![The equivalent script](../images/01-domain-controller/16_equivalent_powershell_script.png)

- **PowerShell:**

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "ad.noryvexa.test" -DomainNetbiosName "NORYVEXA" -InstallDns
```

**After the restart, verify:**

- logon screen shows `NORYVEXA\Administrateur`;
- DNS Manager → Forward Lookup Zones → `ad.noryvexa.test` contains the DC's A record (192.168.54.20);
- the DC now uses itself as DNS (`127.0.0.1`);
- DNS server properties → **Forwarders** → 192.168.54.254: the DC answers for its domain and forwards everything else to the firewall (the promotion wizard set this automatically from the previous DNS setting).

![DNS zone](../images/01-domain-controller/21_dns_zone.png)

## 5. Organise the directory

Model: a school, with a root organisational unit (OU) `NORYVEXA` and five child OUs.

| OU | Contains |
| --- | --- |
| Personnel | Administrative staff |
| Enseignants | Teachers |
| Etudiants | Students |
| Ordinateurs | Domain computers (target of the LAPS GPO) |
| Groupes | Security groups |

Permissions are always given to **groups**, never to people: when someone joins or leaves, only group membership changes. Global groups are prefixed `GG_`.

![OU structure](../images/01-domain-controller/25_ou_structure.png)

**One account, in the GUI:** Active Directory Users and Computers → OU *Enseignants* → New → User, temporary password with *User must change password at next logon* checked, then *Member Of* → `GG_Enseignants`.

**A few accounts:** a disabled **template account** `_Modele_Etudiant`, member of `GG_Etudiants`; right-click → *Copy…* creates a new account in the same OU with the same groups.

**Many accounts, in PowerShell** (the September intake):

```powershell
$dn  = (Get-ADDomain).DistinguishedName          # DC=ad,DC=noryvexa,DC=test
$mdp = Read-Host "Temporary password" -AsSecureString   # never written in the script

Import-Csv C:\Lab\etudiants.csv | ForEach-Object {
    $login = ($_.Prenom.Substring(0,1) + "." + $_.Nom).ToLower()   # e.petit
    New-ADUser -Name "$($_.Prenom) $($_.Nom)" -GivenName $_.Prenom -Surname $_.Nom `
      -SamAccountName $login -UserPrincipalName "$login@ad.noryvexa.test" `
      -Path "OU=Etudiants,OU=NORYVEXA,$dn" -AccountPassword $mdp `
      -ChangePasswordAtLogon $true -Enabled $true
    Add-ADGroupMember -Identity "GG_Etudiants" -Members $login
    Write-Host "Account created: $login"
}
Get-ADGroupMember -Identity "GG_Etudiants" | Select-Object Name, SamAccountName
```

- `Import-Csv` turns each line into an object; `ForEach-Object` runs the block for each; `$_` is the current line.
- In the lab all accounts share one temporary password; in production each person would get a unique one, delivered through a separate channel.

![Bulk creation](../images/01-domain-controller/28_bulk_creation_from_csv.png)

## Everyday tickets

| Request | GUI | PowerShell |
| --- | --- | --- |
| Check an account | Properties → Account tab | `Get-ADUser j.poquelin -Properties LockedOut,Enabled,LastLogonDate` |
| Unlock and reset | Right-click → *Reset Password…*, *Unlock* checked | `Unlock-ADAccount`, `Set-ADAccountPassword -Reset` |
| Someone leaves | Right-click → *Disable Account* (disable first, delete later: files and traceability are kept) | `Disable-ADAccount` |
| Find dormant accounts | Saved Queries → days since last logon | `Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly` |
