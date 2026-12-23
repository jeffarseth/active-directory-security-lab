# AD HOME LAB COMMAND PLAYBOOK

a technical reference of every command used while building the ad home lab (pearson specter litt), organized by task. each entry has a reusable template, a real example pulled from the logs, and what the command and its flags do.

## 1. HOST AND NETWORK CONFIGURATION

### WINDOWS — STATIC IP AND DNS CLIENT

#### `Get-NetAdapter` — LIST NETWORK ADAPTERS AND FIND AN INTERFACE INDEX

**what it does:** lists the network adapters on the machine, including each one's interface index — the number used by nearly every other networking cmdlet to target a specific adapter.

**template:**
```powershell
Get-NetAdapter
```
**example (2026-08-05):**
```powershell
PS C:\Users\Administrator> Get-NetAdapter
```
**flags:** none used here; the bare cmdlet lists all adapters.

#### `New-NetIPAddress` — ASSIGN A STATIC IPV4 ADDRESS

**what it does:** assigns a static ip address, subnet length, and (optionally) a default gateway to a network interface.

**template:**
```powershell
New-NetIPAddress -InterfaceIndex <index> -IPAddress <ip> -PrefixLength <bits> [-DefaultGateway <gateway-ip>]
```
**example (2026-08-05):**
```powershell
New-NetIPAddress -InterfaceIndex 6 -IPAddress 192.168.208.10 -PrefixLength 24 -DefaultGateway 192.168.208.2
```
**flags:**
- `-InterfaceIndex` — which adapter to configure, from `Get-NetAdapter`.
- `-IPAddress` — the static address to assign.
- `-PrefixLength` — the subnet mask expressed as bits (`24` = `255.255.255.0`).
- `-DefaultGateway` — optional; left out when the interface should have no route out, as in the host-only migration in 09-01.

#### `Remove-NetIPAddress` — REMOVE AN EXISTING IP ADDRESS

**what it does:** removes an ip address from an interface — needed before assigning a new static address if a dhcp- or previously-assigned address is still bound, or when retiring an old address during a network migration.

**template:**
```powershell
Remove-NetIPAddress [-InterfaceIndex <index>] [-IPAddress <ip>] [-Confirm:$false]
```
**example (2026-09-01):**
```powershell
Remove-NetIPAddress -InterfaceIndex 6 -IPAddress "192.168.208.10" -Confirm:$false
```
**flags:**
- `-InterfaceIndex` — restrict the removal to one adapter.
- `-IPAddress` — restrict the removal to one specific address, leaving others on the same adapter untouched.
- `-Confirm:$false` — skip the interactive yes/no prompt.

#### `Set-DnsClientServerAddress` / `Get-DnsClientServerAddress` — SET AND CHECK AN INTERFACE'S DNS SERVERS

**what it does:** `Set-DnsClientServerAddress` points an interface at one or more dns servers; `Get-DnsClientServerAddress` reads back what's currently configured. adding `-ResetServerAddresses` to the `Set` cmdlet clears an interface back to dhcp-assigned dns.

**template:**
```powershell
Set-DnsClientServerAddress -InterfaceIndex <index> -ServerAddresses <dns-ip>[,<dns-ip>...]
Get-DnsClientServerAddress -InterfaceIndex <index>
```
**example (2026-08-07):**
```powershell
Set-DnsClientServerAddress -InterfaceIndex 6 -ServerAddresses 192.168.208.10
Get-DnsClientServerAddress -InterfaceIndex 6
```
**flags:**
- `-InterfaceIndex` — which adapter.
- `-ServerAddresses` — the dns server ip(s), in priority order.
- `-ResetServerAddresses` — clears manual dns settings and reverts to automatic (dhcp).

#### `Get-NetIPConfiguration` — SHOW AN ADAPTER'S FULL IP SUMMARY

**what it does:** shows a consolidated view of an adapter's address, prefix length, default gateway, and dns servers in one call — the fastest way to confirm a network change actually took effect.

