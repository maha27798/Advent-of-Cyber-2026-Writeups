# Day 15 — Who Turned Out the Lights? Network Traffic Analysis with Wireshark

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 15 |
| **Room** | Who Turned Out the Lights? Network Traffic Analysis with Wireshark |
| **Type** | Network Traffic Analysis / Hands-on Lab |
| **Estimated Time** | 40 minutes |
| **Date Completed** | 16–17 December 2026 |
| **Tags** | `wireshark` `pcap` `network-traffic-analysis` `HTTP` `base64` `aoc2026` |

> **Disclaimer:** This write-up covers concepts and methodology only. The flag and training-exercise credential are intentionally redacted in screenshots and examples.

---

## 1. Overview

During the Wareville blackout, McSkidy's SOC had recorded network packets before the incident. Instead of guessing what happened, the investigation used packet captures to reconstruct the attacker's activity.

This room introduced **Wireshark** and network traffic analysis using a training capture, followed by an investigation of the actual blackout capture.

### Learning Objectives

1. Understand packets, IP addresses, and packet captures.
2. Open and inspect PCAP files in Wireshark.
3. Use display filters to identify relevant traffic.
4. Follow network streams to reconstruct conversations.
5. Understand decoded HTTP Authorization headers.
6. Identify attacker activity through a repeated User-Agent signature.

**Lab setup:** A machine with Wireshark installed and two capture files:

- `training.pcapng`
- `blackout.pcapng`

Both files were available in the desktop `artefacts` folder.

---

## 2. Task 2 — What Is Network Traffic?

### Packets

A **packet** is a small unit of data transmitted between computers over a network.

Think of it as an envelope containing:

- Source address — where the packet came from.
- Destination address — where the packet is going.
- Data — the information being transmitted.

A single web page or application request may involve multiple packets.

### IP Addresses

An IP address identifies a device on a network.

Example:

```text
10.87.45.2
```

Each packet contains:

- **Source IP:** The device sending the packet.
- **Destination IP:** The device receiving the packet.

### Common Network Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Communication between web browsers and web servers. |
| DNS | Resolves domain names into IP addresses. |
| TCP | Provides reliable communication between devices. |

### Packet Capture (PCAP)

A **PCAP** file stores network packets captured during a specific period.

For security analysts, packet captures provide evidence that can help reconstruct network activity during an incident.

---

## 3. Task 3 — Getting Started with Wireshark

### Step 1 — Open the Training Capture

Opened `training.pcapng` from the desktop `artefacts` folder.

![Desktop file manager showing training.pcapng and blackout.pcapng](day15-artefacts-folder.png)

### Step 2 — Understand the Three Wireshark Panes

Wireshark provides three main viewing areas:

| Pane | Location | Purpose |
|---|---|---|
| **Packet List** | Top | Displays captured packets in individual rows. |
| **Packet Details** | Bottom-left | Shows protocol information for the selected packet. |
| **Packet Bytes** | Bottom-right | Displays the raw packet data. |

### Step 3 — Understand Packet List Columns

| Column | Meaning |
|---|---|
| No. | Packet number in the capture. |
| Time | Capture time relative to the beginning. |
| Source | IP address that sent the packet. |
| Destination | IP address receiving the packet. |
| Protocol | Protocol identified by Wireshark. |
| Info | Short description of the packet. |

**Important observation:** The Destination column identifies where a packet is going, while the Protocol column helps identify the type of network communication.

### Step 4 — Apply an HTTP Display Filter

Entered the following display filter:

```text
http
```

![Wireshark display filter showing HTTP traffic](day15-http-filter.png)

**Result:** The filter bar turned green, indicating a valid filter. The packet list was narrowed to HTTP requests and responses.

The filter hides unrelated packets from the current view; it does not delete them from the capture.

### Step 5 — Follow an HTTP Stream

Selected an HTTP request, right-clicked it, and chose:

**Follow → HTTP Stream**

![Right-click menu showing Follow and HTTP Stream](day15-follow-menu.png)

