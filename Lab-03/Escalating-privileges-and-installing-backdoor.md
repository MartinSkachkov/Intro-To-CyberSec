# Lab 3 — Privilege Escalation & Backdoor Installation

> Personal study notes from a Cybersecurity Fundamentals lab. Summarized at a
> **conceptual / architectural level** for review and portfolio purposes —
> this is not a step-by-step attack recipe. Follows on from Lab 2 (RAT
> delivery + reverse TCP Meterpreter session).

---

## 📌 Overview

| | |
|---|---|
| **Topic** | Privilege escalation + persistence (backdoor) + anti-forensics |
| **Tooling referenced** | Metasploit, Meterpreter |
| **Attacker OS** | Kali Linux |
| **Victim OS** | Windows 10 |
| **Core idea** | A low-privilege foothold is upgraded to SYSTEM/root, then made to survive a reboot, then its traces are erased |

### Learning objectives
1. Understand the difference between horizontal and vertical privilege escalation.
2. Understand what a backdoor is and why installing one requires elevated privileges.
3. Understand the post-exploitation lifecycle: escalate → persist → cover tracks.

---

## 🧠 Key Concepts

### Why privilege escalation is needed
A regular (non-administrator) account can only touch its own files — it
cannot disable security software, write to protected system directories, or
install anything that survives a reboot. A payload that lands on the victim
with regular-user rights is therefore stuck until those rights are raised.

### Horizontal vs. vertical escalation

```mermaid
flowchart TB
    PE["Privilege escalation"]
    PE --> H["Horizontal\nUser → another user\nsame privilege level"]
    PE --> V["Vertical\nUser → administrator\nhigher privilege level"]
    H --> H1["e.g. accessing another\nregular user's files"]
    V --> V1["e.g. gaining SYSTEM/root\nand full machine control"]
```

This lab demonstrates **vertical** privilege escalation: the attacker's
session goes from a regular user's reverse shell to full SYSTEM-level
control.

### What a backdoor is
A backdoor gives the attacker **persistent** access: a mechanism (e.g. a
service or scheduled task) that re-establishes the attacker's connection
automatically, even after the machine is rebooted — without the victim
re-executing anything. Installing this kind of persistence requires the
elevated privileges obtained in the previous step, since it means writing to
protected parts of the OS.

---

## 🔗 Post-Exploitation Lifecycle (High Level)

Picking up where Lab 2 left off (a low-privilege reverse Meterpreter session
is already established):

```mermaid
sequenceDiagram
    participant A as Attacker (Kali)
    participant V as Victim (Windows 10)

    Note over A,V: Starting point: low-privilege session (from Lab 2)
    A->>V: Attempt automated privilege-escalation techniques
    V-->>A: Fails — OS patched / restricted directories inaccessible

    Note over A,V: Social-engineering based escalation
    A->>V: Prompt victim with a confirmation dialog
    V->>V: Victim accepts the prompt
    V-->>A: New session established with elevated (SYSTEM/root) rights

    Note over A,V: Persistence
    A->>V: Install a persistence mechanism (auto-starting service)
    V->>V: Victim machine is rebooted
    V-->>A: Session re-established automatically after reboot

    Note over A,V: Anti-forensics
    A->>V: Clear Application / Security / System event logs
```

This maps onto the generic **Cyber Kill Chain** phases:

| Kill Chain phase | Lab equivalent |
|---|---|
| Privilege Escalation | Confirmation-dialog trick elevates the session |
| Persistence | Auto-starting service installed |
| Defense Evasion | Logs cleared after the fact |
| Impact (continuity) | Access survives a reboot |

---

## 🛡️ Defensive Takeaways (Blue Team view)

- **Confirmation dialogs (UAC-style prompts) aren't a strong control** if
  users are conditioned to click through them without reading — this needs
  user training plus restricting which processes may request elevation.
- **Monitor for newly created services.** An unexpected auto-starting
  service appearing on a host is a classic persistence indicator and should
  trigger an alert.
- **Centralize logs off-host (SIEM / log forwarding).** If events are
  shipped to a central collector in near-real-time, clearing the local
  Windows Event Log no longer erases the attacker's trail.
- **Least privilege by design.** Elevation should require something beyond
  a single "Yes" click (e.g. a separate admin credential), not just victim
  confirmation.
- **File integrity monitoring** on protected system directories (e.g.
  `System32`) flags unexpected writes immediately after an escalation event.

---

## 📚 Glossary

| Term | Meaning |
|---|---|
| **Privilege escalation** | Exploiting a flaw or weakness to gain a higher level of access than originally granted |
| **Horizontal escalation** | Gaining access to another account's resources at the same privilege level |
| **Vertical escalation** | Gaining a higher privilege level (e.g. regular user → administrator/SYSTEM) |
| **Backdoor** | A mechanism giving an attacker persistent, repeatable access to a compromised machine |
| **Persistence** | A technique that makes access survive events like reboots, without re-running the original payload |
| **Anti-forensics** | Actions taken to remove or obscure evidence of an intrusion (e.g. clearing logs) |

---

### References
- M. Ciampa, *CompTIA Security+ Guide to Network Security Fundamentals*, Cengage Learning, 2021.
- Rapid7, *Metasploit Framework* documentation.