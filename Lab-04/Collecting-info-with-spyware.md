# Lab 4 — Collecting Information with Spyware: Screen Captures and Keyloggers
 
> Personal study notes from a Cybersecurity Fundamentals lab. Summarized at a
> **conceptual / architectural level** for review and portfolio purposes —
> this is not a step-by-step attack recipe. Examines spyware capabilities in
> an isolated, authorized environment, focusing on the technology, its risks,
> and its detection. Follows on from Lab 3 (privilege escalation +
> persistence).
 
---
 
## 📌 Overview
 
| | |
|---|---|
| **Topic** | Spyware, remote monitoring, screen capture, keylogging, camera and microphone access |
| **Tooling referenced** | Metasploit, Meterpreter, msfvenom, Apache |
| **Attacker OS** | Kali Linux |
| **Victim OS** | Windows 10 |
| **Core idea** | A remote-access foothold can expose sensitive user activity and device sensors; these capabilities create serious privacy and security risks |
 
### Learning objectives
1. Understand what spyware is and the kinds of information it can collect.
2. Understand, at a high level, how a Remote Access Trojan (RAT) can provide a remote session.
3. Distinguish a one-time screenshot from continuous screen monitoring.
4. Understand the privacy and security implications of keylogging, camera access and microphone recording.
5. Recognize the main Metasploit concepts and interpret common framework terminology.
6. Identify defensive controls and indicators associated with unauthorized monitoring.
 
---
 
## 🧠 Key Concepts
 
### What spyware is
Spyware is software that collects information about a person, their activity
or their device, often without meaningful knowledge or consent. Depending on
its capabilities, it may collect browsing information, documents,
credentials, keystrokes, screenshots or data from connected sensors.
 
Spyware is not defined by one particular feature — it is defined by its
information-gathering purpose and the way it operates. Some monitoring tools
are legitimate when transparently deployed with consent and appropriate
safeguards; the same capabilities become malicious when used covertly or
without authorization.
 
### RAT versus spyware
 
```mermaid
flowchart TB
    X["Remote-access tooling"]
    X --> R["RAT\nRemote Access Trojan\nMechanism for remote control,\noften disguised"]
    X --> S["Spyware\nInformation-gathering behavior"]
    R --> R1["e.g. interactive session,\ndevice-management capability"]
    S --> S1["e.g. credential theft,\nkeylogging, sensor capture"]
    R -.->|"can deliver / operate"| S
```
 
- RAT describes a remote-access mechanism or tool.
- Spyware describes software or behavior intended to collect information.
- A single malicious program can have both remote-access and
  information-stealing capabilities.
 
### Common spyware capabilities
 
| Capability | What it means | Why it is sensitive |
|---|---|---|
| Password / credential theft | Attempts to obtain passwords, tokens or other authentication material | Can lead to account takeover and lateral movement |
| Information stealing | Collects files, documents, browser data or system information | May expose personal, academic or business information |
| Screen capture | Takes a still image of the current display | May reveal messages, documents or information visible on screen |
| Screen streaming | Repeatedly captures the display to provide a near-live view | Can expose activity as it happens |
| Keylogging | Records keys typed on a device | May capture passwords, messages and other private text |
| Camera access | Captures still images or a live camera feed | Creates a direct physical-privacy risk |
| Microphone access | Records audio from the device | May capture private conversations or confidential discussions |
 
### Screen capture versus screen streaming
 
```mermaid
flowchart TB
    M["Visual monitoring"]
    M --> S["Screen capture"]
    M --> L["Live screen monitoring"]
    S --> S1["One image\nat a particular moment"]
    L --> L1["Repeated images\nover a period of time"]
    S1 --> R1["May expose visible\nmessages or documents"]
    L1 --> R2["May expose user activity\nas it happens"]
```
 
Both can reveal sensitive information even if no file is deliberately
transferred. For example, a notification appearing on screen may disclose
private information.
 
### Why keylogging is dangerous
A keylogger records keyboard input. Depending on its design and filtering,
this may include ordinary text, search queries, messages and credentials
typed into applications.
 
Keylogging is especially dangerous because users may not realize that
information is being recorded. Password managers, multifactor
authentication and endpoint monitoring can reduce risk, but they do not make
an already-compromised endpoint trustworthy.
 
### Camera and microphone monitoring
Camera and microphone access can expose information that is not otherwise
stored as a file on the device. Modern operating systems provide permission
prompts and privacy indicators, but these controls are only effective when
users, applications and security settings are managed appropriately.
 
A camera or microphone feature being technically available does not imply
that access is authorized. In real environments, sensor access must be
transparent, necessary, proportionate and consent-based.
 
---
 
## 🧰 Metasploit for Dummies 101
 
Vocabulary and structure behind the Metasploit commands referenced in the
lab, so a transcript or command output can be read and understood.
 
```mermaid
flowchart TB
    F["Metasploit Framework"]
    F --> C["msfconsole\nCommand-line interface"]
    C --> M["Selected module"]
    M --> O["Module options\nConfiguration"]
    M --> P["Payload\nWhen applicable"]
    P --> S["Session\nIf a connection is established"]
    S --> MT["Meterpreter\nInteractive session environment"]
```
 
