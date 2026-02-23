I built a small virtual homelab using Kali Linux and an Ubuntu Server VM on an isolated 10.38.1.0/24 internal network. The goal was to practice host discovery, service enumeration, and Linux hardening. Kali acted as the attacker box, and Ubuntu was the target host to be scanned and secured.


1. Host discovery
	* sudo nmap -sn 10.38.1.0/24 - find live hosts on the subnet.
2. Baseline enumeration
	* sudo nmap -sV -O 10.38.1.112 -oN before_hardening.txt - list open ports, services, versions, and OS for the Ubuntu target.
3. Hardening steps on Ubuntu
	* sudo apt update && sudo apt upgrade -y -patching.
	* sudo nano /etc/ssh/sshd_config - SSH policy changes.
	* sudo ufw default deny incoming, sudo ufw allow 22/tcp, sudo ufw allow 80/tcp, sudo ufw enable -firewall.
	* chmod / chown on a "sensitive" file -permissions.

## Findings (before hardening)

**target host:** 10.38.1.112 (Ubuntu Server VM)

Based on the baseline Nmap scan, the following services were exposed:

- **22/tcp - SSH**
	Remote administration service allowing shell access to the server.

- **80/tcp - HTTP**
	Web server listening for unencrypted HTTP traffic.

**Risk summary (before):**

- The SSH service, if configured with password authentication and permissive policies, is susceptible to brute-force attacks and unauthorized remote access if exposed beyond the lab network. [web:21]
- The HTTP service over plain HTTP does not provide encryption, so credentials and data would travel in cleartext on an untrusted network, and any vulnerable web application running on this port could be exploited. [web:13]
- With default firewall settings, any additional services started on the host would likely be reachable by default, increasing the attack surface. [web:13]


## Remediation / Hardening

After reviewing the baseline scan results, I applied a series of hardening steps on the Ubuntu target to reduce its attack surface and strengthen remote access controls.

**Patching and updates**

- Ran 'sudo apt update && sudo apt upgrade -y' to bring the operating system and installed packages up to date, reducing exposure to known vulnerablities in the SSH server, web server, and underlying libraries. [web:13]

**SSH hardening**

- Edited '/etc/ssh/sshd_config' to disable direct root login ('PermitRootLogin no'), disable password-based authentication ('PasswordAuthentication no'), prevent empty passwords, and restrict SSH access to a specific user account via 'AllowUsers'. [web:21]
- Restarted the SSH service with 'sudo systemctl restart ssh' to apply the new policies. [web:21]
- These changes enforce key-based authentication and least privilege for remote administrative access.

**Firewall configuration**

- Enabled the uncomplicated firewall (ufw) and set a default-deny inbound policy with 'sudo ufw default deny incoming' and 'sudo ufw default allow outgoing'. [web:13]
- Explicitly allowed only required services using 'sudo ufw allow 22/tcp' (SSH) and 'sudo ufw allow 80/tcp' (HTTP), then activated the firewall with 'sudo ufw enable'. [web:13]
- This ensures that only intended management and web ports are reachable, blocking any other unsolicited inbound connections by default.

**File permission tightening**

- Created a sample log file in '/var/log' and inititally set overly permissive permissions to simulate a misconfiguration, then corrected ownership with 'chown' and restricted access using 'chmod 640' so only root and the appropriate group can read it. [web:13]
- This demonstrates proper handling of potentially sensitive files and reduces the risk of information disclosure through world-readable logs. 

## Results (after hardening)

After applying the hardening changes, I re-scanned the Ubuntu target from Kali using:

sudo nmap -sV -O 10.38.1.112 -oN after_hardening.txt
