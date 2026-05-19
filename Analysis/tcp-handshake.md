# TCP Three-Way Handshake Analysis

## What is TCP?
TCP stands for **Transmission Control Protocol**. It's the language computers use to have a reliable conversation.
Before two computers can send data to each other, they need to "shake hands", agree that they're both
ready to talk. This is called the **three-way handshake**.

Think of it like a phone call:
- You call someone → **SYN** (I want to connect)
- They pick up and say hello → **SYN-ACK** (I hear you, I'm ready)
- You say hello back → **ACK** (Great, let's talk)

Now the connection is established and data can flow.

---

## What Traffic Did I Capture?
I opened an **RDP (Remote Desktop)** connection from Windows 11 to the Domain Controller (192.168.10.10).
RDP uses TCP — so connecting to it generates a handshake that Wireshark can see.

```
Windows 11 (192.168.10.20)  →  DC (192.168.10.10)   [SYN]      "I want to connect on port 3389"
DC (192.168.10.10)          →  Windows 11            [SYN-ACK]  "Got it, I'm ready"
Windows 11 (192.168.10.20)  →  DC (192.168.10.10)   [ACK]      "Perfect, let's go"
```

Port 3389 is RDP's default port.

---

## What Wireshark Filter Did I Use?
```
tcp.flags.syn == 1
```
This shows packets where the SYN flag is set — meaning connection attempts.
Every new TCP connection starts with a SYN packet, so this filter catches all new connections.

---

## What Did I Find?
At first I only saw **TCP Retransmissions** — this meant my connection attempt was failing (RDP wasn't enabled on the DC).
After enabling RDP on the server and reconnecting, I saw a clean handshake:

| Packet | Flags | Meaning |
|---|---|---|
| First | `[SYN]` | Windows 11 initiating connection |
| Second | `[SYN, ACK]` | DC acknowledging and responding |
| Third | `[ACK]` | Windows 11 confirming — connection open |

The RDP stream itself was **encrypted** (TLS) so the content wasn't readable, just the handshake metadata.

---

## Why Does This Matter to a SOC Analyst?

**1. SYN Flood (DoS Attack)**
An attacker sends thousands of SYN packets but never completes the handshake (never sends the ACK).
This exhausts the server's connection table — it runs out of resources and crashes.
In Wireshark: you'd see massive SYN traffic from one IP with no corresponding ACK responses.

**2. Port Scanning**
When tools like nmap scan a network, they send SYN packets to every port.
Open ports respond with SYN-ACK. Closed ports respond with RST (reset).
Seeing SYN packets to 1000 different ports from one machine = port scan in progress.

**3. Unexpected Connections**
If an internal workstation is sending SYN packets to an unusual external IP on a weird port,
that could be malware trying to establish a C2 connection.

**Real SOC scenario:** You see 50,000 SYN packets from a single external IP hitting your web server
in 10 seconds with no ACK responses. That's a SYN flood DDoS. You block the IP at the firewall immediately.

---

## Key Takeaway
> Every TCP connection starts with SYN → SYN-ACK → ACK. When you see SYN without the follow-up,
> something is wrong, either a scan, a flood, or a failed connection worth investigating.
