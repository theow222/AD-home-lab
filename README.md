# Active Directory Home Lab

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-COMPLETE-238636?style=flat-square" />
  <img src="https://img.shields.io/badge/WINDOWS_SERVER-2025-0078D4?style=flat-square&logo=windows" />
  <img src="https://img.shields.io/badge/VIRTUALBOX-7.2-183A61?style=flat-square" />
</p>

<p align="center">
  <i>Building and managing a virtualized Windows domain environment.</i>
</p>

---

## 📌 Project Overview

I built this Active Directory home lab as a way to continue building my experience with Windows Server administration and the kind of IT infrastructure used in a business environment.

Using Oracle VirtualBox, I set up an internal network with a Windows Server 2025 domain controller and a Windows 11 Pro client. I wanted to configure the domain, create users and security groups for each department, set up DNS and DHCP, implement Group Policy, and configure access permissions.

My goal was to go beyond just learning what these services do and actually build, configure, troubleshoot, and test an environment of my own. 

## 🖥️ Lab Environment

| Component | Configuration |
|:--|:--|
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 Pro |
| Virtualization | Oracle VirtualBox |
| Domain Controller | `AD-DC01` |
| Client Machine | `CLIENT-01` |
| Domain | `corp.local` |
| Server IP | `192.168.10.10` |
| Virtual Network | `AD-Lab` (Internal Network) |

### Network Architecture

The lab consists of two virtual machines connected through an isolated VirtualBox Internal Network.

```mermaid
flowchart TB
    NET["AD-Lab<br/>Internal Network"]
    SERVER["AD-DC01<br/>Windows Server 2025<br/>192.168.10.10"]
    CLIENT["CLIENT-01<br/>Windows 11 Pro"]

    NET --- SERVER
    NET --- CLIENT

    SERVER --> AD["Active Directory"]
    SERVER --> DNS["DNS"]
    SERVER --> DHCP["DHCP"]

    AD --> USERS["Users & Security Groups"]
    AD --> GPO["Group Policy"]
    AD --> PERM["Department Permissions"]

    style NET fill:#242424,stroke:#777,color:#fff
    style SERVER fill:#173B62,stroke:#4A90D9,color:#fff
    style CLIENT fill:#252525,stroke:#777,color:#fff
    style AD fill:#263B30,stroke:#4A9565,color:#fff
    style DNS fill:#263B30,stroke:#4A9565,color:#fff
    style DHCP fill:#263B30,stroke:#4A9565,color:#fff
```

**AD-DC01** acts as the domain controller, providing centralized directory services, authentication, DNS, and DHCP. 
**CLIENT-01** is joined to the domain and used to test authentication, automatic IP assignment, and access to network resources.

### Network Configuration

| Device / Service | Configuration |
|:--|:--|
| AD-DC01 | `192.168.10.10` (Static) |
| CLIENT-01 | DHCP assigned |
| DNS Server | `192.168.10.10` |
| DNS Domain | `corp.local` |
| DHCP | Configured scope and address pool |

## 🏢 Active Directory Structure

I created an organizational structure for a fictional company called **Woodley Tech**, separating users and resources into departments.

| Department | Security Group | Purpose |
|:--|:--|:--|
| IT | IT Staff | IT department access |
| HR | HR Staff | Human Resources access |
| Sales | Sales Staff | Sales department access |

I also created individual domain user accounts, Alex Morgan and Sarah Chen, then I organized their permissions using the security groups. I added Alex to IT Staff and Sarah to HR Staff.

This allowed me to manage permissions through group membership rather than assigning access individually to every user.

### Department Organization

```text
Woodley Tech
│
├── IT
│   └── IT Staff
│
├── HR
│   └── HR Staff
│
├── Sales
│   └── Sales Staff
│
├── Workstations
│
└── Security Groups
```

## ⚙️ Configuration & Administration

Throughout the project, I worked with several core Windows Server services and administrative tools.

<details>
<summary><strong>Active Directory & User Management</strong></summary>

- Installed Active Directory Domain Services (AD DS).
- Promoted AD-DC01 to a domain controller.
- Created and configured the `corp.local` domain.
- Built the Woodley Tech organizational structure.
- Created and managed individual domain user accounts.
- Created departmental security groups and assigned users to the appropriate groups.
- Joined CLIENT-01 to the domain.
- Tested domain authentication using individual user accounts.

</details>

<details>
<summary><strong>Group Policy & Security</strong></summary>

- Created and configured Group Policy settings.
- Worked with password complexity requirements.
- Configured password history and password age settings.
- Reviewed password expiration settings.
- Applied and reviewed domain policy links.
- Tested policy behaviour through domain user logins.

</details>

<details>
<summary><strong>File Sharing & Access Control</strong></summary>

- Created separate IT, HR, and Sales department folders.
- Configured NTFS permissions for each department.
- Worked with security group-based access control.
- Configured folder permissions for the appropriate department and system administrator.
- Worked with permission inheritance.
- Tested departmental access using different domain user accounts.

</details>

<details>
<summary><strong>DNS & DHCP</strong></summary>

