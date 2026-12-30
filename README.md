# Windows Network Security Assessment

<p align="center">
  <strong>Windows Security | SMB Assessment | Network Analysis | Security Hardening</strong>
</p>

<p align="center">
  A Practical Defensive Security Assessment in an Isolated Virtual Lab
</p>

---

## Project Overview

This project presents a practical security assessment of a Windows system within a controlled virtual lab environment using Kali Linux, Nmap, and Windows PowerShell.

The assessment focuses on network exposure, SMB configuration, Windows Firewall rules, shared resources, access permissions, service analysis, and security hardening.

## Objectives

- Identify active network services and exposed ports.
- Analyze SMB protocol versions and security settings.
- Review shared folders and access permissions.
- Examine Windows Firewall rules and network profiles.
- Identify listening ports and their associated processes.
- Apply SMB security hardening measures.
- Verify security configurations through independent testing.

## Lab Environment

| Component | Description |
|---|---|
| Target System | Windows |
| Assessment Machine | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Network | Private Virtual Lab |
| Scanning Tool | Nmap |
| Administration | Windows PowerShell |

---

## Methodology and Practical Implementation

### 01. Windows Network Configuration

The Windows network configuration was examined using `ipconfig` to identify the system's IPv4 address, subnet mask, and default gateway.

![Windows Network Configuration](images/1Windows%20Network%20Configuration.jpg)

### 02. Kali Linux Network Configuration

The Kali Linux network interface was inspected using `ip a` to verify network connectivity and identify its assigned IP address.

![Kali Linux Network Configuration](images/2Kali%20Linux%20Network%20Configuration.jpg)

### 03. Initial Nmap Scan

An initial Nmap scan was performed against the Windows host to identify accessible ports, filtered ports, and running services.

![Initial Nmap Scan](images/3Initial%20Nmap%20Scan.png)

### 04. SMB Protocol Configuration

The Windows SMB server configuration was examined using PowerShell to identify enabled SMB versions and review the initial message-signing requirements.

![SMB Protocol Configuration](images/4SMB%20Protocol%20Configuration.png)

### 05. Shared Folders Enumeration

The available SMB shared resources were enumerated using `Get-SmbShare` to identify administrative and default shares.

![Shared Folders Enumeration](images/5Shared%20Folders%20Enumeration.png)

### 06. SMB Share Access Permissions

The access permissions associated with the C$ administrative share were examined to identify authorized accounts and their access rights.

![SMB Share Access Permissions](images/6SMB%20Share%20Access%20Permissions.png)

### 07. NTFS File System Permissions

The NTFS access control permissions were inspected using `icacls` to review security permissions assigned to directories and user groups.

![NTFS File System Permissions](images/7NTFS%20File%20System%20Permissions.png)

### 08. Network Service Scanning

Network services and port states were examined using Nmap to identify exposed, filtered, and accessible services on the Windows host.

![Network Service Scanning](images/8Network%20Service%20Scanning.png)

### 09. HTTP Service Investigation

The Windows HTTP service state was examined using `netsh http show servicestate` to identify registered HTTP URL groups and associated processes.

![HTTP Service Investigation](images/9HTTP%20Service%20Investigation.png)

### 10. Detailed SMB Share Permissions

Additional SMB share permissions were inspected for administrative shares to review authorized accounts and their assigned access rights.

![Detailed SMB Share Permissions](images/10Detailed%20SMB%20Share%20Permissions.png)

### 11. Listening Port and Process Identification

Listening TCP connections were examined using PowerShell. Associated process IDs and process names were identified to understand which processes were using specific ports.

![Listening Port Process Identification](images/11Listening%20Port%20Process%20Identification.png)

### 12. SMB Security Configuration Verification

The SMB server configuration was checked again after applying the security hardening settings.

The results confirmed that SMB1 remained disabled, SMB2 remained enabled, and SMB message signing was required.

![SMB Security Configuration Verification](images/12SMB%20Security%20Configuration%20Verification.png)

