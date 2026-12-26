# Day 20 — Casing the Joint
## Nmap Reconnaissance, Banner Grabbing and Port Knocking

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 20 |
| **Room** | `Casing the Joint` |
| **Type** | Walkthrough — AttackBox + Lab Machine |
| **Estimated Time** | 60 minutes |
| **Date Completed** | 21 December 2026 |
| **Tags** | `nmap` `port-scanning` `banner-grabbing` `udp` `port-knocking` `aoc2026` |



## 1. Overview

In this challenge, Techo has seized Wareville's power-grid control server and restricted access to its control channel.

The objective was to investigate the simulated server using network reconnaissance techniques, identify exposed services, examine service banners, investigate a UDP beacon, and discover the sequence required to unlock a hidden TCP port.

The investigation used:

- Nmap for port scanning and service detection.
- Netcat for banner grabbing and manual connections.
- `curl` for retrieving web content.
- UDP scanning to investigate the grid relay beacon.

## 2. Learning Objectives

By completing this room, I explored how to:

1. Perform a basic TCP port scan using Nmap.
2. Scan all 65,535 TCP ports with `-p-`.
3. Identify services and version information using `-sV`.
4. Grab service banners using Netcat.
5. Perform UDP scans using `-sU`.
6. Understand the purpose of port knocking.
7. Verify access to a previously filtered port.

## 3. Understanding Port Scanning

Port scanning is a reconnaissance technique used to identify which network ports are open, closed, or filtered.

An easy way to understand it is to imagine an apartment building. Each door represents a port. Knocking on a door and receiving a response provides information about whether a service is available.

**Nmap (Network Mapper)** is a widely used tool for network discovery and security auditing. It sends network probes and analyses the responses to determine port states and identify services.

The investigation followed this approach:

**Start with a default scan → investigate discovered ports → collect service information → follow additional clues.**

---

## 4. Step 1 — Performing a Default TCP Scan

The first step was to identify commonly used open TCP ports.

**Command:**

```bash
nmap <TARGET_IP>
```

By default, Nmap scans the 1,000 most common TCP ports.

**Observed results:**

| Port | Service identified by Nmap |
|---|---|
| 22/tcp | SSH |
| 80/tcp | HTTP |
| 3000/tcp | PPP |
| 8080/tcp | HTTP Proxy |

<text> </text>

**Screenshot:** `images/day20-nmap-scans-curl.png`

### Important observation

The service names shown in a basic scan are Nmap's initial identification based on common port assignments. They do not necessarily reveal the actual application or software version running on that port.

### Scanning all TCP ports

A default scan does not cover every possible TCP port. To investigate the full port range, I used:

```bash
nmap -p- <TARGET_IP>
```

The `-p-` option scans all 65,535 TCP ports.

**Observed result:**

The scan identified the same four open ports and an additional port:

```text
1225/tcp — filtered
```

The room identified this port as the hidden control channel, which would be investigated later.

---

## 5. Step 2 — Inspecting the Power Grid Dashboard

Next, I investigated the web service running on port 80.

**Command:**

```bash
curl http://<TARGET_IP>
```

The command retrieved the dashboard's HTML content directly from the server.

**Observation:**

The dashboard contained information about the simulated power-grid system. Inspecting the returned HTML revealed a comment:

```html
<!-- grid relay still broadcasting on UDP 40311, kill it later -->
```

This comment provided an important clue.

It indicated that a grid relay service was broadcasting on UDP port `40311`.

**Learning point:** HTML comments are visible in client-served source code. Developers should never place credentials, internal operational details, or other sensitive information in them.

---

## 6. Step 3 — Service and Version Detection

A basic port scan identifies port states and provides initial service guesses. However, it does not always reveal the actual software or version.

For deeper service identification, I used Nmap's `-sV` option.

**Command:**

```bash
nmap -sV -p 8080 <TARGET_IP>
```

**Screenshot:** `images/day20-sv-port8080.png`

### Understanding `-sV`

The `-sV` option enables service and version detection. Nmap sends additional probes to identify the software running on the selected port.

**Expected result from the room walkthrough:**

```text
8080/tcp open  http-proxy GridManager/1.6.1
```

The service was identified as **GridManager version 1.6.1**.

### Why version detection matters

Knowing the software version helps security professionals:

- Identify outdated software.
- Research known vulnerabilities.
- Check relevant CVE records.
- Prioritise patching and remediation.

### Troubleshooting note

