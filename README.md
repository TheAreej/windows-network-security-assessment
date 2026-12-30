# Windows Network Security Assessment

## Project Overview
This project presents a practical security assessment of a Windows system within a controlled virtual lab environment using Kali Linux.

The assessment focuses on network exposure, SMB configuration, Windows Firewall rules, shared resources, access permissions, and security hardening.

## Objectives
- Identify active network services and exposed ports.
- Analyze SMB protocol configuration and security settings.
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

## Methodology

### 1. Network Configuration
Identified the network configuration and IP addresses of both lab machines.

### 2. Network Discovery and Port Scanning
Performed network scanning to identify accessible services and examine port states.

### 3. SMB Security Assessment
Reviewed SMB protocol versions, security settings, and message signing configuration.

### 4. Shared Resources and Permissions
Examined SMB shares, share permissions, and NTFS access control permissions.

### 5. Windows Firewall Analysis
Reviewed inbound firewall rules and network profiles.

### 6. Service and Process Analysis
Inspected running Windows services, listening TCP ports, and associated processes.

### 7. Security Hardening
Applied SMB message-signing requirements as a security hardening measure.

### 8. Verification
Performed follow-up checks to verify the updated SMB security configuration.

## Key Findings
- SMB1 was disabled.
- SMB2 was enabled.
- SMB message signing was initially not required.
- SMB message signing was subsequently configured as required.
- Administrative and system-related shares were identified.
- Windows Firewall rules and listening services were examined.
- Final Nmap verification confirmed that SMB message signing was enabled and required.

## Security Improvements
- Enforced SMB message signing.
- Maintained SMB1 disabled.
- Reviewed network exposure and firewall configurations.
- Evaluated access permissions on shared resources.

## Evidence
Screenshots documenting each assessment stage are available in the `evidence/` directory.

## Project Report
The complete technical report is available in the `report/` directory.

## Scope and Disclaimer
This project was conducted in an authorized, isolated virtual lab environment for educational and defensive security assessment purposes.

No unauthorized systems were targeted.

## Tools
- Kali Linux
- Nmap
- Windows PowerShell
- Oracle VirtualBox

---

**Project Category:** Network Security / Windows Security Assessment  
**Focus:** SMB Security, Network Analysis, Firewall Assessment, Security Hardening
