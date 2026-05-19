# HTTP vs HTTPS Analysis

## What's the Difference?

| | HTTP | HTTPS |
|---|---|---|
| Full name | HyperText Transfer Protocol | HTTP Secure |
| Encryption |  None — plaintext |  TLS encrypted |
| Port | 80 | 443 |
| Can be intercepted? | Yes anyone on the network can read it | No encrypted end to end |
| Padlock in browser? | No | Yes |

**The simple version:** HTTP is like sending a postcard, anyone who handles it can read it.
HTTPS is like sending a sealed letter in a locked box, only the sender and receiver have the key.

---

## What Traffic Did I Capture?
Since our lab has no internet, I used two sources to compare:

- **Telnet session** (from Project Step 7) as the "HTTP equivalent", completely unencrypted, everything readable
- **RDP session** to the DC — uses TLS encryption, same concept as HTTPS

In a real-world scenario you'd visit `http://` vs `https://` sites and see the difference directly.

---

## What Wireshark Filter Did I Use?
For encrypted traffic (HTTPS equivalent):
```
tls
```

For unencrypted traffic (HTTP equivalent):
```
telnet
```

---

## What Did I Find?

### Unencrypted (Telnet: HTTP equivalent):
When I followed the TCP stream on the Telnet capture, I could read:
- The username typed (`kali`)
- The password typed (`kali`)
- Every command run in the session (`whoami`, `ls`, `pwd`)
- Every response from the server

Everything was in plain, readable text. No effort needed to read it.

### Encrypted (RDP/TLS: HTTPS equivalent):
When I followed the TCP stream on the RDP capture:
- I could see the TLS handshake (the negotiation of encryption settings)
- The actual content was completely unreadable, random binary data
- I could see metadata (source IP, destination IP, timing) but not the content

### What a TLS handshake looks like in Wireshark:
```
Client Hello     → "Here are the encryption methods I support"
Server Hello     → "Let's use this encryption method"
Certificate      → Server proves its identity
Key Exchange     → Both sides agree on an encryption key
Application Data → Actual data — now encrypted, unreadable
```

---

## Why Does This Matter to a SOC Analyst?

**1. HTTP is a finding**
Any internal application still running on HTTP is a risk. Credentials, session tokens,
and sensitive data are exposed to anyone on the network. This gets flagged in every security assessment.

**2. TLS version matters**
Old TLS versions (TLS 1.0, 1.1) have known vulnerabilities. SSL Labs grades websites on this.
Finding TLS 1.0 in use is a medium-severity finding. Finding SSL 2.0 or 3.0 is critical.

**3. HTTPS doesn't mean safe**
HTTPS means the *connection* is encrypted — not that the *site* is trustworthy.
Phishing sites use HTTPS too. The padlock only means "your connection to this server is encrypted."

**4. Certificate inspection**
TLS certificates can reveal information even when traffic is encrypted:
- Domain names (visible in SNI, Server Name Indication)
- Certificate validity dates
- Certificate authority
This is how SOC analysts can see what HTTPS sites a machine is connecting to without decrypting traffic.

**Real SOC scenario:** You see HTTP traffic (port 80) from an internal server to an external IP.
That server is sending data in plaintext, potentially credentials or sensitive data.
You flag it for immediate review and recommend forcing HTTPS.

---

## Key Takeaway
> HTTP = everything readable by anyone on the network path. HTTPS = encrypted.
> As a SOC analyst, HTTP traffic should always catch your eye, especially from internal systems
> or to external destinations. TLS doesn't mean safe, but no TLS definitely means vulnerable.