During my attempt, the terminal displayed Nmap's usage/help text instead of scan results. This indicated that the command had been entered incorrectly.

The command was reviewed and the correct syntax was:

```bash
nmap -sV -p 8080 <TARGET_IP>
```

This was a useful reminder to verify command syntax and option placement when a tool does not behave as expected.

---

## 7. Step 4 — Banner Grabbing with Netcat

The next investigation focused on port 3000.

Banner grabbing is a technique used to collect information directly from a service. Unlike structured service detection, a manual connection may reveal text that the service sends immediately after a connection is established.

**Command:**

```bash
nc <TARGET_IP> 3000
```

**Screenshot:** `images/day20-netcat-3000-banner.png`

### Observed result

The service introduced itself as:

```text
Techo-Relay v3.1
```

It described itself as a crew-only communication daemon.

The service also exposed information from its communication relay, including credentials and a flag. Sensitive values are intentionally not reproduced here.

### Banner grabbing vs service detection

| Technique | Purpose |
|---|---|
| Nmap `-sV` | Identifies services and software versions through probes |
| Netcat banner grabbing | Establishes a direct connection and reads the service's response |

**Security lesson:** Service banners should not expose credentials, internal information, or other sensitive data.

---

## 8. Step 5 — Investigating the UDP Relay Beacon

The HTML comment from Step 2 pointed to UDP port `40311`.

Before scanning it, it is important to understand the difference between TCP and UDP.

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Uses a handshake | No TCP-style handshake |
| Responses often help determine port state | No response may be inconclusive |
| Generally easier to interpret during basic scanning | Often slower and less definitive to scan |

With UDP, receiving no response does not necessarily mean the port is closed. The service may simply remain silent.

### UDP scan command

```bash
sudo nmap -sUVC -p 40311 <TARGET_IP>
```

**Screenshot:** `images/day20-udp-scan.png`

### Understanding the options

| Option | Purpose |
|---|---|
| `sudo` | Runs the scan with elevated privileges |
| `-sU` | Enables UDP scanning |
| `-sV` | Enables service and version detection |
| `-C` | Runs default Nmap scripts |

### Observed result

The scan returned a banner from the Grid Relay Beacon:

```text
**** GRID RELAY BEACON ****
Wareville Power-Grid Relay Frequency 40311
have found the grid relay broadcast!
control channel is locked down.
open the control channel (port 1225),
knock in order: 24, 12, 2026
**** END TRANSMISSION ****
```

This revealed the port-knocking sequence:

1. Port 24
2. Port 12
3. Port 2026

The beacon also identified port `1225` as the control channel.

This matched the filtered port discovered during the full TCP scan.

---

## 9. Step 6 — Understanding and Performing Port Knocking

Port knocking is a technique in which a firewall monitors connection attempts to a specific sequence of ports.

When the correct sequence is received, a firewall rule can temporarily allow access to a protected service.

In this lab, the required sequence was:

```text
24 → 12 → 2026
```

### Sending the sequence

The following commands send the port knocks in order:

```bash
nmap -Pn -n -p 24 <TARGET_IP> && nmap -Pn -n -p 12 <TARGET_IP> && nmap -Pn -n -p 2026 <TARGET_IP>
```

### Understanding the command options

| Option | Explanation |
|---|---|
| `&&` | Runs the next command only if the previous command succeeds |
| `-Pn` | Skips host discovery |
| `-n` | Disables DNS resolution |
| `-p` | Specifies the port to scan |

The sequence must be sent in the correct order. The room also emphasised completing the sequence within the daemon's expected time window.

### Verifying the result

After sending the sequence, I checked port 1225 again.

```bash
nmap -p 1225 <TARGET_IP>
```

**Screenshot:** `images/day20-port-knock.png`

**Observed result:**

```text
1225/tcp — open
```

The port-knocking sequence successfully triggered access to the previously filtered control channel.

The knocked ports themselves remained closed, as expected.

---

## 10. Step 7 — Connecting to the Unlocked Control Channel

After verifying that port 1225 was open, I connected to the service using Netcat.

**Command:**

```bash
nc <TARGET_IP> 1225
```

**Screenshot:** `images/day20-netcat-1225-final.png`

### Observed result

The service displayed:

```text
TECHO'S RELAY UNLOCKED – ACCESS OK
```

This confirmed that the hidden control channel was accessible after the correct port-knocking sequence.

The service also provided the final lab flag, which is intentionally omitted from this writeup.

---

## 11. Complete Reconnaissance Workflow