### 13. Temporary Firewall Rule Creation

A temporary inbound firewall rule was created for controlled SMB connectivity testing within the private lab environment.

![Temporary Firewall Rule Creation](images/13Temporary%20Firewall%20Rule%20Creation.png)

### 14. Kali Linux SMB Security Verification

A follow-up Nmap scan was performed from Kali Linux to verify SMB availability and inspect the SMB2 security mode.

The scan confirmed that SMB message signing was enabled and required.

![Kali Linux SMB Security Verification](images/14Kali%20Linux%20SMB%20Security%20Verification.png)

### 15. Firewall Rule Removal and Cleanup

The temporary firewall rule was removed after testing to avoid leaving an unnecessary inbound firewall exception.

![Firewall Rule Removal and Cleanup](images/15Firewall%20Rule%20Removal%20and%20Cleanup.png)

---

## Key Findings

- SMB1 was disabled.
- SMB2 was enabled.
- SMB message signing was initially not required.
- SMB message signing was subsequently configured as required.
- Administrative and system-related shares were identified.
- Share-level and NTFS permissions were examined.
- Windows Firewall rules and listening services were analyzed.
- Follow-up Nmap testing confirmed that SMB message signing was enabled and required.

## Security Risk Analysis

### 1. SMB Message Signing Not Required

Initially, SMB message signing was not required.

**Security Risk:** This configuration could increase exposure to man-in-the-middle attacks and certain SMB relay scenarios under susceptible network conditions.

**Mitigation:** Enforced SMB message signing to help protect message integrity and reduce the risk of unauthorized message modification.

### 2. Legacy SMB Protocol

SMB1 was already disabled during the initial assessment.

**Security Risk:** Legacy SMB1 uses outdated security mechanisms and may expose systems to known vulnerabilities.

**Mitigation:** Maintained SMB1 disabled throughout the assessment.

### 3. Shared Resource Access

Administrative shares such as C$, ADMIN$, and IPC$ were identified.

**Security Risk:** Inappropriate permissions or compromised administrative credentials could expose sensitive resources.

**Mitigation:** Reviewed share-level and NTFS permissions to assess access control configuration.

### 4. Network Exposure

Network services, listening ports, and Windows Firewall rules were examined.

**Security Risk:** Unnecessary exposed services and overly permissive firewall rules may increase the system's attack surface.

**Mitigation:** Reviewed network exposure and removed the temporary firewall exception after testing.

## Before vs After Security Assessment

| Security Configuration | Before | After |
|---|---|---|
| SMB1 Protocol | Disabled | Disabled |
| SMB2 Protocol | Enabled | Enabled |
| SMB Message Signing Required | False | True |
| SMB Security Hardening | Not Applied | Applied |
| Temporary Firewall Rule | Not Created | Created for testing, then removed |
| SMB Share Permissions | Not Reviewed | Reviewed |
| NTFS Permissions | Not Reviewed | Reviewed |

### Assessment Outcome

The assessment successfully improved the SMB security configuration by enforcing message signing while maintaining SMB1 disabled.

Independent verification using Nmap confirmed that SMB message signing was enabled and required.

## Security Improvements

- Enforced SMB message-signing requirements.
- Maintained SMB1 disabled.
- Reviewed network exposure and firewall configurations.
- Evaluated access permissions on shared resources.
- Removed the temporary firewall rule after testing.

## Scope and Disclaimer

This project was conducted in an authorized, isolated virtual lab environment for educational and defensive security assessment purposes.

No unauthorized systems were targeted.

## Tools and Technologies

- Kali Linux
- Nmap
- Windows PowerShell
- SMB Protocol
- Windows Firewall
- Oracle VirtualBox

---

<p align="center">
  <strong>Project Category:</strong> Network Security / Windows Security Assessment
  <br>
  <strong>Technical Focus:</strong> SMB Security, Network Analysis, Firewall Assessment, Access Control, and Security Hardening
</p>
