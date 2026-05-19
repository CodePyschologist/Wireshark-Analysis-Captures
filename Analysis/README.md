# Wireshark Protocol Analysis - Project 1.2

## Overview
This project is part of my SOC Analyst home lab build. The goal was to capture real network traffic
in a controlled lab environment, analyze it with Wireshark, and understand what each protocol looks
like at the packet level, the same way a SOC analyst would investigate suspicious traffic.

---

## Lab Environment

| VM | IP Address | Role |
|---|---|---|
| Windows Server 2022 (DC01) | 192.168.10.10 | Domain Controller, DNS Server |
| Windows 11 (WIN11-Client) | 192.168.10.20 | Endpoint — Wireshark ran here |
| Ubuntu Server | 192.168.10.30 | Lab server (pinged for traffic) |
| Kali Linux | 192.168.10.40 | Telnet server for credential capture demo |

**Network:** VMware Host-Only (isolated — no internet on victim machines)
**Tool:** Wireshark (capturing on Ethernet0 adapter of Windows 11)

---

## Captures

| File | Protocol | What It Shows |
|---|---|---|
| `dns-capture.pcapng` | DNS | Name resolution queries to the DC |
| `tcp-handshake.pcapng` | TCP | Three-way handshake from RDP connection |
| `arp-capture.pcapng` | ARP | MAC address resolution on the local network |
| `http-vs-https.pcapng` | TLS | Encrypted vs unencrypted traffic comparison |
| `telnet-capture.pcapng` | Telnet | Plaintext credential exposure over Telnet |

---

## Analysis Write-ups

Each analysis answers:
1. What traffic was captured
2. What Wireshark filter was used
3. What was found
4. Why it matters to a SOC analyst

| File | Topic |
|---|---|
| `analysis/dns-analysis.md` | DNS queries, C2 beaconing, DNS tunnelling |
| `analysis/tcp-handshake.md` | SYN/SYN-ACK/ACK, SYN floods, port scanning |
| `analysis/arp-analysis.md` | ARP requests/replies, ARP poisoning/MITM |
| `analysis/http-vs-https.md` | Plaintext vs encrypted traffic, TLS handshake |
| `analysis/telnet-analysis.md` | Credential exposure, why Telnet is a critical finding |

---

## Key Lessons Learned

1. **DNS is not just boring name resolution**  it's a primary vector for C2 communication,
   data exfiltration, and malware beaconing. DNS logs are some of the most valuable in a SOC.

2. **TCP SYN packets tell a story**  retransmissions mean failed connections,
   floods mean DoS attacks, unexpected SYNs mean scanning or malware.

3. **ARP has no authentication**  anyone on a local network can poison ARP caches
   and redirect traffic. This is how MITM attacks work at layer 2.

4. **HTTP is plaintext**  anything sent over HTTP (or Telnet, or FTP) is readable
   by anyone on the network. Finding these protocols in production is always a finding.

5. **Telnet should not exist on modern networks**  passwords transmitted in cleartext,
   capturable by any passive observer. Critical severity finding in any assessment.

---

## Problems Encountered & Fixed

- **Telnet Server removed from Windows Server 2022**  Microsoft deprecated it.
  Workaround: installed `telnetd` on Kali Linux instead.
- **Kali had no internet**  needed to temporarily switch to NAT adapter to download packages,
  then switch back to Host-Only for the capture.
- **`inetutils-inetd` wouldn't start**  required manually editing `/etc/inetd.conf`
  to uncomment the telnet service line and remove the `<off>` prefix.
- **RDP showed only retransmissions at first**  RDP wasn't enabled on the DC.
  Fixed by enabling it in Server Manager → Local Server → Remote Desktop.

---

## Tools Used
- **Wireshark** — packet capture and analysis
- **Windows CMD** — `nslookup`, `ping`, `arp`, `telnet`, `mstsc`
- **Kali Linux** — Telnet server (`telnetd` + `inetutils-inetd`)

---

## Next Project
**Project 1.3 — Windows Event Log Deep Dive**
Making critical Windows Event IDs real in the lab:
- 4624 (successful logon)
- 4625 (failed logon)
- 4688 (process creation)
- 4720 (user account created)
- 4732 (user added to group)
