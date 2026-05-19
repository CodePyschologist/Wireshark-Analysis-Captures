# DNS Traffic Analysis

## What is DNS?
DNS stands for **Domain Name System**. Think of it like a phone book for the internet.
When you type `google.com`, your computer doesn't know where that is — it asks a DNS server
"hey, what's the IP address for google.com?" and the DNS server replies with the answer (e.g. `142.250.80.46`).
Without DNS, you'd have to memorize IP addresses for every website.

---

## What Traffic Did I Capture?
I ran three `nslookup` commands on Windows 11 and captured the DNS requests and responses in Wireshark:

| Command | What It Asked | What Came Back |
|---|---|---|
| `nslookup google.com` | What's the IP for google.com? | Timed out — no internet on this network (expected) |
| `nslookup homelab.local` | What's the IP for homelab.local? | `192.168.10.10` — our Domain Controller |
| `nslookup WIN11-Client.homelab.local` | What's the IP for our Windows 11 machine? | `192.168.10.20` — correct |

---

## What Wireshark Filter Did I Use?
```
dns
```
This shows only DNS packets, filters out everything else so you can focus on name lookups.

---

## What Did I Find?
- Every name lookup generates **two packets**: a **Query** (question) and a **Response** (answer)
- The query goes from my machine → to the DNS server (192.168.10.10, our DC)
- The response comes back with the IP address
- `google.com` timed out because our lab has no internet — the DC couldn't forward the request anywhere
- Internal names (`homelab.local`) resolved fine because the DC manages that DNS zone itself

### What a DNS packet looks like in Wireshark:
```
Source          Destination     Protocol  Info
192.168.10.20   192.168.10.10   DNS       Standard query A homelab.local
192.168.10.10   192.168.10.20   DNS       Standard query response A 192.168.10.10
```

---

## Why Does This Matter to a SOC Analyst?
DNS is one of the most important log sources in cybersecurity. Here's why:

**1. C2 Beaconing (Command & Control)**
Malware calls home to receive instructions. It does this by making DNS queries to attacker-controlled domains.
If you see a machine making DNS queries to a domain registered yesterday, that's a red flag.

**2. DNS Tunnelling**
Attackers can hide data inside DNS queries to exfiltrate (steal) data out of a network.
Normal DNS queries are short. Tunnelled ones are unusually long (e.g. `aGVsbG8gd29ybGQ=.evil.com`).

**3. Domain Generation Algorithms (DGA)**
Some malware auto-generates random-looking domain names (e.g. `xkqzprtv.com`) to evade blocklists.
Seeing many queries to random-looking domains from one machine = malware indicator.

**Real SOC scenario:** You see a Windows workstation making 500 DNS queries per hour to subdomains of a domain
registered 2 days ago. That's almost certainly C2 communication or data exfiltration. You isolate the machine immediately.

---

## Key Takeaway
> DNS is supposed to be boring — just translating names to IPs. When it gets interesting (high volume,
> weird domains, long subdomains, new domains), something malicious is probably happening.