**template:**
```powershell
Get-NetIPConfiguration | Where-Object {$_.NetAdapter.Status -eq "Up"} | Select-Object InterfaceAlias,InterfaceIndex,@{Name="IPv4Address";Expression={$_.IPv4Address.IPAddress}},@{Name="DefaultGateway";Expression={$_.IPv4DefaultGateway.NextHop}},@{Name="DNSServers";Expression={$_.DNSServer.ServerAddresses}} | Format-List
```
**example (2026-08-30):**
```powershell
Get-NetIPConfiguration | Where-Object {$_.NetAdapter.Status -eq "Up"} | Select-Object InterfaceAlias,InterfaceIndex,@{Name="IPv4Address";Expression={$_.IPv4Address.IPAddress}},@{Name="PrefixLength";Expression={$_.IPv4Address.PrefixLength}},@{Name="DefaultGateway";Expression={$_.IPv4DefaultGateway.NextHop}},@{Name="DNSServers";Expression={$_.DNSServer.ServerAddresses}} | Format-List
```
**flags:**
- `-InterfaceIndex` — limit to one adapter.
- the `Where-Object` filter keeps only adapters that are actually up.
- the `@{Name=...;Expression=...}` blocks are calculated properties, pulling one field (like the gateway's address) out of a nested object so it prints cleanly.

#### `Get-NetIPAddress` — LIST IP ADDRESSES BOUND TO AN INTERFACE

**what it does:** lists every ip address currently bound to an interface, including ones in a transitional or duplicate state — useful right after adding a second address to confirm both are live, or for reading an interface by its display name instead of its index.

**template:**
```powershell
Get-NetIPAddress -InterfaceIndex <index> -AddressFamily IPv4 [-PolicyStore ActiveStore]
Get-NetIPAddress -InterfaceAlias "<adapter-display-name>" -AddressFamily IPv4
```
**example (2026-09-01):**
```powershell
Get-NetIPAddress -InterfaceIndex 6 -AddressFamily IPv4 -PolicyStore ActiveStore | Select-Object IPAddress,PrefixLength,AddressState,SkipAsSource
```
**flags:**
- `-InterfaceIndex` / `-InterfaceAlias` — target an adapter by its number or by its display name (e.g. `"VMware Network Adapter VMnet1"`, used to check the host machine's own address rather than a guest vm's).
- `-AddressFamily IPv4` — ipv4 only (excludes ipv6 addresses).
- `-PolicyStore ActiveStore` — the addresses actually in effect right now, rather than the persisted configuration.

#### `Remove-NetRoute` — DELETE A SPECIFIC ROUTE

**what it does:** removes a specific route from an interface's routing table — used to strip out a default-route-to-internet entry (like a nat gateway) without touching the interface's address.

**template:**
```powershell
Remove-NetRoute -InterfaceIndex <index> -DestinationPrefix <network/bits> -NextHop <gateway-ip> [-Confirm:$false]
```
**example (2026-09-01):**
```powershell
Remove-NetRoute -InterfaceIndex 6 -DestinationPrefix "0.0.0.0/0" -NextHop "192.168.208.2" -Confirm:$false
```
**flags:**
- `-DestinationPrefix` — the route to remove; `0.0.0.0/0` is the default (catch-all) route.
- `-NextHop` — the gateway that route pointed to.
- `-Confirm:$false` — skip the confirmation prompt.

#### `ipconfig` — QUICK LOCAL IP CHECK AND DNS RE-REGISTRATION

**what it does:** the classic command-line ip checker; with no flags it prints basic adapter info, and `/registerdns` tells the client to re-register its hostname and refresh dynamic dns records with its configured dns server.

**template:**
```
ipconfig
ipconfig /registerdns
```
**example (2026-09-01):**
```
ipconfig /registerdns
```
**flags:**
- `/registerdns` — forces a dns registration refresh; used after changing a domain controller's own ip or dns configuration.

#### `nslookup` — MANUAL DNS RESOLUTION TEST

**what it does:** resolves a hostname using the system's configured dns server, as a simple end-to-end test that name resolution works.

**template:**
```
nslookup <hostname>
```
**example (2026-08-05):**
```
nslookup Microsoft.com
```

### WINDOWS — DNS SERVER AND SERVICE-RECORD VERIFICATION

#### `Get-DnsServerResourceRecord` — INSPECT RECORDS IN A DNS ZONE

**what it does:** lists the dns records inside a given zone hosted on this dns server, which is how you can see the srv records that advertise a domain controller's services (ldap, kerberos) directly from the zone data.

**template:**
```powershell
Get-DnsServerResourceRecord -ZoneName "<zone-name>"
```
**example (2026-08-07):**
```powershell
Get-DnsServerResourceRecord -ZoneName "_msdcs.ad.pearsonspecterlitt.com"
```
**flags:**
- `-ZoneName` — the dns zone to read.

#### `Resolve-DnsName` — QUERY A AND SRV RECORDS AGAINST A SPECIFIC SERVER

**what it does:** performs a dns lookup for a given name and record type, optionally against a specific dns server rather than whatever the client is configured to use — the main tool for proving a workstation or attacker machine can discover the domain controller and its services through dns.

**template:**
```powershell
Resolve-DnsName -Name "<name>" -Type <A|SRV> [-Server <dns-server-ip>]
```
**example (2026-09-01):**
```powershell
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.ad.pearsonspecterlitt.com" -Type SRV -Server "192.168.190.10"
```
**flags:**
- `-Name` — the record to query. an srv query name follows the pattern `_service._protocol.name`.
- `-Type` — `A` for a plain hostname-to-address record, `SRV` for a service-location record.
- `-Server` — query this dns server specifically, instead of the client's configured default.

### LINUX (KALI) — HOSTNAME AND NETWORK IDENTITY

#### `hostnamectl` — READ OR SET THE SYSTEM HOSTNAME

**what it does:** reads (`--static`) or sets (`set-hostname`) the machine's hostname.

**template:**
```bash
hostnamectl --static
sudo hostnamectl set-hostname <new-hostname>
```
**example (2026-09-01):**
```bash
hostnamectl --static
sudo hostnamectl set-hostname kali01
```
**flags:**
- `--static` — print just the static hostname.
- `set-hostname <name>` — change the static hostname; requires `sudo`.
- note: this doesn't update `/etc/hosts` — that file's `127.0.1.1` line needs editing separately, or tools and prompts can still show the old name.

#### `/etc/hosts` edit — KEEP THE LOCAL HOSTNAME RECORD IN SYNC

**what it does:** `/etc/hosts` maps hostnames to ip addresses locally; after renaming a machine with `hostnamectl`, its `127.0.1.1` line (the conventional loopback entry for the machine's own hostname on debian-based systems) still shows the old name until edited.

**template:**
```bash
cat /etc/hosts
sudo nano /etc/hosts
```
**example (2026-09-01):** used to change the line `127.0.1.1 kali` to `127.0.1.1 kali01`.

#### `ip -brief -4 address` — LIST IPV4 ADDRESSES PER INTERFACE

**what it does:** prints a compact, one-line-per-interface summary of ipv4 addresses — the linux equivalent of a quick `ipconfig`.

**template:**
```bash
ip -brief -4 address
```
**flags:**
- `-brief` — compact table output instead of the full, verbose interface dump.
- `-4` — ipv4 only.

#### `ip route` — SHOW OR TEST THE ROUTING TABLE

**what it does:** with no arguments, prints the routing table, including the default gateway if one exists; with `get <ip>`, tests what route would be used to reach a specific address, which is a quick way to prove a machine has (or deliberately lacks) internet access.

**template:**
```bash
ip route
ip route get <ip>
```
**example, showing the table (2026-09-01):**
```bash
ip route
```
**example, testing isolation (2026-09-02):**
```bash
ip route get 1.1.1.1
```
**flags:**
- `get <ip>` — show the route that would be used to reach `<ip>` without sending traffic; returns `Network is unreachable` when there's no default route.

### LINUX (KALI) — NETWORKMANAGER CONNECTION PROFILES

#### `nmcli` — SHOW CURRENT NETWORK STATUS

**what it does:** with no arguments, prints a summary of every network interface, its active connection profile, assigned addresses, routes, and dns servers — the one command used throughout the logs to confirm kali's networking state.

**template:**
```bash
nmcli
```

#### `nmcli connection modify` — EDIT A SAVED CONNECTION PROFILE

**what it does:** changes the settings of an existing connection profile (most often switching it from dhcp to a manual static configuration) without deleting and recreating it.

**template:**
```bash
sudo nmcli connection modify "<connection-name>" ipv4.method manual ipv4.addresses <ip>/<prefix> ipv4.gateway "<gateway-or-empty>" ipv4.dns <dns-ip> ipv4.ignore-auto-dns yes ipv4.never-default yes
```
**example (2026-09-02):**
```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.190.11/24 ipv4.gateway "" ipv4.dns 192.168.190.10 ipv4.ignore-auto-dns yes ipv4.never-default yes
```
**flags:**
- `ipv4.method manual` — use a static address instead of dhcp.
- `ipv4.addresses` — the static address and prefix length.
- `ipv4.gateway` — the default gateway; an empty string means no gateway, matching an isolated host-only network.
- `ipv4.dns` — the dns server(s) to use.
- `ipv4.ignore-auto-dns yes` — don't merge in any dns servers offered by dhcp.
- `ipv4.never-default yes` — never let this connection provide the system's default route, even if it does get a gateway.

#### `nmcli connection up` / `nmcli connection down` — ACTIVATE OR DEACTIVATE A PROFILE

**what it does:** activates or deactivates a named connection profile. switching between two saved profiles (an isolated lab profile and a temporary nat profile) is how `KALI01` moved internet access on and off without reconfiguring addresses by hand each time.

**template:**
```bash
sudo nmcli connection down "<connection-name>"
sudo nmcli connection up "<connection-name>"
```
**example (2026-09-02):**
```bash
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

#### `nmcli connection add` — CREATE A NEW CONNECTION PROFILE

**what it does:** creates a brand-new connection profile on an interface — used to build a separate, dhcp-based "maintenance" profile for temporarily getting internet access to install tools, so the isolated lab profile never has to be edited directly.

**template:**
```bash
sudo nmcli connection add type ethernet ifname <interface> con-name "<profile-name>" ipv4.method auto connection.autoconnect no
```
**example (2026-09-09):**
```bash
sudo nmcli connection add type ethernet ifname eth0 con-name "KALI01-NAT-Maintenance" ipv4.method auto connection.autoconnect no
```
**flags:**
- `type ethernet` / `ifname` — a wired profile, and which physical interface it attaches to.
- `con-name` — the profile's display name, used later with `connection up`/`down`.
- `ipv4.method auto` — use dhcp.
- `connection.autoconnect no` — don't activate this profile automatically on boot; bring it up manually.

#### `ping` — ICMP REACHABILITY TEST

**what it does:** sends icmp echo requests to confirm basic network reachability between two hosts.

**template:**
```bash
ping <ip> -c <count>
```
**example (2026-09-02):**
```bash
ping 192.168.190.10 -c 4
```
**flags:**
- `-c <count>` — send this many packets and then stop, rather than pinging indefinitely.

#### `dig` — DNS LOOKUP FROM THE COMMAND LINE

**what it does:** linux's dns lookup tool; with `+short`, it prints only the resolved answer, with no extra formatting.

**template:**
```bash
dig <hostname> <record-type> +short
```
**example (2026-09-02):**
```bash
dig DC01.ad.pearsonspecterlitt.com A +short
```
**flags:**
- `+short` — terse output: just the answer, not the full query/answer/authority sections.

## 2. ACTIVE DIRECTORY DOMAIN SERVICES

### INSTALLING AND PROMOTING THE FOREST

#### `Install-WindowsFeature` — INSTALL A WINDOWS SERVER ROLE

**what it does:** installs a windows server role or feature; `AD-Domain-Services` is the active directory domain services role itself, a prerequisite before a server can be promoted to a domain controller.

**template:**
```powershell
Install-WindowsFeature -Name <feature-name> [-IncludeManagementTools]
```
**example (2026-08-07):**
```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```
**flags:**
- `-Name` — the role or feature to install.
- `-IncludeManagementTools` — also installs the matching admin tools (the active directory powershell module, mmc snap-ins), not just the underlying role.

#### `Install-ADDSForest` — PROMOTE A SERVER TO THE FIRST DOMAIN CONTROLLER

**what it does:** creates a brand-new active directory forest and domain, and promotes the current server to be its first domain controller — a one-time, lab-defining operation.

**template:**
```powershell
Install-ADDSForest -DomainName <fqdn> -DomainNetbiosName <netbios-name>
```
**example (2026-08-07):**
```powershell
Install-ADDSForest -DomainName ad.pearsonspecterlitt.com -DomainNetbiosName PSL
```
**flags:**
- `-DomainName` — the fully qualified domain name of the new forest root domain.
- `-DomainNetbiosName` — the short, pre-windows-2000-style domain name (used in `DOMAIN\user` logins).
- other options — the dsrm recovery password, whether to also install dns, and the database/log/sysvol paths — are prompted for interactively or can be supplied as additional parameters; the logs left these on their defaults apart from the netbios name.

#### `Get-ADDomain` — READ DOMAIN-LEVEL INFORMATION

**what it does:** returns properties of the current (or a specified) active directory domain, such as its netbios name and, via `.UsersContainer`, the distinguished name of its default container for new user accounts.

**template:**
```powershell
Get-ADDomain [-Identity <domain-name>]
```
**example (2026-08-07):**
```powershell
Get-ADDomain
```
**example, used as a value source (2026-09-13):**
```powershell
(Get-ADDomain -Identity "ad.pearsonspecterlitt.com").UsersContainer
```

#### `Get-Service` — CHECK CORE DOMAIN-CONTROLLER SERVICES

**what it does:** reports a windows service's current status and startup type; checking `NTDS` (the directory service itself), `DNS`, and `Netlogon` together after a reboot confirms the domain controller came back up healthy before relying on it.

**template:**
```powershell
Get-Service <service-name>[,<service-name>...] | Select-Object Name,Status,StartType
```
**example (2026-09-03):**
```powershell
Get-Service NTDS,DNS,Netlogon | Select-Object Name,Status,StartType
```

### ORGANIZATIONAL UNITS

#### `New-ADOrganizationalUnit` — CREATE AN OU

**what it does:** creates a new organizational unit at a given path in the directory, as a container for organizing users, groups, and computers (and for targeting group policy).

**template:**
```powershell
New-ADOrganizationalUnit -Name "<ou-name>" -Path "<parent-distinguished-name>" -ProtectedFromAccidentalDeletion $true -PassThru
```
**example (2026-08-16):**
```powershell
New-ADOrganizationalUnit -Name "PSL-Users" -Path "DC=ad,DC=pearsonspecterlitt,DC=com" -ProtectedFromAccidentalDeletion $true -PassThru
```
**flags:**
- `-Name` / `-Path` — the new ou's name, and the distinguished name of the parent container it's created inside.
- `-ProtectedFromAccidentalDeletion` — when `$true`, blocks the ou (and anything inside it) from being deleted without first clearing this flag.
- `-PassThru` — print the created object instead of returning nothing.

#### `Get-ADOrganizationalUnit` — LIST OR READ OUS

**what it does:** lists ous matching a filter, or reads one specific ou by its distinguished name — used both to confirm the current ou structure and to check a specific ou's `ProtectedFromAccidentalDeletion` setting.

**template:**
```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name,DistinguishedName
Get-ADOrganizationalUnit -Identity "<distinguished-name>" -Properties <property>
```
**example (2026-08-16):**
```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name,DistinguishedName
```
**flags:**
- `-Filter *` — match every ou in the domain.
- `-Identity` — look up one specific ou by its distinguished name.
- `-Properties` — request additional attributes (like `ProtectedFromAccidentalDeletion`) that aren't returned by default.

### USER ACCOUNTS

#### `New-ADUser` — CREATE A DOMAIN USER ACCOUNT

**what it does:** creates a new active directory user account with the given identity, profile, and organizational attributes. accounts are commonly created disabled (`-Enabled $false`) so they can't authenticate until fully configured.

**template:**
```powershell
New-ADUser -Name "<full-name>" -DisplayName "<display-name>" -GivenName "<first>" -Surname "<last>" -SamAccountName "<logon-name>" -UserPrincipalName "<logon-name>@<domain>" -Title "<job-title>" -Department "<department>" -Path "<ou-distinguished-name>" -Enabled $false -PassThru
```
**example (2026-08-20):**
```powershell
New-ADUser -Name "Harvey Specter" -DisplayName "Harvey Specter" -GivenName "Harvey" -Surname "Specter" -SamAccountName "hspecter" -UserPrincipalName "hspecter@ad.pearsonspecterlitt.com" -Title "Partner" -Department "Legal" -Path "OU=Legal,OU=PSL-Users,DC=ad,DC=pearsonspecterlitt,DC=com" -Enabled $false -PassThru
```
**flags:**
- `-SamAccountName` — the old-style logon name (`DOMAIN\name`).
- `-UserPrincipalName` — the modern, email-style logon name (`name@domain`).
- `-Title` / `-Department` — free-text attributes used later for filtering and reporting.
- `-Path` — the ou the account is created in.
- `-Enabled` — whether the account can authenticate immediately; `$false` leaves it disabled.
- `-Description` — (for service/admin accounts) a free-text note on the account's purpose.
- `-PassThru` — print the created object.

#### `Get-ADUser` — READ ONE OR MORE USER ACCOUNTS

**what it does:** the main read/verification cmdlet for user accounts — used constantly to confirm a property (enabled state, group, lockout status, password timestamp) after a change, to search for accounts matching a filter, or, with `-Credential`, to test whether a given set of credentials is accepted at all.

**template:**
```powershell
Get-ADUser -Identity "<sam-account-name>" -Properties <property>[,<property>...] | Select-Object <fields>
Get-ADUser -Filter '<filter-expression>' [-SearchBase "<ou-distinguished-name>"] -Properties <property>
```
**example (2026-08-20):**
```powershell
Get-ADUser -Identity "hspecter" -Properties Title,Department | Select-Object Name,SamAccountName,UserPrincipalName,Enabled,Title,Department,DistinguishedName
```
**example, filtering by ou (2026-08-31):**
```powershell
Get-ADUser -Filter 'Enabled -eq $true' -SearchBase "OU=PSL-Users,DC=ad,DC=pearsonspecterlitt,DC=com" -Properties DisplayName,Department
```
**flags:**
- `-Identity` — look up one account directly by name.
- `-Filter` — a query expression for matching multiple accounts (e.g. `'Enabled -eq $true'`).
- `-SearchBase` — restrict the search to one ou (and, by default, everything beneath it).
- `-Properties` — request attributes not returned by default, such as `LockedOut`, `badPwdCount`, `PasswordLastSet`, or `DoesNotRequirePreAuth`.
- `-Server` — direct the query at a specific domain controller by name, rather than whichever one is discovered automatically.
- `-Credential <credential-object>` — run the lookup as a specific identity instead of the current session. a wrong credential fails with an authentication error and still counts as a failed sign-in attempt against the target account — this is how the lab generated controlled lockout attempts in 08-27 without an actual interactive sign-in.

### SECURITY GROUPS AND MEMBERSHIP

#### `New-ADGroup` — CREATE A SECURITY GROUP

**what it does:** creates a new active directory group, used to grant a set of permissions to its members collectively rather than to individual accounts.

**template:**
```powershell
New-ADGroup -Name "<group-name>" -SamAccountName "<group-name>" -GroupCategory Security -GroupScope <Global|DomainLocal|Universal> -Path "<ou-distinguished-name>" -Description "<description>" -PassThru
```
**example (2026-08-24):**
```powershell
New-ADGroup -Name "GG-PSL-User-Support" -SamAccountName "GG-PSL-User-Support" -GroupCategory Security -GroupScope Global -Path "OU=PSL-Admins,DC=ad,DC=pearsonspecterlitt,DC=com" -Description "Delegated password reset and account unlock permissions for PSL-Users" -PassThru
```
**flags:**
- `-GroupCategory Security` — a security group (can be granted permissions), as opposed to a distribution group (email-only).
- `-GroupScope` — `Global` groups can contain members from the same domain and be granted access anywhere in the forest; the lab used `Global` throughout.
- `-Path` — the ou the group object lives in.
- `-Description` — free-text note on the group's purpose.

#### `Get-ADGroup` — READ A GROUP'S PROPERTIES

**what it does:** reads a group's attributes, such as its description, category, scope, or sid.

**template:**
```powershell
Get-ADGroup -Identity "<group-name>" -Properties <property> | Select-Object <fields>
```
**example (2026-08-24):**
```powershell
Get-ADGroup -Identity "GG-PSL-User-Support" -Properties Description | Select-Object Name,SamAccountName,GroupCategory,GroupScope,Description,DistinguishedName
```
**flags:**
- `-Identity` — the group to read.
- `-Properties` — attributes not included by default, like `Description`.
- `.SID` — (a property access on the result, not a flag) pulls just the group's sid for use in a custom access rule.

#### `Add-ADGroupMember` — ADD A MEMBER TO A GROUP

**what it does:** adds one or more users, groups, or computers to an existing group.

**template:**
```powershell
Add-ADGroupMember -Identity "<group-name>" -Members "<member-sam-account-name>"[,"<member>"...]
```
**example (2026-08-24):**
```powershell
Add-ADGroupMember -Identity "GG-PSL-User-Support" -Members "benjamin-admin"
```

#### `Get-ADGroupMember` — LIST A GROUP'S MEMBERS

**what it does:** lists the direct (or, with `-Recursive`, nested) members of a group.

**template:**
```powershell
Get-ADGroupMember -Identity "<group-name>" [-Recursive] | Select-Object Name,SamAccountName,ObjectClass,DistinguishedName
```
**example (2026-08-24):**
```powershell
Get-ADGroupMember -Identity "GG-PSL-User-Support" | Select-Object Name,SamAccountName,ObjectClass,DistinguishedName
```
**flags:**
- `-Recursive` — expand nested group membership instead of only direct members.

#### `Get-ADPrincipalGroupMembership` — LIST WHICH GROUPS AN ACCOUNT BELONGS TO

**what it does:** the reverse lookup of `Get-ADGroupMember` — given a user (or computer), lists every group that account is a member of. used to confirm an account is (or isn't) in a privileged group before testing a scenario.

**template:**
```powershell
Get-ADPrincipalGroupMembership -Identity "<sam-account-name>" | Select-Object Name,GroupScope,GroupCategory
```
**example (2026-08-25):**
```powershell
Get-ADPrincipalGroupMembership -Identity "kbennett" | Select-Object Name,GroupScope,GroupCategory
```

### ACCOUNT CREDENTIALS AND STATE

#### `Set-ADAccountPassword` — SET OR RESET A USER'S PASSWORD

**what it does:** sets a new password on an account. used for both the initial password on a new account and for resetting an existing account's password, including resets performed under a delegated (non-domain-admin) identity.

**template:**
```powershell
Set-ADAccountPassword -Identity "<sam-account-name>" -Reset -NewPassword <secure-string-variable>
```
**example (2026-08-24):**
```powershell
Set-ADAccountPassword -Identity "benjamin-admin" -Reset -NewPassword $BenjaminAdminPassword
```
**flags:**
- `-Reset` — set the password administratively, with no need to know or supply the old one.
- `-NewPassword` — a `SecureString` variable (see `Read-Host -AsSecureString` below) holding the new password.
- `-Credential` — (when run as a delegated, non-elevated account against a specific server) supplies the identity actually performing the reset.

#### `Enable-ADAccount` / `Disable-ADAccount` — TOGGLE WHETHER AN ACCOUNT CAN SIGN IN

**what it does:** enables or disables an account. disabling is the standard way to retire or pause an account without deleting it; enabling is often the last step after a new account's password has been set.

**template:**
```powershell
Enable-ADAccount -Identity "<sam-account-name>"
Disable-ADAccount -Identity "<sam-account-name>"
```
**example (2026-08-24):**
```powershell
Enable-ADAccount -Identity "benjamin-admin"
```

#### `Unlock-ADAccount` — CLEAR A LOCKOUT

**what it does:** clears an account's lockout state after too many failed sign-in attempts tripped the domain's lockout threshold — the specific action a delegated "user support" permission is built to allow.

**template:**
```powershell
Unlock-ADAccount -Identity "<sam-account-name>" [-Credential <credential-object>] [-Server <dc-fqdn>]
```
**example (2026-08-27):**
```powershell
Unlock-ADAccount -Identity "kbennett" -Credential $BenjaminCredential -Server "DC01.ad.pearsonspecterlitt.com"
```
**flags:**
- `-Credential` — run the unlock as a specific account rather than the current session's identity, to prove the unlock works under the delegated account's own permissions.
- `-Server` — target a specific domain controller.

#### `Set-ADAccountControl` — TOGGLE A USER-ACCOUNT-CONTROL FLAG

**what it does:** sets low-level account-control flags directly; `-DoesNotRequirePreAuth` toggles whether the account can skip kerberos preauthentication — the setting at the center of an as-rep roasting scenario.

**template:**
```powershell
Set-ADAccountControl -Identity "<sam-account-name>" -DoesNotRequirePreAuth <$true|$false>
```
**example (2026-09-13):**
```powershell
Set-ADAccountControl -Identity "asrep-test" -DoesNotRequirePreAuth $true
```
**flags:**
- `-DoesNotRequirePreAuth` — `$true` disables the kerberos preauthentication requirement (the vulnerable state); `$false` restores it.

#### `Remove-Variable` — CLEAR A VARIABLE FROM MEMORY

**what it does:** deletes a powershell variable from the current session — used repeatedly to remove plaintext/secure-string password variables and credential objects as soon as they're no longer needed, minimizing how long sensitive material sits in memory. `Test-Path Variable:\<name>` is the companion check used to confirm a variable is really gone.

**template:**
```powershell
Remove-Variable <variable-name>[,<variable-name>...]
Test-Path Variable:\<variable-name>
```
**example (2026-08-24):**
```powershell
Remove-Variable BenjaminAdminPassword
```

### DOMAIN PASSWORD AND LOCKOUT POLICY

#### `Get-ADDefaultDomainPasswordPolicy` — READ THE DOMAIN'S PASSWORD/LOCKOUT POLICY

**what it does:** reads the domain-wide password and account-lockout policy — minimum length, complexity requirement, and lockout threshold/duration/observation window.

**template:**
```powershell
Get-ADDefaultDomainPasswordPolicy -Identity "<domain-fqdn>" | Select-Object <fields>
```
**example (2026-08-24):**
```powershell
Get-ADDefaultDomainPasswordPolicy -Identity "ad.pearsonspecterlitt.com" | Select-Object MinPasswordLength
```

#### `Set-ADDefaultDomainPasswordPolicy` — CHANGE THE DOMAIN'S LOCKOUT SETTINGS

**what it does:** changes the domain-wide password/lockout policy, such as enabling automatic lockout after a given number of failed attempts.

**template:**
```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "<domain-fqdn>" -LockoutThreshold <attempts> -LockoutDuration "<hh:mm:ss>" -LockoutObservationWindow "<hh:mm:ss>"
```
**example (2026-08-27):**
```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "ad.pearsonspecterlitt.com" -LockoutThreshold 10 -LockoutDuration "00:15:00" -LockoutObservationWindow "00:15:00"
```
**flags:**
- `-LockoutThreshold` — number of failed attempts before an account locks; `0` disables lockout entirely.
- `-LockoutDuration` — how long a lockout lasts before auto-clearing.
- `-LockoutObservationWindow` — how long the failed-attempt counter is tracked before resetting to zero.

#### `Get-ADFineGrainedPasswordPolicy` — CHECK FOR PER-GROUP PASSWORD POLICIES

**what it does:** lists any fine-grained password policies, which can override the default domain policy for specific users or groups. an empty result confirms everyone falls back to the one default policy.

**template:**
```powershell
Get-ADFineGrainedPasswordPolicy -Filter *
```

## 3. DELEGATED PERMISSIONS (ACLS)

this is a multi-step pattern rather than a single command: fine-grained active directory delegation (like "can reset passwords but nothing else") isn't exposed through a simple cmdlet, so it's built by hand as a `.net` access-control object and written back onto an ou.

#### `Get-Acl` / `Set-Acl` (ON AN `AD:\` PATH) — READ AND WRITE AN OU'S PERMISSIONS

**what it does:** `Get-Acl` reads an object's full access control list (acl) as an in-memory object that can be edited; `Set-Acl` writes an edited acl back. prefixing the path with `AD:\` targets an active directory object instead of a file system path.

**template:**
```powershell
$Acl = Get-Acl -Path "AD:\<distinguished-name>"
Set-Acl -Path "AD:\<distinguished-name>" -AclObject $Acl
```
**example (2026-08-24):**
```powershell
$Acl = Get-Acl -Path $TargetOU
Set-Acl -Path $TargetOU -AclObject $Acl
```
note: always capture an unmodified copy (e.g. `$OriginalAcl = Get-Acl -Path $TargetOU`) before editing, as a rollback point.

#### `[System.DirectoryServices.ActiveDirectoryAccessRule]::new(...)` — BUILD ONE PERMISSION ENTRY IN MEMORY

**what it does:** constructs a single access control entry (ace) — "this identity is allowed/denied this specific right, optionally only on this specific attribute, optionally only on objects of this specific class" — without touching the directory until it's added to an acl and written back with `Set-Acl`.

**template:**
```powershell
[System.DirectoryServices.ActiveDirectoryAccessRule]::new(
    <identity-sid>,
    [System.DirectoryServices.ActiveDirectoryRights]::<right>,
    [System.Security.AccessControl.AccessControlType]::Allow,
    <attribute-or-right-guid>,
    [System.DirectoryServices.ActiveDirectorySecurityInheritance]::Descendents,
    <object-class-guid>
)
```
**example, the password-reset permission (2026-08-24):**
```powershell
[System.DirectoryServices.ActiveDirectoryAccessRule]::new($GroupSID,[System.DirectoryServices.ActiveDirectoryRights]::ExtendedRight,[System.Security.AccessControl.AccessControlType]::Allow,$ResetPasswordGuid,[System.DirectoryServices.ActiveDirectorySecurityInheritance]::Descendents,$UserClassGuid)
```
**parameters:**
- identity — the sid of the user or group being granted the right (from `(Get-ADGroup -Identity "...").SID`).
- right type — `ExtendedRight` for special operations like "reset password"; `WriteProperty` for permission to write a specific attribute (like `lockoutTime`, used for the unlock permission).
- the guid — identifies exactly which extended right or attribute this rule covers (each one has its own fixed guid).
- inheritance — `Descendents` applies the rule to objects underneath the target (e.g. every user inside an ou), not the ou object itself.
- the object-class guid — restricts the rule to objects of one class (e.g. `user`), narrowing where it applies.
- once built, the rule is added to the in-memory acl with `$Acl.AddAccessRule($Rule)` and only takes effect once that acl is written back with `Set-Acl`.

## 4. CREDENTIAL HANDLING IN POWERSHELL

#### `Read-Host -AsSecureString` — PROMPT FOR A PASSWORD WITHOUT DISPLAYING IT

**what it does:** prompts interactively for input and masks it as it's typed, storing the result as an encrypted `SecureString` in memory rather than plain text.

**template:**
```powershell
$Password = Read-Host "<prompt text>" -AsSecureString
```
**example (2026-08-24):**
```powershell
$BenjaminAdminPassword = Read-Host "Enter password for benjamin-admin" -AsSecureString
```
**flags:**
- `-AsSecureString` — mask the typed input and return a `SecureString` instead of plain text; the resulting variable feeds directly into cmdlets like `Set-ADAccountPassword -NewPassword`, and should be cleared with `Remove-Variable` once it's no longer needed.

#### `Get-Credential` — PROMPT FOR A FULL USERNAME + PASSWORD CREDENTIAL

**what it does:** opens a credential prompt (username pre-filled, password masked) and returns a `PSCredential` object, used wherever a cmdlet needs a full identity to act as, such as joining a computer to the domain.

**template:**
```powershell
$Credential = Get-Credential -UserName "<domain>\<user>" -Message "<prompt text>"
```
**example (2026-08-30):**
```powershell
$DomainJoinCredential = Get-Credential -UserName "PSL\Administrator" -Message "Enter the password for Administrator"
```

#### `[pscredential]::new(...)` — BUILD A CREDENTIAL OBJECT FROM A USERNAME AND A SECURE STRING

**what it does:** constructs a `PSCredential` object programmatically out of a username string and an already-captured `SecureString` password, rather than prompting interactively each time — useful when the same credential is reused across several commands.

**template:**
```powershell
$Credential = [pscredential]::new("<domain>\<user>", $SecureStringPassword)
```
**example (2026-08-27):**
```powershell
$KbennettWrongCredential = [pscredential]::new("PSL\kbennett",$KbennettWrongPassword)
```

#### `runas` — RUN A PROGRAM AS A DIFFERENT USER

**what it does:** launches a program under a different account's credentials from an already-signed-in windows session — used when the signed-in account can't open an elevated console directly (e.g. a delegated account with ad permissions but no local administrator rights), to get a session running as that account instead.

**template:**
```
runas /user:<domain>\<user> <program>
```
**example (2026-08-25):**
```
runas /user:PSL\benjamin-admin powershell
```
**flags:**
- `/user:<domain>\<user>` — the account to run the program as; prompts for its password.

## 5. DOMAIN JOIN AND TRUST

#### `Get-ADDomainController` — READ A DOMAIN CONTROLLER'S IDENTITY

**what it does:** confirms a domain controller's hostname, domain, ip address, site, and whether it's a global catalog — a baseline check before relying on it to join or authenticate other machines.

**template:**
```powershell
Get-ADDomainController -Identity "<dc-name>" -Server "<dc-fqdn>" | Select-Object HostName,Domain,IPv4Address,Site,IsGlobalCatalog
```
**example (2026-08-30):**
```powershell
Get-ADDomainController -Identity "DC01" -Server "DC01.ad.pearsonspecterlitt.com" | Select-Object HostName,Domain,IPv4Address,Site,IsGlobalCatalog
```

#### `Get-CimInstance Win32_ComputerSystem` — CHECK A MACHINE'S CURRENT NAME AND DOMAIN

**what it does:** reads the computer's current name and whether (and to which domain or workgroup) it's joined — the standard baseline check before and after a domain join.

**template:**
```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
```

#### `Add-Computer` — RENAME AND/OR JOIN A MACHINE TO THE DOMAIN

**what it does:** joins the local computer to a domain, optionally renaming it and placing its new computer object in a specific ou, all in one operation (and one restart) rather than renaming and joining separately.

**template:**
```powershell
Add-Computer -DomainName "<domain-fqdn>" -Server "<dc-fqdn>" -OUPath "<ou-distinguished-name>" -NewName "<new-computer-name>" -Credential <credential-object> -PassThru -Verbose
```
**example (2026-08-30):**
```powershell
Add-Computer -DomainName "ad.pearsonspecterlitt.com" -Server "DC01.ad.pearsonspecterlitt.com" -OUPath "OU=Workstations,DC=ad,DC=pearsonspecterlitt,DC=com" -NewName "WS01" -Credential $DomainJoinCredential -PassThru -Verbose
```
**flags:**
- `-OUPath` — where the new computer object should land, instead of the default `Computers` container.
- `-NewName` — rename the computer as part of the same operation.
- `-Credential` — the domain account authorized to join computers.
- `-PassThru` / `-Verbose` — print whether it succeeded, and show the join's progress and target details.
- note: this must run from an elevated (run as administrator) powershell session — membership in the local administrators group alone isn't enough, due to user account control.

#### `Restart-Computer` — REBOOT TO APPLY THE JOIN

**what it does:** restarts the machine, which a domain join requires before the new domain membership takes full effect.

**template:**
```powershell
Restart-Computer
```

#### `Test-ComputerSecureChannel` — VERIFY THE COMPUTER'S TRUST WITH THE DOMAIN

**what it does:** tests whether a domain-joined computer's secure channel (its own trust relationship with a domain controller) is intact — returns `True`/`False`, and with `-Verbose` explains the result in plain language.

**template:**
```powershell
Test-ComputerSecureChannel -Server "<dc-fqdn>" -Verbose
```
**example (2026-08-30):**
```powershell
Test-ComputerSecureChannel -Server "DC01.ad.pearsonspecterlitt.com" -Verbose
```
**flags:**
- `-Server` — test against a specific domain controller.
- `-Verbose` — print a descriptive status line in addition to the `True`/`False` result.

#### `Restart-Service Netlogon` — REPAIR A SECURE CHANNEL AFTER A DNS CHANGE

**what it does:** restarts the netlogon service, which is what actually locates and re-establishes contact with a domain controller. a secure channel can come up broken if a workstation's dns still pointed at a domain controller's old address when netlogon first started — restarting the service lets it rediscover the domain controller at its current address.

**template:**
```powershell
Restart-Service Netlogon
```
**example (2026-09-02):** run on `WS01` right after a `Test-ComputerSecureChannel` came back `False` following the host-only network migration; a repeat test came back `True` afterward.

#### `Get-ADComputer` — READ A COMPUTER OBJECT

**what it does:** reads (or confirms the absence of) a computer account in active directory — used before a domain join to prove no stale object already exists, and afterward to confirm the new object's name, enabled state, dns hostname, and operating system.

**template:**
```powershell
Get-ADComputer -Filter '<filter-expression>' | Select-Object Name,Enabled,DistinguishedName
Get-ADComputer -Identity "<computer-name>" -Server "<dc-fqdn>" -Properties DNSHostName,OperatingSystem,Enabled | Select-Object Name,Enabled,DNSHostName,OperatingSystem,DistinguishedName
```
**example (2026-08-30):**
```powershell
Get-ADComputer -Filter 'Name -eq "WS01" -or Name -eq "WS02"' | Select-Object Name,Enabled,DistinguishedName
```

## 6. GROUP POLICY AND AUDITING

### CREATING AND LINKING GPOS

#### `New-GPO` — CREATE A NEW GROUP POLICY OBJECT

**what it does:** creates a new, empty gpo; its actual settings are configured afterward through the group policy management console, since the `GroupPolicy` powershell module has no dedicated cmdlets for editing individual audit or security settings.

**template:**
```powershell
New-GPO -Name "<gpo-name>" -Comment "<description>"
```
**example (2026-09-07):**
```powershell
New-GPO -Name "PSL-WS01-Auditing" -Comment "Audit policy for WS01 controlled lab scenarios"
```

#### `gpmc.msc` — OPEN GROUP POLICY MANAGEMENT

**what it does:** launches the group policy management console (gui), used to edit a gpo's advanced audit policy and security options settings.

**template:**
```
gpmc.msc
```

#### `Set-GPPermission` / `Get-GPPermission` — CONTROL AND CHECK WHO CAN READ OR APPLY A GPO

**what it does:** `Set-GPPermission` grants a specific permission level on a gpo to a user, group, or computer; `Get-GPPermission` lists the current permissions. a gpo only takes effect on a computer that can both read it (usually via `Authenticated Users`) and apply it — scoped down to specific computers through security filtering.

**template:**
```powershell
Set-GPPermission -Name "<gpo-name>" -TargetName "<account-or-group>" -TargetType <Group|Computer|User> -PermissionLevel <GpoRead|GpoApply> [-Replace]
Get-GPPermission -Name "<gpo-name>" -All
```
**example (2026-09-07):**
```powershell
Set-GPPermission -Name "PSL-WS01-Auditing" -TargetName "Authenticated Users" -TargetType Group -PermissionLevel GpoRead -Replace
Set-GPPermission -Name "PSL-WS01-Auditing" -TargetName "WS01" -TargetType Computer -PermissionLevel GpoApply
```
**flags:**
- `-TargetName` / `-TargetType` — who the permission applies to, and what kind of principal they are.
- `-PermissionLevel` — `GpoRead` (can see the gpo) or `GpoApply` (the gpo's settings actually take effect) — granting `GpoApply` to one specific computer, rather than to the whole `Authenticated Users` group, is how a gpo is scoped to exactly one machine.
- `-Replace` — replace the default permission entirely, rather than adding to it.
- `-All` — (on `Get-GPPermission`) show every permission entry, not just a specific trustee.

#### `New-GPLink` — LINK A GPO TO AN OU

**what it does:** links an existing gpo to an ou (or domain/site), so it's evaluated for objects inside that container; a gpo with no link never actually applies anywhere.

**template:**
```powershell
New-GPLink -Name "<gpo-name>" -Target "<ou-distinguished-name>" -LinkEnabled Yes
```
**example (2026-09-07):**
```powershell
New-GPLink -Name "PSL-WS01-Auditing" -Target "OU=Workstations,DC=ad,DC=pearsonspecterlitt,DC=com" -LinkEnabled Yes
```
**flags:**
- `-Target` — the ou (or domain/site) to link the gpo to.
- `-LinkEnabled` — whether the link is active (`Yes`) or present but disabled (`No`).

#### `Backup-GPO` — SNAPSHOT A GPO BEFORE CHANGING IT

**what it does:** exports a gpo's current settings to a folder on disk, as a restore point before making changes to a shared policy like the default domain policy.

**template:**
```powershell
Backup-GPO -Name "<gpo-name>" -Path "<backup-folder>"
```
**example (2026-08-27):**
```powershell
Backup-GPO -Name "Default Domain Policy" -Path $GpoBackupPath
```

#### `Get-GPInheritance` — SHOW WHICH GPOS APPLY AT A GIVEN LOCATION

**what it does:** lists the gpos linked at a specific point in the directory (and, via `.GpoLinks`, their order and enabled/enforced state) — a quick way to see what's already in effect before adding something new.

**template:**
```powershell
(Get-GPInheritance -Target "<distinguished-name>").GpoLinks | Select-Object DisplayName,Enabled,Enforced,Order
```
**example (2026-08-27):**
```powershell
(Get-GPInheritance -Target "DC=ad,DC=pearsonspecterlitt,DC=com").GpoLinks | Select-Object DisplayName,Enabled,Enforced,Order
```

#### `Get-GPOReport` — EXPORT A GPO'S FULL SETTINGS AS A READABLE REPORT

**what it does:** generates a full report of every setting configured inside a gpo, in either raw `Xml` or a browser-friendly `Html` form — used to inspect settings that have no dedicated read cmdlet of their own.

**template:**
```powershell
Get-GPOReport -Name "<gpo-name>" -ReportType <Html|Xml> -Path "<output-file>"
```
**example (2026-09-05):**
```powershell
Get-GPOReport -Name "Default Domain Policy" -ReportType Html -Path "$env:TEMP\Default-Domain-Policy.html"
```
**flags:**
- `-ReportType` — `Html` for a formatted, readable report; `Xml` for raw structured data.
- `-Path` — where to write the report file.

#### `Invoke-Item` — OPEN A FILE IN ITS DEFAULT APPLICATION

**what it does:** opens a file using whatever application windows has associated with its type — used to open a generated `.html` gpo report directly in a browser.

**template:**
```powershell
Invoke-Item "<file-path>"
```

### APPLYING AND CONFIRMING POLICY

#### `gpupdate` — FORCE AN IMMEDIATE POLICY REFRESH

**what it does:** refreshes group policy on the local machine immediately, instead of waiting for the normal background refresh interval — essential after linking or editing a gpo when you want to test the result right away.

**template:**
```
gpupdate /Target:<Computer|User> /Force
```
**example (2026-09-07):**
```
gpupdate /Target:Computer /Force
```
**flags:**
- `/Target:Computer` or `/Target:User` — refresh only computer-side or only user-side policy (omit to refresh both).
- `/Force` — reapply every policy setting, not just ones changed since the last refresh.

#### `gpresult` — SHOW WHICH GPOS ACTUALLY APPLIED

**what it does:** reports the resultant set of policy (rsop) for the current computer or user — which gpos were applied, which were filtered out (and why), and what security groups the computer/user belongs to. the definitive way to confirm a gpo is (or isn't) reaching its intended target.

**template:**
```
gpresult /Scope <Computer|User> /R
```
**example (2026-08-31):**
```
gpresult /Scope User /R
```
**flags:**
- `/Scope Computer` or `/Scope User` — report on computer-side or user-side policy.
- `/R` — a readable summary (applied gpos, filtered-out gpos and why, group membership) rather than the full raw rsop data.

### AUDIT POLICY

#### `auditpol /get` — READ EFFECTIVE AUDIT SETTINGS

**what it does:** shows what's actually being audited on this machine right now, either for every category (`/category:*`) or one specific subcategory by name — the ground truth for whether a given type of event will actually generate a log entry.

**template:**
```
auditpol /get /category:*
auditpol /get /subcategory:"<subcategory-name>"
```
**example (2026-09-05):**
```
auditpol /get /category:*
```
**example, checking one setting (2026-09-13):**
```
auditpol /get /subcategory:"Kerberos Authentication Service"
```
**flags:**
- `/category:*` — show every category and subcategory.
- `/subcategory:"<name>"` — show just one named subcategory.
- each row's setting is one of `No Auditing`, `Success`, `Failure`, or `Success and Failure`.

#### `auditpol /backup` — SAVE THE CURRENT AUDIT POLICY TO A FILE

**what it does:** exports the complete current audit policy to a `.csv` file, as a restore point before making configuration changes. `Get-Item` is the companion check used afterward to confirm the backup file actually landed on disk.

**template:**
```
auditpol /backup /file:"<path>.csv"
```
```powershell
Get-Item "<path>.csv" | Select-Object FullName,Length,LastWriteTime
```
**example (2026-09-05):**
```
auditpol /backup /file:"C:\LabBackups\AuditPolicy\DC01-audit-before-2026-09-06.csv"
```

#### `Get-ItemProperty` (ON THE LSA REGISTRY KEY) — CHECK THE LEGACY-AUDIT-POLICY OVERRIDE

**what it does:** reads a specific registry value — `SCENoApplyLegacyAuditPolicy`, under the lsa key — which controls whether windows' modern, detailed audit subcategories take priority over the older, broad audit categories. the gpo setting "audit: force audit policy subcategory settings ... to override audit policy category settings" is what actually writes this value.

**template:**
```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name "SCENoApplyLegacyAuditPolicy" | Select-Object SCENoApplyLegacyAuditPolicy
```
reading the result: `1` means the override is enabled (detailed subcategories win); the property not existing yet means the override has never been set — the legacy default.

### READING SECURITY EVENTS

#### `Get-WinEvent -FilterHashtable` — SEARCH THE EVENT LOG FOR SPECIFIC EVENTS

**what it does:** the core forensic/audit-evidence tool used throughout the lab scenarios — searches a given event log for events matching an id and time window, then (often piped through `Where-Object`) narrows further by matching text inside the event's message, such as a specific username.

**template:**
```powershell
Get-WinEvent -FilterHashtable @{LogName="<log-name>";Id=<event-id>;StartTime=(Get-Date).AddMinutes(-<n>)} | Where-Object {$_.Message -match '<pattern>'} | Select-Object -First <n> TimeCreated,Id,RecordId,MachineName,Message | Format-List
```
**example, a kerberos ticket-request event (2026-09-09):**
```powershell
Get-WinEvent -FilterHashtable @{LogName="Security";Id=4768;StartTime=(Get-Date).AddMinutes(-15)} | Where-Object {$_.Message -match '\bkbennett\b'} | Select-Object -First 1 TimeCreated,Id,RecordId,MachineName,Message | Format-List
```
**flags:**
- `-FilterHashtable` — the search criteria: `LogName` (almost always `Security` here), `Id` (one event id, or a comma-separated list like `4624,4672` to match any of several at once), and `StartTime` (only events at or after this time — `(Get-Date).AddMinutes(-n)`/`AddHours(-n)` expresses "the last n minutes/hours").
- `Where-Object {$_.Message -match '<pattern>'}` — a regular-expression filter on the event's message body, commonly `'\busername\b'` to match a whole word only.
- `-First <n>` — limit to the newest n matching events.
- useful event ids seen in the logs: `4624` successful logon, `4672` special/admin privileges assigned to a logon, `4688` new process created, `4732`/`4733` member added to/removed from a security-enabled local group, `4738` a user account was changed, `4740` account locked out, `4767` account unlocked, `4768` kerberos tgt requested, `5145` a network share permission check.

## 7. FILE SHARES AND NTFS PERMISSIONS

### CREATING SHARES AND FOLDERS

#### `New-Item` — CREATE A FOLDER OR FILE

**what it does:** creates a new directory or file; can also write a known string directly into a new file's contents in one step.

**template:**
```powershell
New-Item -Path "<path>" -ItemType Directory [-Force]
New-Item -Path "<path>" -ItemType File -Value "<content>"
```
**example (2026-09-09):**
```powershell
New-Item -Path "C:\LabShares\PSL-Support-Private" -ItemType Directory -ErrorAction Stop
New-Item -Path "C:\LabShares\PSL-Support-Private\mock-confidential.txt" -ItemType File -Value "CTF{SMB0dy_l3ft_th3_d00r_0p3n}" -ErrorAction Stop
```
**flags:**
- `-ItemType Directory` or `-ItemType File` — what kind of item to create.
- `-Value` — (files only) initial text content.
- `-Force` — create any missing parent folders too, without erroring if the item already exists.
- `-ErrorAction Stop` — turn a normally non-fatal error into a terminating one, so a script stops rather than continuing on a bad assumption.

#### `Get-SmbShare` / `New-SmbShare` — LIST AND CREATE SMB (NETWORK) SHARES

**what it does:** `Get-SmbShare` lists the shares currently published from this machine; `New-SmbShare` publishes a folder as a new share with its initial permission grants.

**template:**
```powershell
Get-SmbShare | Select-Object Name,Path,Description
New-SmbShare -Name "<share-name>" -Path "<folder-path>" -FullAccess "<account-or-group>" -ReadAccess "<account-or-group>"[,"<account-or-group>"...]
```
**example (2026-09-11):**
```powershell
New-SmbShare -Name "PSL-Support-Private" -Path "C:\LabShares\PSL-Support-Private" -FullAccess "BUILTIN\Administrators" -ReadAccess "PSL\GG-PSL-User-Support","PSL\Domain Users"
```
**flags:**
- `-Name` — the share's network name (what clients connect to, e.g. `\\server\name`).
- `-Path` — the local folder being shared.
- `-FullAccess` / `-ReadAccess` / `-ChangeAccess` — the share-level permission grants, by account or group, set at creation time.

### SHARE PERMISSIONS

#### `Get-SmbShareAccess` / `Revoke-SmbShareAccess` — READ AND REMOVE SHARE-LEVEL PERMISSIONS

**what it does:** `Get-SmbShareAccess` lists who currently has what share-level access; `Revoke-SmbShareAccess` removes one account or group's access from an existing share, separate from the underlying ntfs folder permissions that `icacls` controls.

**template:**
```powershell
Get-SmbShareAccess -Name "<share-name>" | Select-Object AccountName,AccessControlType,AccessRight
Revoke-SmbShareAccess -Name "<share-name>" -AccountName "<account-or-group>" -Force
```
**example (2026-09-11):**
```powershell
Revoke-SmbShareAccess -Name "PSL-Support-Private" -AccountName "PSL\Domain Users" -Force
```
**flags:**
- `-AccountName` — whose access to revoke.
- `-Force` — skip the interactive confirmation prompt.

### NTFS PERMISSIONS (`ICACLS`)

#### `icacls` — INSPECT AND EDIT FOLDER/FILE PERMISSIONS

**what it does:** the command-line tool for reading and modifying ntfs permissions. each entry shown is formatted as `account:(flags)(right)`, where inheritance flags describe how the entry propagates to subfolders and files.

**template, inspecting:**
```
icacls "<path>" /T
```
**template, replacing all explicit permissions:**
```
icacls "<path>" /grant:r "<account>:(<inheritance-flags>)<right>" ["<account>:(...)<right>" ...]
```
**template, dropping inherited permissions:**
```
icacls "<path>" /inheritancelevel:r
```
**template, removing one account's explicit grant:**
```
icacls "<path>" /remove:g "<account>"
```
**example, inspecting (2026-09-11):**
```
icacls "C:\LabShares\PSL-Support-Private" /T
```
**example, granting (2026-09-11):**
```
icacls "C:\LabShares\PSL-Support-Private" /grant:r "BUILTIN\Administrators:(OI)(CI)F" "NT AUTHORITY\SYSTEM:(OI)(CI)F" "PSL\GG-PSL-User-Support:(OI)(CI)RX" "PSL\Domain Users:(OI)(CI)RX"
```
**flags:**
- `/T` — recurse into subfolders and files, listing permissions for all of them.
- `/grant:r "<account>:(...)<right>"` — replace (`:r`) that account's existing explicit permissions with the ones given, rather than adding to them.
- `/inheritancelevel:r` — remove inherited permission entries, leaving only explicit ones.
- `/remove:g "<account>"` — remove one account's explicit grant entirely.
- inheritance/right codes seen in the logs: `I` inherited (came from the parent folder), `OI` object inherit (files inside inherit it), `CI` container inherit (subfolders inherit it), `IO` inherit-only (applies to contents, not the folder carrying the rule), `F` full control, `RX` read and execute, `M` modify.

### LOCAL GROUP MEMBERSHIP

#### `Get-LocalGroupMember` / `Add-LocalGroupMember` / `Remove-LocalGroupMember` — READ AND EDIT A LOCAL GROUP'S MEMBERS

**what it does:** these three manage membership in a machine's own local groups (like the local `Administrators` group), as distinct from domain security groups — `Get-LocalGroupMember` lists current members (and whether each comes from active directory or is purely local), `Add-LocalGroupMember` grants a domain account local-admin rights on that one machine, and `Remove-LocalGroupMember` takes it away again.

**template:**
```powershell
Get-LocalGroupMember -Group "<local-group-name>" | Select-Object Name,ObjectClass,PrincipalSource
Add-LocalGroupMember -Group "<local-group-name>" -Member "<domain>\<account>"
Remove-LocalGroupMember -Group "<local-group-name>" -Member "<domain>\<account>"
```
**example (2026-09-14):**
```powershell
Get-LocalGroupMember -Group "Administrators" | Select-Object Name,ObjectClass,PrincipalSource
Add-LocalGroupMember -Group "Administrators" -Member "PSL\kbennett"
Remove-LocalGroupMember -Group "Administrators" -Member "PSL\kbennett"
```
**flags:**
- `-Group` — the local group to read or edit (built-in groups like `Administrators` are referenced by name).
- `-Member` — the account being added or removed; a domain account is written as `DOMAIN\name`.
- `PrincipalSource` in the output shows `ActiveDirectory` for a domain account versus `Local` for a purely local one — the quick way to spot that a domain user has been granted local admin rights.

## 8. ATTACKER TOOLING (KALI)

### SMB ACCESS TESTING

#### `smbclient` — CONNECT TO AND BROWSE AN SMB SHARE

**what it does:** connects to a windows smb share as a given user and drops into an interactive (or scripted, via `-c`) ftp-like shell for listing and retrieving files — the main tool for demonstrating what a given set of credentials can and can't access on a share.

**template:**
```bash
smbclient "//<server-fqdn>/<share-name>" -U "<domain>/<username>"
smbclient '//<server-fqdn>/<share-name>' -U '<domain>/<username>' -c '<command>'
```
**example, interactive (2026-09-11):**
```bash
smbclient "//WS01.ad.pearsonspecterlitt.com/PSL-Support-Private" -U "PSL/kbennett"
```
**example, one-shot (2026-09-14):**
```bash
smbclient '//WS01.ad.pearsonspecterlitt.com/C$' -U 'PSL/kbennett' -c 'ls'
```
**flags:**
- `-U "<domain>/<user>"` — the account to authenticate as; prompts for its password.
- `-c '<command>'` — run one command non-interactively and exit, instead of dropping into the `smb: \>` shell.
- inside the interactive shell: `ls` lists the current directory, `more <file>` downloads and displays a text file, `exit` closes the connection.
- common results: `NT_STATUS_ACCESS_DENIED` on the initial connection means no share-level access at all; the same error on a specific action after connecting successfully means share-level access is fine but the ntfs folder/file permissions deny that action.

### AS-REP ROASTING

#### `impacket-GetNPUsers` — REQUEST (AND TEST FOR) AS-REP ROASTABLE ACCOUNTS

**what it does:** requests a kerberos ticket for a given account without supplying a password first. if the account has kerberos preauthentication disabled, the domain controller hands back ticket material encrypted with that account's password hash, which can be saved and attacked offline; if preauthentication is required (the normal, safe default), the request is simply refused.

**template:**
```bash
impacket-GetNPUsers "<domain>/<username>" -dc-ip <dc-ip> -no-pass [-format hashcat -outputfile <file>]
```
**example, a baseline test against a protected account (2026-09-13):**
```bash
impacket-GetNPUsers "ad.pearsonspecterlitt.com/asrep-test" -dc-ip 192.168.190.10 -no-pass
```
**example, capturing crackable material (2026-09-13):**
```bash
impacket-GetNPUsers "ad.pearsonspecterlitt.com/asrep-test" -dc-ip 192.168.190.10 -no-pass -format hashcat -outputfile asrep-test.asrep
```
**flags:**
- `-dc-ip` — the domain controller to query directly.
- `-no-pass` — don't prompt for a password; the whole point is testing whether one is needed at all.
- `-format hashcat` — write any captured material in the format hashcat's as-rep mode expects.
- `-outputfile` — save the captured material to a file instead of only printing it.
- result `doesn't have UF_DONT_REQUIRE_PREAUTH set` means the account is safe (preauthentication required); a returned `$krb5asrep$...` string means the account is roastable.

#### `hashcat` — CRACK A CAPTURED HASH BY BRUTE FORCE

**what it does:** attempts to recover the plaintext password behind a captured hash (here, an as-rep hash) by trying candidate passwords according to a chosen attack mode and pattern, until one produces a matching hash.

**template, detecting hardware:**
```bash
hashcat -I
```
**template, mask attack:**
```bash
hashcat -m <hash-mode> -a 3 <hash-file> '<mask-pattern>'
```
**example (2026-09-13):**
```bash
hashcat -m 32200 -a 3 asrep-test.asrep '?d?d?d?dAa!'
```
**flags:**
- `-I` — print detected hardware (cpu/gpu) backends available for cracking.
- `-m <mode>` — the hash type; `32200` is kerberos 5, etype 18, as-rep.
- `-a 3` — attack mode 3, a mask attack (brute-forcing a pattern), as opposed to a wordlist attack.
- the mask string — built from placeholders: `?d` tries one digit (0–9) in that position; literal characters (like the trailing `Aa!` here) are fixed and tried as-is. `?d?d?d?dAa!` tries every four-digit prefix followed by the fixed suffix `Aa!`.
- a `Status...........: Cracked` line, followed by the hash line ending in `:<password>`, reports the recovered plaintext.

## 9. QUICK IDENTITY CHECKS

#### `whoami` — SHOW THE CURRENT SIGNED-IN IDENTITY

**what it does:** prints the account the current shell session is running as, in `domain\username` form — a fast sanity check of which identity a test is actually running under, on both windows and linux.

**template:**
```
whoami
```
**example (2026-08-25):**
```
whoami
```

#### `[System.Security.Principal.SecurityIdentifier]` — TRANSLATE A SID TO AN ACCOUNT NAME

**what it does:** event log entries often show a raw security identifier (sid) rather than a readable name; this constructs a sid object from that string and translates it back to a `domain\username` form.

**template:**
```powershell
$Sid = [System.Security.Principal.SecurityIdentifier]::new("<sid-string>")
$Sid.Translate([System.Security.Principal.NTAccount]).Value
```
**example (2026-09-14):**
```powershell
$memberSid = [System.Security.Principal.SecurityIdentifier]::new("S-1-5-21-1881315258-3822834566-1441680494-1106")
$memberSid.Translate([System.Security.Principal.NTAccount]).Value
```