| Module type | Beginner-friendly explanation | Typical purpose |
|---|---|---|
| **Exploit** | A component that attempts to take advantage of a vulnerability | Validate whether a vulnerable service or application can be exploited |
| **Payload** | The code or functionality intended to run as part of an operation | Define what happens after a successful exploit |
| **Auxiliary** | A supporting tool that does not primarily provide an exploit payload | Scanning, enumeration, service checks and other supporting tasks |
| **Post** | A component designed to operate after a session already exists | Authorized post-exploitation assessment, such as gathering system information |
| **Encoder** | A component that transforms payload bytes into a different representation | Handles certain character/formatting constraints; not reliable antivirus evasion |
| **Nop** | A component associated with no-operation instructions | Used in some exploit-development contexts |
 
A module's category tells you its general role. It does not, by itself,
tell you whether using it is safe or authorized.
 
**Key terms:**
 
| Term | What it means |
|---|---|
| `msfconsole` | The framework's interactive command-line interface — not a module itself |
| Payload | Code/behavior associated with an operation (callback, shell, specialized session) |
| **Reverse TCP** | The tested machine initiates the outbound connection back to the listener |
| Meterpreter | An advanced payload/session environment, distinct from `msfconsole` |
| Session | An established interaction channel; has an identifier for the operator to track it |
| Handler / listener | Waits for an expected incoming connection; existing ≠ a session has connected |
 
| Option | Meaning |
|---|---|
| `PAYLOAD` | Selects the payload type associated with a handler or exploit workflow |
| `LHOST` / `LPORT` | Local address/port the testing side expects or handles a connection on |
| `RHOST` / `RHOSTS` | Remote target host(s) for modules that act on a remote system |
| `SESSION` | Identifies an existing session for a post-session module |
| `SRVHOST` / `SRVPORT` | Address/port used by a module's supporting service |
 
| Command | What it means |
|---|---|
| `search` / `use` | Find a module / select it so its settings become available |
| `info` / `show options` / `show payloads` | Inspect a module's documentation, options and payload choices |
| `set` / `run` / `exploit` | Assign an option / execute a module's action or handler |
| `sessions` / `background` | List or manage sessions / leave a session active while returning to console |
 
**`msfvenom`** generates and transforms payload files. Conceptually its
arguments describe: platform/architecture, payload selection, connection
settings (callback address/port), output format and path, an optional
wrapper template, and encoding settings. Embedding a payload into a
seemingly legitimate program is **trojanization** — deceptive and harmful
outside a clearly authorized lab. Encoding is not encryption and is not
guaranteed antivirus evasion.
 
---
 
## 🔗 Post-Session Monitoring Lifecycle (High Level)
 
Picking up where Lab 3 left off (an elevated, persistent session already
exists):
 
```mermaid
sequenceDiagram
    participant T as Authorized test operator
    participant F as Metasploit framework
    participant H as Test host
 
    Note over T,H: Starting point: elevated, persistent session (from Lab 3)
    T->>F: Prepare a controlled test payload (msfvenom)
    T->>F: Configure a compatible listener/handler
    Note over H: Test artifact is run in the isolated lab
    H->>F: Outbound callback is attempted
    F-->>T: A session may become available
 
    Note over T,H: Post-session capability assessment
    T->>H: Request screen capture / screen streaming
    T->>H: Request keylogging
    T->>H: Request camera / microphone access
    H-->>T: Captured data returned (lab-only, authorized)
 
    Note over T,H: Defensive review
    T->>F: Assess only explicitly authorized test behavior
```
 
This maps onto the generic **Cyber Kill Chain** phases:
 
| Kill Chain phase | Lab equivalent |
|---|---|
| Weaponization | `msfvenom`-generated test artifact |
| Delivery | Hosting/transfer of the artifact to the test host |
| Installation | Execution of the artifact on the test host |
| Command and Control | Reverse-TCP callback to the handler; session established |
| Actions on Objectives | Screen capture, keylogging, camera/microphone collection |
 
---
 
## 🗺️ Lab Topology & Workflow (High Level)
 
```mermaid
flowchart TB
    A["Lab network and connectivity"]
    B["Payload concept and delivery scenario"]
    C["Listener / handler"]
    D["Test host initiates a callback"]
    E["Remote session becomes available"]
    F["Post-session capability assessment"]
    G["Defensive review and cleanup"]
    A --> B --> C --> D --> E --> F --> G
```
 
| Device | Interface | IPv4 address | Subnet | Operating system |
|---|---|---:|---:|---|
| Victim | Ethernet0 | `192.168.0.10` | `/24` | Windows 10 |
| Attacker / test machine | eth0 | `216.0.0.10` | `/16` | Kali Linux 2021.1 |
| Web server | ens32 | `172.16.0.10` | `/16` | CentOS 7 |
| DNS server | ens32 | `172.16.0.20` | `/16` | CentOS 7 |
| Mail server | ens32 | `172.16.0.30` | `/16` | CentOS 7 |
| BR/FW | ens32 / ens33 / ens34 | `192.168.0.1` / `216.0.0.1` / `172.16.0.1` | `/24` / `/16` / `/16` | CentOS 7 |
 