The investigation followed a sequence in which each discovery guided the next step.

```text
1. Default TCP Scan
   nmap <TARGET_IP>
        |
        v
2. Full TCP Scan
   nmap -p- <TARGET_IP>
   Found filtered port 1225
        |
        v
3. Dashboard Inspection
   curl http://<TARGET_IP>
   Discovered UDP port 40311
        |
        v
4. Service Detection
   nmap -sV -p 8080 <TARGET_IP>
   Identified GridManager 1.6.1
        |
        v
5. Banner Grabbing
   nc <TARGET_IP> 3000
   Identified Techo-Relay
        |
        v
6. UDP Investigation
   sudo nmap -sUVC -p 40311 <TARGET_IP>
   Discovered port-knocking sequence
        |
        v
7. Port Knocking
   24 → 12 → 2026
        |
        v
8. Verification
   nmap -p 1225 <TARGET_IP>
   Port 1225 became open
        |
        v
9. Final Connection
   nc <TARGET_IP> 1225
   Relay unlocked
```

---

## 12. Mistakes and Lessons Learned

| Situation | Lesson |
|---|---|
| The `-sV` command displayed Nmap help text instead of scan results. | Recheck command syntax, flag placement, and target address before assuming the tool is malfunctioning. |
| The default scan did not reveal every relevant port. | Use a full-port scan when the assessment scope permits it. |
| The service name from a basic scan did not provide version information. | Use service/version detection for deeper identification. |
| The UDP beacon required a different scanning approach. | Understand protocol behaviour before interpreting scan results. |

---

## 13. Tools and Commands Reference

### Nmap — Default TCP scan

```bash
nmap <TARGET_IP>
```

Scans the 1,000 most common TCP ports.

### Nmap — Full TCP scan

```bash
nmap -p- <TARGET_IP>
```

Scans all 65,535 TCP ports.

### curl — Retrieve dashboard content

```bash
curl http://<TARGET_IP>
```

Fetches the web page's response.

### Nmap — Service and version detection

```bash
nmap -sV -p 8080 <TARGET_IP>
```

Identifies the service and its version.

### Netcat — Banner grabbing

```bash
nc <TARGET_IP> 3000
```

Connects directly to the service on port 3000.

### Nmap — UDP scan

```bash
sudo nmap -sUVC -p 40311 <TARGET_IP>
```

Scans the specified UDP port with service detection and default scripts.

### Port-knocking sequence

```bash
nmap -Pn -n -p 24 <TARGET_IP> && \
nmap -Pn -n -p 12 <TARGET_IP> && \
nmap -Pn -n -p 2026 <TARGET_IP>
```

Sends the three port knocks in order.

### Verify the control channel

```bash
nmap -p 1225 <TARGET_IP>
```

Checks whether port 1225 is open.

### Connect to the service

```bash
nc <TARGET_IP> 1225
```

Connects to the unlocked control channel.

---

## 14. Defender's Perspective

This lab also demonstrated several security weaknesses that defenders should address.

### 1. Avoid exposing internal information

HTML comments and publicly accessible source code should not contain internal operational details.

### 2. Secure service banners

Custom services should not disclose credentials, flags, internal configuration, or other sensitive information.

### 3. Patch outdated software

Version strings can help attackers identify outdated applications. Organisations should maintain an inventory of software versions and apply security updates promptly.

### 4. Do not rely on obscurity

A filtered port is not automatically secure. Port knocking may make casual discovery more difficult, but it should not replace proper authentication and access controls.

### 5. Monitor unusual network activity

Defenders should investigate:

- Unexpected UDP beacon traffic.
- Sequential connection attempts across multiple ports.
- Unusual service access patterns.
- Exposed management interfaces.
- Unexpected connections to sensitive services.

### 6. Apply layered security

Sensitive management services should use strong authentication, appropriate firewall restrictions, access monitoring, and secure configuration.

---

## 15. Key Takeaways

- A default Nmap scan covers only the 1,000 most common TCP ports.
- The `-p-` option scans the full TCP port range.
- The `-sV` option helps identify service names and software versions.
- Netcat can be used for manual service connections and banner grabbing.
- UDP scanning is different from TCP scanning because UDP is connectionless.
- Port knocking uses a predefined sequence of connection attempts to trigger access to a protected port.
- Reconnaissance is most effective when each finding is used to guide the next investigation step.
- Information exposed through service banners, web source code, and network responses can reveal weaknesses in a system.

---


---

**Written by: Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
