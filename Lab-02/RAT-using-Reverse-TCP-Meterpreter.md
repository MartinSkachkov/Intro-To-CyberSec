# Lab 2 — Remote Access Trojan (RAT) via Reverse TCP Meterpreter

> Personal study notes from a Cybersecurity Fundamentals lab. Summarized at a
> **conceptual / architectural level** for review and portfolio purposes -
> this is not a step-by-step attack recipe.

---

## 📌 Overview

|                        |                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------- |
| **Topic**              | Remote Access Trojans (RATs) / Reverse shells                                   |
| **Tooling referenced** | Social-Engineering Toolkit (SET), Metasploit, Meterpreter, Apache2              |
| **Attacker OS**        | Kali Linux                                                                      |
| **Victim OS**          | Windows 10                                                                      |
| **Core idea**          | Victim-initiated outbound connection bypasses inbound firewall/NAT restrictions |

### Learning objectives

1. Understand and define what a RAT is.
2. Understand how a RAT is packaged and delivered (weaponization + social engineering).
3. Understand how a Command & Control (C2) channel is established.
4. Understand post-exploitation actions and anti-forensic techniques (high level).

---

## 🧠 Key Concepts

### What is a Trojan?

A Trojan is malware disguised as legitimate, benign software. The user
willingly installs it because it also appears to perform a useful function
(e.g., a "drive cleaner" app), while a hidden malicious component runs
silently alongside it.

### What is a RAT?

A **Remote Access Trojan** gives an attacker persistent remote control over a
compromised machine. Unlike a traditional direct-connect backdoor, a modern
RAT typically works as a **reverse shell**:

- The **victim** machine initiates the outbound connection to the attacker.
- The **attacker** runs a listener (the C2 server) waiting for that connection.

This matters because most firewalls(stateful)/NAT setups block **inbound** unsolicited
connections but freely allow **outbound** ones — so a reverse connection
"blends in" with normal traffic far more easily than a forward connection
would.

### Why "Meterpreter"?

Meterpreter is an advanced Metasploit payload, not just a simple shell:

| Property              | Description                                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **In-memory**         | Runs via reflective DLL injection — avoids writing the full payload to disk                                      |
| **Encrypted channel** | Communicates over an encrypted/TLS-wrapped socket                                                                |
| **Extensible**        | Additional capabilities (e.g., `priv`, `stdapi`) are loaded over the network at runtime, not compiled in upfront |
| **Process-agnostic**  | Can migrate between running processes to persist discreetly                                                      |

### Payload taxonomy (Metasploit)

```mermaid
flowchart TD
    A[Metasploit Payload] --> B[Single]
    A --> C[Staged]
    B --> B1["Self-contained<br/>e.g. add user, run calc.exe<br/>catchable with plain netcat"]
    C --> D[Stager]
    C --> E[Stage]
    D --> D1["Small, reliable<br/>opens the network connection"]
    E --> E1["Downloaded by the stager<br/>e.g. Meterpreter, VNC injection<br/>no size limit"]
```

---

## 🗺️ Lab Network Topology

```mermaid
flowchart LR
    subgraph Internal["Internal Network /24"]
        V["Victim\nWindows 10\n192.168.0.10"]
    end

    subgraph DMZ["DMZ /16"]
        WEB["Web Server\nCentOS 7\n172.16.0.10"]
        DNS["DNS Server\nCentOS 7\n172.16.0.20"]
        MAIL["Mail Server\nCentOS 7\n172.16.0.30"]
    end

    subgraph WAN["External / WAN /16"]
        ATT["Attacker\nKali Linux\n216.0.0.10"]
    end

    FW["Border Router / Firewall\n(BR/FW)"]

    V --- FW
    FW --- WEB
    FW --- DNS
    FW --- MAIL
    FW --- ATT
```

**Firewall behavior observed in the lab:**

- Attacker → Victim (inbound to internal network): **blocked** by BR/FW policy.
- Victim → Attacker (outbound from internal network): **allowed**.

