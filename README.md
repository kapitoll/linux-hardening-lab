# Linux Hardening & Mini-Pentest Lab

This project is a small virtual homelab built to practice host discovery, service enumeration, and Linux hardening using Kali Linux and an Ubuntu Server VM on an isolated internal network.

## Environment

- Attacker: Kali Linux VM (10.38.1.110)
- Target: Ubuntu Server VM (10.38.1.112)
- Network: VirtualBox internal network (10.38.1.0/24), no internet access during scanning/hardening

## What this lab covers

- Discovering hosts on a subnet with Nmap host discovery
- Enumerating open ports, services, and OS information
- Hardening an Ubuntu server (patching, SSH configuration, ufw firewall, file permissions)
- Verifying changes with before/after Nmap scans and documenting results

## How to recreate

1. Create a VirtualBox internal network and attach both Kali and Ubuntu VMs to it.
2. On Kali, find the subnet and hosts:
	ip a
	sudo nmap -sn 10.38.1.0/24
