# Network Services Lab

Practical writeups covering the configuration of essential network services on Linux.

## What This Covers

Step-by-step configuration and testing of the following services:

| Service | What I Did |
|---------|-----------|
| DNS (BIND9) | Zone configuration, forward/reverse lookups, delegation |
| SSH | Key-based auth, hardening, tunneling |
| HTTP/HTTPS | Apache setup, virtual hosts, TLS certificates |
| DHCP | Pool configuration, reservations, relay agents |
| FTP | vsftpd setup, user isolation, passive mode |
| NTP | Network Time Protocols |
| NFS | Network file sharing, exports, permissions |

## Lab Environment

- OS: Ubuntu Server / Centos 8
- Virtualization: Vmware ESXI  
- Network: Internal host-only + NAT for internet access

## Documentation

The full lab report with screenshots, configs, and explanations is in `Rapport_TP_Administration_Reseau.pdf` (French).

Each service follows the same structure:
1. Installation and base config
2. Testing (client-side verification)
3. Troubleshooting common issues
4. Security considerations

## Why This Matters

These are the services you'll find running on any enterprise network. Understanding how they work at the config level (not just "it works") is essential for:
- Network administration roles
- Security auditing (you need to know what "normal" looks like)
- SOC work (recognizing misconfigurations in logs)

## Context

Semester 3 lab work at KBU (Knowbridge University Institute), Sokode, Togo. Network Administration course.

---

Timothe ALOGNON | Cybersecurity Student
