# Purple team lab 🛡️

# Skills

* Isolated host-only lab setup in UTM
* Virtualization with Kali Linux and Metasploitable 2
* Inter-VM network connectivity testing
* Port scanning & service enumeration with **Nmap** (`nmap -sV`)
* Identifying critical vulnerabilities (`vsftpd`, `Bindshell`, `UnrealIRCd`)
* GitHub documentation & reporting


**LAB ENVIRONMENT:** Isolated Subnet `192.168.128.0/24`  
**HARDWARE:** Apple Silicon (Mac)  
**TOOLS:** UTM / Kali Linux / Metasploitable 2

-----

### 01\. NETWORK SETUP

I configured a **Host-Only** network in UTM to prevent any traffic from leaving the VM or touching the internet. This creates a safe sandbox for testing vulnerabilities without risking the host machine.

  <img src="https://github.com/user-attachments/assets/1817af38-cf34-48e7-9511-300bee1753a4" alt="Network Isolation Setting" width="50%" />


### 02\. INFRASTRUCTURE

  * **Target:** Metasploitable (x86\_64 emulated on ARM)
    <img width="832" height="552" alt="Screenshot 2026-04-08 at 16 56 45" src="https://github.com/user-attachments/assets/16ef56ca-c5b1-45bb-86af-6097f3d8a9cd" />

  * **Attacker:** Kali Linux (Native ARM64)
    <img width="1350" height="926" alt="Screenshot 2026-04-08 at 16 59 43" src="https://github.com/user-attachments/assets/43067797-10fc-4705-b834-8c699ac0722a" />

    

### 03\. TARGET ENUMERATION

Confirmed connection between machines and ran a version scan to find open ports on the target.

> **TARGET IP:** `192.168.128.3`  
> **COMMAND:** `nmap -sV 192.168.128.3`

**SCAN RESULTS:**

<img width="565" height="567" alt="Screenshot 2026-04-08 at 16 35 31" src="https://github.com/user-attachments/assets/69c9caab-cf00-4e7e-9d68-a50baf9cec8d" />


### 04\. VULNERABILITY ASSESSMENT

Found three high-risk entries that allow for immediate system takeover:

  * **Port 21:** `vsftpd 2.3.4` (Backdoored version)
  * **Port 1524:** `Bindshell` (Direct root access)
  * **Port 6667:** `UnrealIRCd` (Remote Code Execution)

-----

Overall, this lab gave me hands-on experience setting up an isolated, host-only virtual network in UTM and running Kali Linux alongside Metasploitable 2.

I used Nmap (`nmap -sV`) to scan for open ports and identify running services. This helped me discover vulnerable services, including vsftpd 2.3.4, Bindshell, and UnrealIRCd, in a safe and controlled environment.

Documenting the process on GitHub helped me organise the steps into a clear walkthrough. This project provides a foundation for future improvements, including log monitoring and defensive detection rules.

-----
**Clive Moledi** // April 2026