- Configured DNS for domain name resolution.
- Installed and configured the DHCP Server role.
- Created and configured a DHCP scope.
- Configured DHCP address pools and scope options.
- Set the domain controller as the DNS server distributed to clients.
- Configured the domain name through DHCP scope options.
- Verified DHCP address leases and client configuration.

</details>

## 🔍 Testing & Verification

After configuring the environment, I tested the different services to make sure everything was working together correctly.

| Test | Verification |
|:--|:--|
| Domain Joining | Confirmed CLIENT-01 successfully joined `corp.local` |
| User Authentication | Tested domain logins using individual accounts |
| Active Directory | Verified users, organizational units, and groups |
| Group Policy | Reviewed configured domain policy settings |
| Folder Permissions | Tested departmental access restrictions |
| DHCP | Verified automatic IP address assignment |
| DHCP Configuration | Inspected leases, address pools, and scope options |
| Connectivity | Tested client network connectivity and DNS configuration |

## 🛠️ Skills & Tools

**Windows Administration**

- Windows Server 2025
- Active Directory Domain Services
- Active Directory Users and Computers
- Organizational Units and user management
- Group Policy Management
- Domain authentication

**Networking & Infrastructure**

- DNS configuration and name resolution
- DHCP server administration
- IP addressing and address allocation
- DHCP scopes and scope options
- Virtual networking
- Client-server connectivity

**Security & Access Management**

- Security groups and group membership
- NTFS permissions
- Department-based access control
- Permission inheritance
- Password and account policies
- Centralized user administration

**Tools Used**

<p>
  <img src="https://img.shields.io/badge/Windows_Server-0078D4?style=flat-square&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Windows_11-0078D4?style=flat-square&logo=windows11&logoColor=white" />
  <img src="https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white" />
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square" />
  <img src="https://img.shields.io/badge/DNS_%2F_DHCP-367588?style=flat-square" />
</p>

Additional tools included Server Manager, Group Policy Management Console, DNS Manager, DHCP Manager, and Active Directory Users and Computers.

## 📁 Project Documentation

I documented the installation process, technical configuration, and what I learned throughout the project.

| Document | Description |
|:--|:--|
| [Setup Guide](documentation/setup-guide.md) | Installation and initial lab configuration |
| [Technical Configuration](documentation/technical-configuration.md) | Active Directory, networking, security, and service configurations |
| [Project Reflection](documentation/project-reflection.md) | Challenges, troubleshooting, and lessons learned |

## 📸 Project Screenshots

Below are screenshots showing the actual configuration and testing.

<details>
<summary><strong>01 · Active Directory & User Management</strong></summary>

**Active Directory Structure**

<p align="center">
  <img src="./screenshots/01-active-directory-structure.png" width="850" alt="Active Directory Structure" />
</p>

**Domain Users & Security Groups**

<p align="center">
  <img src="./screenshots/HR-User.png" width="850" alt="HR Domain User" />
</p>

<p align="center">
  <img src="./screenshots/IT-User.png" width="850" alt="IT Domain User" />
</p>

<p align="center">
  <img src="./screenshots/Security-Groups.png" width="850" alt="Active Directory Security Groups" />
</p>

</details>

<details>
<summary><strong>02 · File Permissions & Access Control</strong></summary>

**IT Department**

<p align="center">
  <img src="./screenshots/04-it-folder-permissions.png" width="850" alt="IT Folder Permissions" />
</p>

**HR Department**

<p align="center">
  <img src="./screenshots/05-hr-folder-permissions.png" width="850" alt="HR Folder Permissions" />
</p>

**Sales Department**

<p align="center">
  <img src="./screenshots/06-sales-folder-permissions.png" width="850" alt="Sales Folder Permissions" />
</p>

</details>

<details>
<summary><strong>03 · DHCP & Network Verification</strong></summary>

**DHCP Configuration**

<p align="center">
  <img src="./screenshots/08-dhcp-configuration.png" width="850" alt="DHCP Configuration" />
</p>

**DHCP Address Lease**

<p align="center">
  <img src="./screenshots/07-dhcp-address-lease.png" width="850" alt="DHCP Address Lease" />
</p>

**DHCP Address Pool**

<p align="center">
  <img src="./screenshots/10-dhcp-address-pool.png" width="850" alt="DHCP Address Pool" />
</p>

**DHCP Scope Options**

<p align="center">
  <img src="./screenshots/11-dhcp-scope-options.png" width="850" alt="DHCP Scope Options" />
</p>

**Client Connectivity Tests**

<p align="center">
  <img src="./screenshots/09-client-connectivity-tests.png" width="850" alt="Client Connectivity Tests" />
</p>

</details>

---

## Final Thoughts

This project gave me the opportunity to build something that really works and get a much better understanding of how Windows environments are managed on the backend

There were a lot of trial and error along the way, but working through the issues was probably one of the most valuable and rewarding parts of the project.

I'm happy with how the lab turned out, and it's given me a solid foundation to keep building on as I develop my skills in networking and systems administration.