This asymmetry is exactly what makes the reverse-shell approach effective —
it's a network design/segmentation lesson as much as a malware one.

---

## 🔗 Attack Lifecycle (High Level)

```mermaid
sequenceDiagram
    participant A as Attacker (Kali)
    participant W as Web Server (hosting payload)
    participant V as Victim (Windows 10)

    Note over A: 1. Weaponization
    A->>A: Build malicious payload + start C2 listener

    Note over A,W: 2. Delivery
    A->>W: Host payload on a web server

    Note over V,W: 3. Social Engineering
    V->>W: Victim is lured into visiting the site
    W-->>V: Downloads disguised executable

    Note over V: 4. Execution
    V->>V: User runs the file (defenses disabled/bypassed)

    Note over V,A: 5. C2 Channel Establishment
    V->>A: Outbound connection initiated (reverse shell)
    A-->>V: Listener accepts session

    Note over A,V: 6. Post-Exploitation
    A->>V: Remote commands (recon, file access)
    A->>V: Anti-forensics (process migration to blend in)
```

This maps cleanly onto the generic **Cyber Kill Chain**
phases:

| Kill Chain phase                        | Lab equivalent                               |
| --------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------ |
| Weaponization                           | Payload creation                             | T1587 – Develop Capabilities                                       |
| Delivery                                | Hosting on a web server + luring the victim  | T1189 – Drive-by Compromise                                        |
| Exploitation / Execution                | Victim runs the executable                   | T1204 – User Execution                                             |
| Defense Evasion                         | Disabling local protections before execution | T1562 – Impair Defenses                                            |
| Command & Control                       | Reverse TCP session to attacker              | T1071 / T1095 – C2 over application/non-application layer protocol |
| Discovery / Collection                  | Listing files, directories                   | T1083 – File and Directory Discovery                               |
| Defense Evasion (persistence of access) | Migrating into a trusted process             | T1055 – Process Injection                                          |

---

## 🛡️ Defensive Takeaways (Blue Team view)

This is, in my opinion, the most useful part of the lab to actually retain:

- **Egress filtering matters.** Networks are usually hardened against
  inbound traffic but left wide open outbound. Monitoring/limiting outbound
  connections (especially to unusual ports/destinations) would have broken
  this attack chain at the C2 stage.
- **Endpoint protection should detect in-memory techniques**, not just
  disk-based signatures — reflective DLL injection and process migration are
  designed specifically to evade traditional AV.
- **User training is a real control.** The entire chain depended on a human
  disabling their own protection and running an untrusted executable from an
  unofficial source.
- **Application allow-listing** would prevent unknown/unsigned executables
  from running at all, regardless of user action.
- **Network segmentation** (as modeled by the DMZ in this topology) limits
  blast radius — the victim being isolated from DMZ servers by firewall
  policy is a good example of defense-in-depth, even though it didn't stop
  this specific attack vector.

---

## 📚 Glossary

| Term                       | Meaning                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------- |
| **RAT**                    | Remote Access Trojan — malware giving remote control of a host                                           |
| **C2 (Command & Control)** | Attacker-controlled server receiving/issuing commands to compromised hosts                               |
| **Reverse shell**          | A shell session where the _target_ initiates the connection outward                                      |
| **NAT**                    | Network Address Translation — often incidentally blocks unsolicited inbound connections                  |
| **Meterpreter**            | An advanced, in-memory, extensible Metasploit payload                                                    |
| **Stager / Stage**         | Small connection-establishing component vs. the larger downloaded payload                                |
| **Process migration**      | Moving a running malicious process's execution context into another (trusted) process to evade detection |

---

### References

- M. Ciampa, _CompTIA Security+ Guide to Network Security Fundamentals_, Cengage Learning, 2021.
- D. Kennedy, _The Social Engineering Toolkit (SET)_.
- Offensive Security, _Metasploit Unleashed_ documentation (Payloads, Meterpreter).
