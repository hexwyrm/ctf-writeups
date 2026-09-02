# Notes 2 – Starting the Project (Nmap Scan)

The first step in this project was running an Nmap scan against my home server "MORDOR." Using the command:


I learned several important things:
- The server is running Windows Server with Active Directory roles.
- IIS 10.0 is exposed on port 80, with the TRACE method enabled.
- SMB, LDAP, Kerberos, and WinRM services are open, confirming the system functions as a domain controller.
- NFS services were unexpectedly present, suggesting either a mixed environment or misconfiguration.

This exercise reinforced the importance of scanning and documenting even homelab systems. It highlighted how many services are exposed by default and how critical it is to harden configurations, even in non-production environments.