![HTTP Stream showing a 401 Unauthorized response](day15-follow-stream-401.png)

**Observation:** Wireshark reconstructed the request and response into readable text.

The stream contained:

```http
401 UNAUTHORIZED
WWW-Authenticate: Basic realm="Wareville Town Hall"
```

This response indicated that the request was rejected before successful authentication.

### Step 6 — Understand the User-Agent Header

An HTTP request commonly includes a `User-Agent` header that identifies the software making the request.

Example:

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

Attackers may use custom User-Agent strings instead of normal browser identifiers.

These unusual values can help analysts identify suspicious requests and connect related activity.

### Step 7 — Find Login Requests

Applied the following display filter:

```text
http.request.uri == "/login"
```

![Wireshark showing filtered login requests](day15-login-filter.png)

**Result:** Two matching requests appeared:

- One rejected request.
- One successful request.

Selected the successful request and expanded:

**Hypertext Transfer Protocol → Authorization**

![Authorization header showing encoded credentials](day15-auth-header-encoded.png)

Wireshark displayed a `Credentials` line after expanding the Authorization header.

![Authorization header showing decoded credentials](day15-auth-header-decoded.png)

> The decoded credential value is intentionally hidden because it is a training-exercise answer.

### Understanding Base64

The Authorization header used **Base64** encoding.

Base64 is not encryption. It is an encoding method that represents data using a different character set.

It does not require a secret key or password to reverse.

Wireshark automatically displayed the decoded credentials when the Authorization field was expanded.

**Security lesson:** Basic Authentication over unencrypted HTTP can expose credentials to anyone who can capture the traffic.

---

## 4. Task 4 — Investigating the Blackout

Opened the second capture:

```text
blackout.pcapng
```

### Step 1 — Filter the Suspect's Traffic

Applied:

```text
http && ip.addr == 10.80.106.200
```

![Filtered blackout traffic showing requests from the suspect IP](day15-blackout-filter.png)

**Observation:** The filtered traffic showed this sequence:

| Request | Response | Observation |
|---|---|---|
| `GET /` | `200 OK` | Initial page request. |
| `GET /admin` | `401 UNAUTHORIZED` | First authentication attempt rejected. |
| `GET /admin` | `200 OK` | Subsequent request succeeded. |
| `POST /admin/blackout` | `200 OK` | Blackout command submitted successfully. |

### Step 2 — Follow the Blackout HTTP Stream

Selected the `POST /admin/blackout` packet and chose:

**Follow → HTTP Stream**

![HTTP Stream showing the blackout request and server response](day15-blackout-stream.png)

The reconstructed request contained:

```http
POST /admin/blackout HTTP/1.1
Host: <power-grid-host>
Authorization: Basic <redacted>
User-Agent: GET-Bandits/1.0
Content-Type: application/x-www-form-urlencoded

zone=all&action=shutdown
```

The server returned:

```html
<title>Wareville Power Grid - Blackout</title>
<h1>Grid Shutdown Confirmed</h1>
<p>Zone: all</p>
<p>Current status: OFFLINE</p>
```

**Result:** The server response confirmed that the blackout request succeeded and the entire zone was reported offline.

### Step 3 — Identify the Attacker's User-Agent

The request contained a distinctive User-Agent:

```http
User-Agent: GET-Bandits/1.0
```

This was not a normal browser identifier. It provided a useful signature for investigating other requests from the same tool.

Applied the following filter:

```text
http.user_agent contains "GET-Bandits"
```

![Wireshark showing multiple requests matching the GET-Bandits User-Agent](day15-useragent-filter.png)

**Observation:** The filter revealed more than the blackout request.

It also showed:

- Earlier `/admin` reconnaissance requests.
- Repeated `GET /checkin?id=N` requests.
- A separate destination: `203.0.113.66:8080`.
- The same `GET-Bandits/1.0` User-Agent across these requests.

The check-in requests appeared roughly a minute apart.

