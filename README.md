ARM64_SEC_LAB🛡️

LAB ENVIRONMENT: Isolated Subnet (192.168.128.0/24)
HARDWARE: Apple Silicon (Mac)
TOOLS: UTM / Kali Linux / Metasploitable 2


01. NETWORK SETUP
I configured a Host-Only network in UTM to prevent any traffic from leaving the VM or touching the internet. This creates a safe sandbox for testing vulnerabilities without risking the host machine.



02. INFRASTRUCTURE
The target machine (Metasploitable) is running x86_64 architecture emulated on ARM. The attacker machine (Kali) is running natively.


03. TARGET ENUMERATION
Confirmed connection between machines and ran a version scan to find open ports on the target.

TARGET IP: 192.168.128.3
COMMAND: nmap -sV 192.168.128.3

SCAN RESULTS:
<img width="562" height="565" alt="Screenshot 2026-04-08 at 16 32 08" src="https://github.com/user-attachments/assets/c0345bfd-0961-4b17-8295-f4d71b06aaee" />



04. VULNERABILITY ASSESSMENT
Found three high-risk entries that allow for immediate system takeover:
- Port 21: vsftpd 2.3.4 (Backdoored version)
- Port 1524: Bindshell (Direct root access)
- Port 6667: UnrealIRCd (Remote Code Execution)


Clive Moledi // April 2026
