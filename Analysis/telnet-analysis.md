# Telnet Plaintext Credential Capture

## What is Telnet?
Telnet is an old protocol (1969) that lets you remotely control another computer over a network.
It was replaced by **SSH** (Secure Shell) because of one fatal flaw:

**Telnet sends everything in plaintext, including your username and password.**

This means anyone with a packet capture tool (like Wireshark) sitting on the same network can
read every character you type, including credentials, commands, and responses.

SSH does the same thing (remote control) but **encrypts the entire session** so intercepted
traffic is unreadable.

---

## What Traffic Did I Capture?
I set up a Telnet server on the Kali Linux VM and connected to it from Windows 11:

```
Windows 11 (192.168.10.20)  →  Kali (192.168.10.40)   telnet 192.168.10.40
```

While Wireshark was capturing on Windows 11's network adapter, I:
1. Logged in with username `kali` and password `kali`
2. Ran commands: `whoami`, `ls`, `pwd`
3. Typed `exit` to close the session

**Setup challenges encountered:**
- Telnet Server was removed from Windows Server 2022 (deprecated by Microsoft)
- Had to install `telnetd` on Kali Linux instead
- Required temporarily giving Kali internet access (NAT) to download the package
- The `inetutils-inetd` service needed manual configuration in `/etc/inetd.conf`

---

## What Wireshark Filter Did I Use?
```
telnet
```

Then: right-click any packet → **Follow → TCP Stream**

This reassembles the entire conversation into one readable view.

---

## What Did I Find?

In the TCP Stream view, the entire session was visible in plaintext:

```
kali login: kali
Password: kali

Linux kali 6.18.12+kali-amd64

$ whoami
kali
$ ls
Desktop  Documents  Downloads
$ pwd
/home/kali
$ exit
```

**The password `kali` was transmitted in plaintext and is fully visible in the capture.**

Even though the password field didn't show characters while typing (the terminal hides them),
the network transmitted every character in cleartext. Wireshark captured all of it.

---

## Why Does This Matter to a SOC Analyst?

**This is a critical finding in any environment.**

If Telnet is running on any system in a corporate network:
- Any attacker who has gained access to the network (or is on the same network segment)
  can passively capture credentials without doing anything visible
- No active attack needed, just run Wireshark and wait
- Credentials captured this way can be used for lateral movement (spreading through the network)

**How attackers use this:**
1. Gain initial foothold on any machine in the network
2. Run a passive packet capture
3. Wait for an admin to Telnet into a server
4. Extract the admin's credentials from the capture
5. Use those credentials to access other systems

**What you do as a SOC analyst:**
- Finding Telnet traffic (port 23) on a corporate network = immediate escalation
- Check which systems have Telnet enabled, they need to be migrated to SSH
- Check if any credentials were captured, assume they are compromised and force password resets
- Review firewall rules, port 23 should be blocked everywhere

**Telnet vs SSH comparison:**

| | Telnet | SSH |
|---|---|---|
| Port | 23 | 22 |
| Encryption |  None |  Full session |
| Password visible? | Yes — in plaintext | No — encrypted |
| Still used? | Legacy systems only | Industry standard |
| Finding severity |  Critical |  Acceptable |

---

## Key Takeaway
> Telnet is a dead protocol that should not exist on any modern network.
> Finding it in a packet capture means credentials are being sent in plaintext.
> As a SOC analyst, Telnet traffic on port 23 is an immediate critical finding —
> escalate, identify affected systems, and force credential resets.
