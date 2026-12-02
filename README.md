# Active Directory Home Lab

A virtualized Windows domain environment built to practice the core tasks of IT helpdesk and desktop support: account management, access control, Group Policy, and troubleshooting.

## Overview

I built a Windows Server 2022 domain controller and a Windows 11 domain-joined client in Oracle VirtualBox, using only free evaluation software. I then managed users, groups, shared folders and Group Policy the way a helpdesk or junior admin would, and documented the problems I ran into and how I fixed them.

## Environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | Windows Server 2022 Standard Evaluation, hostname DC01, IP 192.168.100.10 |
| Client | Windows 11 Enterprise Evaluation, hostname WIN11-CLIENT, IP 192.168.100.20 |
| Domain | lab.local |
| Network | Isolated virtual network (LabNet), 192.168.100.0/24, DNS served by DC01 |
| Resources | 2 GB RAM per VM on a laptop with [your RAM] |

### Network diagram

```
   +------------------+           +----------------------+
   | DC01             |           | WIN11-CLIENT         |
   | AD DS + DNS      |<--------->| Domain member        |
   | 192.168.100.10   |  LabNet   | 192.168.100.20       |
   +------------------+           +----------------------+
```

## What I built

- **Active Directory Domain Services** with a new forest, lab.local, and integrated DNS
- **OU structure:** LabCorp with Users, Computers, Groups and Admins; department OUs for HR, Finance, Sales and IT
- **26 user accounts** created in bulk with a PowerShell script reading a CSV file
- **5 security groups** (HR-Staff, Finance-Staff, Sales-Staff, IT-Staff, Helpdesk) with users assigned by department
- **Delegated helpdesk role:** a separate account (vj-admin) in the Helpdesk group, given only password-reset and read permissions on the Users OU instead of Domain Admin rights
- **Shared folders** for Finance, HR and Public, using combined share and NTFS permissions
- **Group Policy Objects:**
  - Default Domain Policy: password length, complexity, maximum age, account lockout
  - Map Network Drives: department drives with item-level targeting by security group
  - User Restrictions: command prompt and Control Panel blocked for Sales and HR

## Key commands used

```powershell
# Create OUs
New-ADOrganizationalUnit -Name "LabCorp" -Path "DC=lab,DC=local"

# Bulk-create users from CSV (see scripts/ folder)
Import-Csv C:\Lab\users.csv | ForEach-Object { New-ADUser ... }

# Verify
Get-ADDomain
Get-ADUser -Filter * | Measure-Object

# On the client
gpupdate /force
gpresult /r
```

## Helpdesk tasks practiced

- Password resets with forced change at next logon
- Unlocking locked-out accounts
- Disabling and re-enabling accounts
- Moving users between OUs and changing group membership
- Joining and rejoining a PC to the domain
- Verifying applied policies with gpresult

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| Installer error: Windows cannot find the Microsoft Software License Terms | Corrupt or incomplete ISO / unattended install interfering | Re-downloaded the ISO, recreated the VM with unattended install skipped |
| Extension Pack install failed: Administrators group membership required | VirtualBox not running elevated | Ran VirtualBox as administrator |
| DC01 Address Leases showed 192.168.100.100, while client still showed 169.254.x.x (Preferred) | VirtualBox LabNet had Promiscuous Mode set to Deny, blocking virtual network frames/broadcasts between VMs on the network. | Change Promiscuous Mode from Deny to Allow All on LabNet, then run ipconfig /release and ipconfig /renew on the client. |
| Warning: default gateway not in the same subnet | Gateway entered on the isolated lab adapter | Cleared the gateway; no router exists on LabNet |
| DNS delegation warning during DC promotion | No parent zone exists for lab.local | Expected for a new forest; ignored |
| Deleting a computer account in dsa.msc did not unjoin the client PC | Removing the computer object on DC01 only deletes the AD directory record; it does not change the client OS's local domain membership state.| on DC01 only deletes the AD directory record; it does not change the client OS's local domain membership state.	Unjoin directly on the client VM via sysdm.cpl (Change... > Workgroup > WORKGROUP) and restart the client. |
| Could not paste into VM | Shared clipboard / Guest Additions not enabled | Enabled Devices, Shared Clipboard, Bidirectional and installed Guest Additions |
| Domain account not found / incorrect username or password on client | Client not yet joined, wrong sign-in location, uncertain password | Verified join, signed in at Other user with LAB\vj-admin, reset the password in AD |
| Drive maps and restrictions applied domain-wide | Settings placed in the Default Domain Policy | Removed them and created separate GPOs linked to specific OUs |
| Second VM lagging | Not enough RAM | Reduced each VM to 2 GB and kept sessions short |

## What I learned

- Why DNS is the foundation of Active Directory, and why the client must point at the domain controller
- Least privilege: giving helpdesk only the permissions it needs
- Why account policies belong in the Default Domain Policy and everything else belongs in separate, well-named GPOs
- How share permissions and NTFS permissions combine
- A methodical way to troubleshoot: read the exact error, check DNS, check the domain join, then check the account

## Screenshots

### OU structure
![OU structure](01-ou-structure.png)

### Users and groups
![Users list](02-users-list.png)

### Group Policy result on the client
![gpresult](03-gpresult.png)
