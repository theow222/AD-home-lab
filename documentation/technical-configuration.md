# Technical Configuration

**This document covers how I built and configured my Active Directory home lab, including the virtual machines, network services, domain structure, security settings, and testing.**

---

## 01 — Lab Overview

The environment was built using Oracle VirtualBox with two virtual machines connected through an isolated Internal Network called `AD-Lab`.

| Component | Configuration |
|:--|:--|
| Virtualization | Oracle VirtualBox 7.2.24 |
| Network | Internal Network — `AD-Lab` |
| Domain Controller | `AD-DC01` |
| Server OS | Windows Server 2025 |
| Client | `CLIENT-01` |
| Client OS | Windows 11 Pro |
| Domain | `corp.local` |

### Network Architecture

The diagram below shows how the two virtual machines are connected and which services run on the domain controller.

```mermaid
flowchart TB
    subgraph LAB["VIRTUALBOX · AD-Lab INTERNAL NETWORK"]
        direction TB

        subgraph SERVER["AD-DC01 · WINDOWS SERVER 2025"]
            direction TB
            AD["Active Directory<br/>Domain Services"]
            DNS["DNS Server"]
            DHCP["DHCP Server"]
            GPO["Group Policy"]
            FILES["Department Folder<br/>Permissions"]
        end

        CLIENT["CLIENT-01<br/>Windows 11 Pro"]
        
        AD --- DNS
        AD --- GPO
        AD --- FILES
        DHCP --- DNS
        SERVER <--> CLIENT
    end

    CLIENT -->|"Domain authentication<br/>and resource access"| AD

    style SERVER fill:#202a36,stroke:#6b91b5,color:#ffffff
    style CLIENT fill:#263b32,stroke:#76a88a,color:#ffffff
    style LAB fill:#171717,stroke:#777777,color:#ffffff
```

The server provides centralized directory services, name resolution, and automatic IP address assignment. The client connects to the domain and is used to test the configurations.

---

## 02 — Server & Network Configuration

### Domain Controller

The Windows Server 2025 virtual machine was configured with a static IPv4 address so that the client can always locate the domain controller and DNS server.

| Setting | Value |
|:--|:--|
| Hostname | `AD-DC01` |
| IPv4 Address | `192.168.10.10` |
| Address Assignment | Static |
| Preferred DNS | `192.168.10.10` |
| Domain | `corp.local` |

### Client Machine

The Windows 11 Pro virtual machine was configured to receive its network settings through DHCP.

| Setting | Value |
|:--|:--|
| Hostname | `CLIENT-01` |
| Operating System | Windows 11 Pro |
| Address Assignment | DHCP |
| DNS Server | `192.168.10.10` |
| Domain Membership | `corp.local` |

Both machines use the same VirtualBox Internal Network, allowing them to communicate within the isolated lab environment.

---

## 03 — Active Directory Domain Services

Active Directory Domain Services (AD DS) was installed on `AD-DC01`, which was then promoted to a domain controller.

I created the `corp.local` domain to provide centralized management of users, groups, and domain-connected computers.

### Organizational Structure

I used a fictional company called **Woodley Tech** to give the environment a realistic business structure.

The directory was organized around three main departments:

```mermaid
flowchart TD
    ROOT["corp.local"]
    IT["IT"]
    HR["HR"]
    SALES["Sales"]
    USERS["Domain Users"]
    GROUPS["Security Groups"]

    ROOT --> IT
    ROOT --> HR
    ROOT --> SALES
    ROOT --> USERS
    ROOT --> GROUPS

    IT --> ITG["IT Staff"]
    HR --> HRG["HR Staff"]
    SALES --> SG["Sales Staff"]

    style ROOT fill:#263b50,stroke:#78a9d1,color:#ffffff
    style IT fill:#263b50,stroke:#78a9d1,color:#ffffff
    style HR fill:#263b50,stroke:#78a9d1,color:#ffffff
    style SALES fill:#263b50,stroke:#78a9d1,color:#ffffff
    style GROUPS fill:#3c3325,stroke:#c7a66b,color:#ffffff
```

| Department | Security Group | Purpose |
|:--|:--|:--|
| IT | `IT Staff` | IT department access |
| HR | `HR Staff` | Human Resources access |
| Sales | `Sales Staff` | Sales department access |

