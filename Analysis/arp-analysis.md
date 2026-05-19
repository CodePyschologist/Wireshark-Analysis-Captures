# ARP Traffic Analysis

## What is ARP?
ARP stands for **Address Resolution Protocol**. Here's the problem it solves:

IP addresses (like `192.168.10.10`) are logical addresses and they identify a machine on a network.
But to actually send data on a local network, computers need the **MAC address** the physical hardware
address burned into every network card (looks like `00:0c:29:e8:8a:a5`).

ARP is how a computer says: *"Hey, I have the IP address `192.168.10.10`, but what's your MAC address
so I can actually send you data?"*

Think of it like knowing someone's name (IP) but needing their home address (MAC) to mail them a letter.

---

## What Traffic Did I Capture?
I cleared the ARP cache on Windows 11 (forcing it to re-learn MAC addresses) and then pinged other VMs:

```cmd
arp -d *              ← deleted all cached MAC addresses
ping 192.168.10.10    ← pinged the Domain Controller
ping 192.168.10.30    ← pinged Ubuntu Server
```

---

## What Wireshark Filter Did I Use?
```
arp
```
Simple: shows only ARP packets. You'll see two types: requests and replies.

---

## What Did I Find?

### ARP Request (broadcast; sent to everyone on the network):
```
Who has 192.168.10.10? Tell 192.168.10.20
```
Translation: "Anyone out there with IP .10? Please tell .20 your MAC address."
This is sent as a **broadcast** every device on the network receives it.

### ARP Reply (unicast; sent directly back):
```
192.168.10.10 is at 00:0c:29:XX:XX:XX
```
Translation: "That's me! Here's my MAC address."

After this exchange, Windows 11 caches the MAC address so it doesn't have to ask again.
You can see the cache with:
```cmd
arp -a
```

---

## Why Does This Matter to a SOC Analyst?

**ARP Poisoning / ARP Spoofing — a Man-in-the-Middle (MITM) attack:**

ARP has no authentication. Any machine can send a fake ARP reply claiming to be any IP.

Attack scenario:
1. Attacker sends fake ARP replies to the victim: "192.168.10.10 (the DC) is at MY MAC address"
2. Victim updates its ARP cache with the attacker's MAC
3. Now all traffic the victim sends to the DC goes to the attacker first
4. Attacker reads it (or modifies it) then forwards it to the real DC
5. Neither the victim nor the DC knows this is happening

This is how attackers intercept credentials, session cookies, and sensitive data on local networks.

**Detection signs in Wireshark:**
- Duplicate ARP replies for the same IP from different MAC addresses
- Unsolicited ARP replies (replies with no corresponding request)
- One MAC address claiming to be multiple IPs

**Real SOC scenario:** Your SIEM alerts on a machine sending ARP replies it was never asked for.
You check Wireshark, one MAC address is claiming to be both the gateway and the DC.
That's an ARP poisoning attack in progress. You isolate the attacker's machine immediately.

---

## Key Takeaway
> ARP has no security built in, it trusts everything. Attackers exploit this to redirect
> network traffic through their machine. Detecting duplicate or unsolicited ARP replies
> is how you catch MITM attacks on a local network.