**Key lesson:** Pivoting on a distinctive User-Agent helped connect activity across different destinations.

### Step 4 — Investigate the Check-in Traffic

Followed one of the `/checkin` HTTP streams.

![HTTP Stream showing a check-in request and JSON response](day15-flag-stream.png)

> The flag in the JSON response is intentionally hidden.

The reconstructed request and response contained:

```http
GET /checkin?id=<n> HTTP/1.1
Host: 203.0.113.66:8080
User-Agent: GET-Bandits/1.0
Accept: */*

HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Content-Type: application/json

{"flag": "<redacted>", "status": "ack"}
```

**Observation:** The separate server acknowledged the repeated check-in requests.

This pattern is consistent with a simple command-and-control-style callback, where an attacker's tool periodically contacts another server.

---

## 5. Attack Chain — Reconstructed from the Capture

```text
GET /                         (200 OK)
        |
        v
GET /admin                    (401 Unauthorized)
        |
        v
GET /admin                    (200 OK)
        |
        v
POST /admin/blackout
        |
        | zone=all&action=shutdown
        | User-Agent: GET-Bandits/1.0
        v
200 OK — Grid Shutdown Confirmed
        |
        v
Filter by User-Agent:
GET-Bandits/1.0
        |
        v
Repeated /checkin?id=N requests
        |
        v
Separate external destination:
203.0.113.66:8080
        |
        v
JSON response:
{"flag": "<redacted>", "status": "ack"}
```

The capture connected the successful blackout request with a wider pattern of activity from the same attacker signature.

---

## 6. Mistakes and Lessons Learned

| What Happened | What I Learned |
|---|---|
| Initially tried to inspect raw hexadecimal bytes to find credentials. | Expanding the Authorization field displays the decoded Credentials line automatically. |
| Almost stopped after finding the blackout POST request. | Pivoting on the User-Agent revealed additional check-in traffic and a wider activity pattern. |

---

## 7. Wireshark Filters and Features Used

| Filter / Feature | Purpose |
|---|---|
| `http` | Display HTTP traffic. |
| `http.request.uri == "/login"` | Find requests to the login endpoint. |
| `http && ip.addr == 10.80.106.200` | Isolate HTTP traffic involving the suspect IP. |
| `http.user_agent contains "GET-Bandits"` | Find requests containing the attacker's User-Agent. |
| **Follow → HTTP Stream** | Reconstruct a complete HTTP conversation. |
| **Packet Details → Authorization** | Inspect the Authorization header and decoded credentials. |

---

## 8. Defender's Perspective

This investigation demonstrates several practical defensive lessons:

- **Monitor unusual User-Agent strings:** Custom identifiers on web-facing admin panels can be useful detection signals.
- **Avoid Basic Authentication over plain HTTP:** Base64 encoding does not protect credentials from network inspection.
- **Use HTTPS:** Encrypt communication, especially when accessing administrative interfaces.
- **Monitor repeated outbound connections:** Periodic requests to unfamiliar external destinations may indicate command-and-control activity.
- **Investigate authentication patterns:** Repeated failures followed by success from the same source deserve attention.
- **Preserve packet captures:** PCAP files provide evidence that helps analysts reconstruct incidents instead of relying on assumptions.

---

## 9. Key Takeaways

- A **packet** is a basic unit of network communication.
- A **PCAP** stores captured network packets for later investigation.
- Wireshark display filters reduce noise without removing the original packets.
- **Follow HTTP Stream** reconstructs a complete HTTP conversation in readable form.
- Base64 is encoding, not encryption.
- The Authorization header can expose credentials when transmitted over unencrypted HTTP.
- A distinctive User-Agent can connect related requests across a network capture.
- Pivoting on one suspicious indicator can uncover additional attacker activity.

**My biggest lesson:** Don't stop investigating after finding one suspicious packet. Follow the evidence, identify repeated patterns, and reconstruct the complete attack chain.

---


## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- **GitHub:** https://github.com/maha27798
- **LinkedIn:** https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