Connectivity can be directional: a firewall may block a connection
initiated from the external network while allowing one initiated from the
internal network. A successful test from the victim toward the attacker
does not imply the attacker can initiate a connection toward the victim.
 
A file being hosted or downloaded does not prove it has executed; execution
does not guarantee a callback will succeed. Common reasons a session may
not appear: incorrect address/port configuration, network/firewall
restrictions, a handler/payload mismatch, endpoint protection
blocking/quarantining the artifact, the artifact failing to execute, or an
unsupported target environment.
 
**Terminology note:** the supplied handout labels its microphone exercise as
a recording task but shows `webcam_stream` in the text — that is
inconsistent with the stated purpose, since `webcam_stream` refers to
camera streaming, not microphone recording. The correct interpretation
should be checked against the instructor's materials rather than assuming
the printed command is correct.
 
---
 
## 🛡️ Defensive Takeaways (Blue Team view)
 
- **Application control and allowlisting.** Restrict execution of untrusted binaries, especially files downloaded from unverified sources.
- **Endpoint Detection and Response (EDR).** Monitor unusual process behavior, suspicious child processes, unexpected network connections and attempts to access sensitive data.
- **Do not disable endpoint protection.** Antivirus, EDR, firewall and OS protections should remain enabled outside a specifically authorized and isolated exercise.
- **Monitor unusual outbound connections.** A workstation initiating unexpected connections to unfamiliar external hosts or ports is a useful detection signal.
- **Use least privilege.** Everyday accounts should not have unnecessary administrative rights.
- **Protect credentials.** Use a password manager and multifactor authentication; change credentials from a known-clean device if compromise is suspected.
- **Apply camera and microphone permissions.** Allow sensor access only to trusted applications that genuinely need it.
- **Use privacy indicators and user awareness.** Users should know how to recognize camera/microphone activity and report unexpected behavior.
- **Centralize and protect logs.** Forward endpoint and network telemetry to a protected central platform.
- **Investigate rather than simply delete.** If spyware is suspected, preserve evidence, isolate the host through the incident-response process, and determine the scope of exposure.
 
### Potential defensive signals
 
| Signal | Why it may matter |
|---|---|
| Unexpected executable launched from a downloads/temp folder | Could indicate execution of an untrusted file |
| Unusual outbound connection from a workstation | May indicate command-and-control or other unauthorized communication |
| A process accessing camera or microphone unexpectedly | May indicate misuse of device sensors |
| Unusual screen-capture or input-monitoring behavior | May indicate unauthorized surveillance |
| Security tools unexpectedly disabled | Could indicate defense evasion or unsafe configuration |
| New or unfamiliar persistence mechanism | May indicate an attempt to maintain access after reboot |
 
No single signal proves spyware is present. Defenders should correlate
endpoint, identity, network and user-report evidence.
 
---
 
## 📚 Glossary
 
| Term | Meaning |
|---|---|
| **Spyware** | Software that gathers information about a user or device, often without meaningful consent |
| **RAT** | Remote Access Trojan; software that provides remote access while concealing or disguising its purpose |
| **Metasploit Framework** | A framework used for authorized security testing |
| **msfconsole** | Metasploit's interactive command-line interface |
| **Module** | A component that performs a particular security-testing task |
| **Payload** | Code or functionality associated with an operation |
| **Meterpreter** | An advanced Metasploit payload/session environment |
| **Session** | An established interactive communication channel with a test host |
| **Handler / listener** | A component that waits for an expected incoming connection |
| **Reverse TCP** | A connection pattern in which the remote/test host initiates a TCP connection back to the listener |
| **msfvenom** | A Metasploit utility for generating and transforming payload files |
| **Keylogger** | Software or functionality that records keyboard input |
| **Screen capture / streaming** | A still image of the display / repeated capture of the display over time |
| **C2 (Command and Control)** | Communication used to control or coordinate compromised systems |
| **EDR** | Endpoint Detection and Response; technology for monitoring and responding to endpoint threats |
| **Trojanization** | Concealing unwanted functionality inside or alongside software that appears legitimate |
| **Encoding** | Transforming data into another representation; not equivalent to encryption or guaranteed evasion |
 
---
 
### References
- M. Ciampa, *CompTIA Security+ Guide to Network Security Fundamentals*, Cengage Learning, 2021.
- Rapid7, *Metasploit Framework Documentation*. https://docs.metasploit.com/
- Rapid7, *Metasploit Framework*. https://www.metasploit.com/
- Rapid7, *Metasploit Unleashed*. https://www.offsec.com/metasploit-unleashed/
- Apache Software Foundation, *Apache HTTP Server Project*. https://httpd.apache.org/
 