Individual domain accounts were created and assigned to the appropriate groups.

Using security groups makes it easier to manage access without having to configure permissions separately for every individual account.

### Domain Client Integration

Once Active Directory was configured, `CLIENT-01` was joined to `corp.local`.

I then used domain accounts to test authentication from the Windows 11 client, confirming that it could communicate with the domain controller.

---

## 04 — DNS & DHCP

These two services were important for getting the client connected and working correctly within the domain.

### DNS Configuration

The DNS Server role was configured on `AD-DC01`.

DNS allows computers to resolve domain names and locate services within the Active Directory environment.

The server uses its own IP address, `192.168.10.10`, for DNS. The client was also configured to use the domain controller as its DNS server.

### DHCP Configuration

The DHCP Server role was installed on `AD-DC01` to provide automatic IP address assignment to devices on the lab network.

A DHCP scope was created with an address pool and the necessary scope options.

| DHCP Setting | Configuration |
|:--|:--|
| DHCP Server | `AD-DC01` |
| Network | `192.168.10.0` |
| Address Pool | Configured within the lab network |
| DNS Server Option | `192.168.10.10` |
| Domain Name Option | `corp.local` |

### How DNS & DHCP Work Together

The following diagram illustrates the basic process of a client receiving its network configuration and using DNS to locate domain resources.

```mermaid
sequenceDiagram
    participant C as CLIENT-01
    participant D as DHCP Server
    participant N as DNS Server
    participant A as AD-DC01

    C->>D: Request network configuration
    D-->>C: Assign IP and DNS settings
    C->>N: Resolve domain name
    N-->>C: Return DNS response
    C->>A: Contact domain services
    A-->>C: Provide domain authentication
```

After configuration, I checked DHCP leases, the address pool, scope options, and client connectivity to verify that the settings were being provided correctly.

---

## 05 — Group Policy & Security

Group Policy was used to configure domain-level password requirements and manage security settings.

A separate policy was created and linked alongside the Default Domain Policy.

The configuration included:

- Password complexity requirements.
- Password history settings.
- Minimum and maximum password age.
- Password expiration behaviour.
- Reviewing policy links and processing order.

Group Policy helped demonstrate how security settings can be managed centrally rather than configured individually on every computer.

---

## 06 — File Permissions & Access Control

Department folders were created for IT, HR, and Sales to demonstrate how access can be managed within a business environment.

I used NTFS permissions and departmental security groups to control access to each folder.

### Department Access Structure

| Folder | Intended Access |
|:--|:--|
| IT | IT Staff and System Administrator |
| HR | HR Staff and System Administrator |
| Sales | Sales Staff and System Administrator |

Permission inheritance was reviewed and adjusted where necessary to maintain the intended access structure.

I then used domain accounts, including Alex Morgan and Sarah Chen, to test access to the appropriate departmental folders.

---

## 07 — Testing & Verification

After configuring the environment, I tested the different services to make sure they were working as expected.

| Area | Verification |
|:--|:--|
| Active Directory | Reviewed domain users and security groups |
| Domain Membership | Confirmed `CLIENT-01` joined `corp.local` |
| Authentication | Tested domain user logins |
| DNS | Checked domain name resolution |
| DHCP | Reviewed address leases and client configuration |
| Group Policy | Reviewed configured policies and their application |
| Folder Permissions | Tested departmental access using domain accounts |
| Connectivity | Tested communication between the client and server |

### Useful Windows Commands

These are some of the commands I used to inspect and troubleshoot the environment.

| Command | Purpose |
|:--|:--|
| `ipconfig /all` | Displays IP, DNS, and DHCP configuration |
| `ipconfig /release` | Releases the current DHCP address |
| `ipconfig /renew` | Requests a new DHCP address |
| `nslookup corp.local` | Checks DNS name resolution |
| `ping 192.168.10.10` | Tests connectivity to the domain controller |
| `whoami` | Displays the currently logged-in account |

---

## 08 — Project Outcome

The completed work includes a basic Windows domain environment with centralized user management, domain authentication, DNS, DHCP, Group Policy, and department-based access control.

Building the environment gave me some valuable practical experience with Windows Server administration and helped me better understand how directory services, networking, and security work together.