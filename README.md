# Active Directory Deployment on VMware

## Overview

A small-company Active Directory environment built from scratch on a VMware virtualized infrastructure. The project covers domain controller deployment, DNS configuration, organizational unit design, user account creation, and joining a client workstation to the domain.

## Infrastructure

| Machine | OS | IP Address | Role |
|---|---|---|---|
| Domain Controller | Windows Server 2022 (Evaluation) | 192.168.221.10 | AD DS + DNS |
| Client Workstation | Windows 11 Enterprise (Evaluation) | DHCP (VMnet8) | Domain-joined client |

All machines are connected on a VMware NAT network (VMnet8), subnet `192.168.221.0/24`.

Domain name: **venomans.local**

## Features

- Active Directory Domain Services deployed on a fresh forest/domain
- DNS configured and integrated with AD (`venomans.local`, `_msdcs.venomans.local`)
- Organizational Unit structure mirroring a real company's departments
- Domain user accounts created and tested against a live client login
- Client workstation joined to the domain over an isolated NAT network
- Full troubleshooting log of real issues hit and resolved during setup

## Tools Used

- VMware Workstation
- Windows Server 2022 (Evaluation)
- Windows 11 Enterprise (Evaluation)
- Active Directory Domain Services (AD DS)
- DNS Server role
- Active Directory Users and Computers (ADUC)

## Domain Structure

```
venomans.local
├── IT
├── HR
├── Sales
├── Servers
└── Workstations
```

## Setup Guide

### Prerequisites

- VMware Workstation installed
- Windows Server 2022 Evaluation ISO
- Windows 11 Enterprise Evaluation ISO
- Both VMs connected to VMnet8 (NAT)

### 1. Network Configuration

Set a static IP on the Domain Controller so DNS and AD have a stable address to run on:

```
IP address: 192.168.221.10
Subnet mask: 255.255.255.0
Default gateway: 192.168.221.2
Preferred DNS: 127.0.0.1
```

### 2. Install Active Directory Domain Services

```
Server Manager → Manage → Add Roles and Features
→ Role-based or feature-based installation
→ Select: Active Directory Domain Services
→ Add Features → Install
```

### 3. Promote the Server to a Domain Controller

```
Add a new forest
Root domain name: venomans.local
DNS server: enabled
Set DSRM password
```

The server automatically installs DNS and reboots into the new domain.

### 4. Create Organizational Units

```
Active Directory Users and Computers → right-click venomans.local
→ New → Organizational Unit
→ Create: IT, HR, Sales, Servers, Workstations
```

### 5. Create Domain Users

```
Right-click target OU → New → User
→ Set logon name, password (complexity enforced)
→ Repeat for each account
```

### 6. Configure the Client's DNS

Point the Windows 11 client at the Domain Controller for name resolution:

```
Preferred DNS server: 192.168.221.10
```

### 7. Join the Client to the Domain

```
sysdm.cpl → Computer Name → Change
→ Domain: venomans.local
→ Credentials: venomans\Administrator
```

Restart, then log in as a domain user (e.g. `venomans\jsmith`) to confirm the domain join is fully functional.

## Troubleshooting Log

| Issue | Cause | Fix |
|---|---|---|
| VMware Easy Install asked for a product key | Evaluation ISO doesn't need one | Proceeded without a key, installed unactivated |
| "Windows cannot find the Microsoft Software License Terms" | Corrupted/incomplete ISO download | Re-downloaded the ISO directly from Microsoft's Evaluation Center |
| Password rejected during setup | Didn't meet complexity requirements | Used a password with upper/lower/number/symbol |
| "You cannot join a computer running this edition to a domain" | Client was Windows 10/11 Home | Rebuilt client on Windows 11 Enterprise Evaluation |
| "This PC doesn't meet Windows 11 requirements — TPM 2.0" | No virtual TPM configured | Added a vTPM in the VM's hardware settings |
| "An Active Directory Domain Controller could not be contacted" | Client DNS wasn't pointed at the DC, or DC was powered off | Set static DNS to `192.168.221.10`; always boot the DC before the client |
| "Username or password is incorrect" during domain join | Bare username was interpreted as a local account | Used the fully qualified `venomans\Administrator` format |

## Screenshots

### VM & Network Setup

![VM Setup](screenshots/01-vm-setup-1.png)
![VM Setup](screenshots/01-vm-setup-2.png)
![VM Setup](screenshots/01-vm-setup-3.png)
![VM Setup](screenshots/01-vm-setup-4.png)
![VM Setup](screenshots/01-vm-setup-5.png)

### AD DS Installation & Promotion

![AD DS Installation](screenshots/02-ad-ds-installation-1.png)
![AD DS Installation](screenshots/02-ad-ds-installation-2.png)
![AD DS Installation](screenshots/02-ad-ds-installation-3.png)
![AD DS Installation](screenshots/02-ad-ds-installation-4.png)
![AD DS Installation](screenshots/02-ad-ds-installation-5.png)

### AD & DNS Verification

![AD Verification](screenshots/03-ad-verification-1.png)
![AD Verification](screenshots/03-ad-verification-2.png)

### Organizational Unit Creation

![OU Creation](screenshots/04-ou-creation.png)

### Final OU Structure

![OU Structure](screenshots/05-ou-structure.png)

### User Creation

![User Creation](screenshots/06-user-creation-1.png)
![User Creation](screenshots/06-user-creation-2.png)

### Client DNS Configuration

![DNS Config](screenshots/07-windows11-dns-config-1.png)
![DNS Config](screenshots/07-windows11-dns-config-2.png)

### Domain Join

![Domain Join](screenshots/08-domain-join.png)

### Successful Domain Connection

![Domain Join Success](screenshots/09-domain-join-success.png)

## Author

Mohamed abdelli
