# Home Lab Simulation Write-up 1 - Basic Recon

**Objective:** Scan the server and try to determine the OS type and any additional data that can be gathered.

**Method:**
The following Nmap command was executed to perform a comprehensive scan across all TCP ports, detect service versions, and attempt OS fingerprinting:

```bash
sudo nmap -A -sV -T4 -p- 192.168.40.249 -oN ~/Desktop/server_scan.txt
```

**Findings:**
From the data gathered in the scan of the IP address for the server, it is apparent that it is a Windows‑based system and most likely a Windows Server OS that is 2012 or newer.

Several services were easily discovered:
- Web Services: IIS 10.0 running on port 80, with the TRACE method enabled.
- Authentication Services: Kerberos (port 88) and LDAP/LDAPS (ports 389, 636, 3268, 3269), indicating Active Directory roles.
- File Sharing: SMB services (ports 139/445) and NFS/mountd (port 2049), suggesting both Windows and Unix‑style file sharing are present.
- Remote Management: WinRM (port 5985) available for PowerShell remoting.
- RPC Services: Multiple dynamic RPC ports open, consistent with Windows domain controller functionality.

These findings confirm that the target host is functioning as a domain controller with additional roles such as web hosting and file sharing. The presence of both SMB and NFS services is unusual in a Windows environment and may indicate misconfiguration or intentional cross‑platform support. Overall, the scan highlights a system with multiple exposed services that would be high‑value targets in a penetration test scenario.

**Interpretation:**
The reconnaissance phase successfully identified the target as a Windows Server domain controller with multiple roles enabled. The exposed services suggest that the system is configured for both enterprise authentication (Active Directory) and general file/web hosting. While this is common in production environments, the simultaneous exposure of SMB, NFS, IIS, and WinRM increases the attack surface significantly. In a real‑world engagement, these findings would guide the next steps: testing IIS for misconfigurations, probing SMB for known exploits, and reviewing LDAP for information disclosure. The unusual presence of NFS on a Windows host is particularly noteworthy, as it may represent a misconfiguration or experimental setup that could be leveraged by an attacker.

**Lessons Learned:**
Reconnaissance is vital: even a single Nmap scan can reveal extensive information about a target system.
- Service enumeration provides context: identifying IIS, Kerberos, and LDAP immediately points to an Active Directory environment.
- Misconfigurations matter: the presence of NFS on a Windows server highlights how small deviations can introduce unexpected risk.
- Documentation is key: recording findings in a structured format ensures clarity for later analysis and remediation.
- This exercise reinforced the importance of starting with broad scans, then narrowing focus to specific services for deeper testing.
