# Neighbourhood Watch: SOC and SIEM Fundamentals

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 – Day 13 |
| **Room** | Neighbourhood Watch: SOC and SIEM Fundamentals
` |
| **Type** | Walkthrough – Beginner |
| **Estimated Time** | 35 minutes |
| **Date Completed** | 14 December 2026 |
| **Environment** | Wareville Watch (In-browser) |
| **Tags** | `soc` `siem` `blue-team` `log-analysis` `alert-triage` `aoc2026` |

> **Disclaimer:** This write-up explains concepts and methodology only. The flag is intentionally redacted in screenshots, in line with TryHackMe's rules.

---

## 1. Overview

In Day 13 of Advent of Cyber 2026, I explored the fundamentals of a **Security Operations Centre (SOC)** and a **Security Information and Event Management (SIEM)** system.

The scenario began with Wareville experiencing a major blackout. While the bank, hospital, and school stopped reporting, McSkidy's SOC continued operating on backup power. The Grid Training Centre also raised a security alert.

Using an interactive platform called **Wareville Watch**, I investigated network records, reviewed alerts, analysed event timelines, identified suspicious activity, and prepared an investigation hand-off.

### Learning Objectives

1. Explain the role of a Security Operations Centre (SOC).
2. Understand how a SIEM collects logs and generates alerts.
3. Recognise host-based and network-based log sources.
4. Understand the difference between an event, log, alert, and incident.
5. Identify source and destination information in network records.
6. Analyse alerts using supporting context.
7. Decide when suspicious activity should be escalated.

**Lab Setup:** Everything was performed inside the Wareville Watch website using the **View Site** option. No AttackBox or virtual machine was required.

---

## 2. Task 1: Watching a Network

### Understanding Source and Destination

A network allows devices to communicate and exchange information.

Every network connection has two important endpoints:

- **Source:** The device or system where the communication starts.
- **Destination:** The device or system receiving the communication.

### First Network Record

```yaml
Time:         08:02
Source:       SCHOOL-LAPTOP-03
Destination:  school.wareville.local
Action:       Allowed
```

### Analysis

At 08:02, the device `SCHOOL-LAPTOP-03` connected to `school.wareville.local`, and the connection was allowed.

The `Action` field represents the decision made by the security control handling the connection, such as a firewall.

- `Allowed` means the connection was permitted.
- `Blocked` means the connection was denied.

**Key Observation:** This was normal network activity. Understanding normal behaviour is important because it helps analysts recognise unusual activity later.

---

## 3. Task 2: Understanding How a SIEM Works

### Core Security Terminology

| Term | Meaning |
|---|---|
| **Event** | A single activity that happens on a device or network, such as a login or connection. |
| **Log** | A stored record of one or more events. |
| **Alert** | A notification generated when activity matches a detection rule. |
| **Incident** | A confirmed security problem that requires investigation and handling. |

### Where Do Logs Come From?

A SIEM collects information from different sources across an organisation's network.

| Source Type | Description | Example |
|---|---|---|
| **Host Sources** | Devices such as laptops, workstations, and servers. | `SCHOOL-LAPTOP-03` recording a sign-in. |
| **Network Sources** | Systems monitoring communication between devices. | Firewalls, proxies, and DNS servers. |

**Important Difference:**

- Host logs show what happened **on** a device.
- Network logs show what travelled **between** devices.

Both sources provide a more complete picture of network activity.

### How Does a SIEM Collect Logs?

A Security Information and Event Management (SIEM) system centralises security information from different devices.

A small agent or log forwarder sends records from individual devices to the central SIEM platform.

This process is known as:

- Log Collection
- Log Ingestion

The SIEM stores and normalises records so analysts can investigate information from different sources in one place.

### How Does a SIEM Generate Alerts?

After collecting logs, a SIEM uses:

- **Correlation:** Connects related records from different sources.
- **Detection Rules:** Identifies patterns that may indicate suspicious activity.
- **Alert Generation:** Notifies analysts when a detection rule matches.

Examples of activity that may trigger alerts include repeated failed logins, access to sensitive systems, or connections to unexpected destinations.

### The Event-to-Incident Process

```text
Events
  |
  v
Logs collected by SIEM
  |
  v
Detection rules identify suspicious activity
  |
  v
Alert generated
  |
  v
Analyst investigates
  |
  v
Confirmed Incident (if evidence supports it)
```

**Key Lesson:** An alert is a question, not a verdict. Investigation is required before classifying it as a confirmed incident.

---

## 4. Task 3: From Events to Alerts

### Investigating the Generator Alert

The first alert involved access to the Wareville generator controller.

```yaml
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed
```

**Screenshot:**

![Generator controller alert queue](day13-alert-queue-2.png)

### Initial Observation

The alert title looked suspicious because it involved access to a generator controller.

However, instead of immediately escalating it, I checked the maintenance schedule for supporting context.

The schedule showed:

```text
Daily generator status check: 08:05
```

**Screenshot:**

![Generator alert matching scheduled maintenance](day13-alert-expected.png)

### Investigation Result

The following details matched the scheduled maintenance:

- Time: 08:05
- Source: MCSKIDY-SOC
- Destination: HOUSE-GENERATOR

The activity was expected and matched the planned generator status check.

**Decision:** I selected **Expected Activity** in Wareville Watch and closed the alert with a documented reason.

### Key Lesson

An alert should not be judged by its title alone.

A legitimate activity can trigger a detection rule. Checking maintenance schedules and other supporting context helps analysts distinguish expected activity from suspicious behaviour.

Closing an alert with a documented reason is also an important part of SOC operations.

---

## 5. Task 4: Investigating the Blackout

The next alert involved the Grid Training Centre and did not match any scheduled maintenance activity.

### Initial Alert

```yaml
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```

### What Is a Heartbeat?

A **heartbeat** is a small, regular message sent by a device to indicate that it is still online and communicating with the monitoring system.

When the heartbeat stops, the monitoring system may raise an alert.

However, a missing heartbeat only tells us that communication stopped. It does not automatically explain why.

**Screenshot:**

![Grid blackout investigation timeline](day13-blackout-timeline.png)

### Analysing the Event Timeline

I reviewed the events in chronological order.

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 | `updates.wareville.local` | Allowed |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | `10.10.24.19` | Allowed, repeated three times |
| 08:14 | GRID-TRAIN-01 | `soc.wareville.local` | Controller heartbeat stopped |

### Approved Destinations

The approved destinations for `GRID-TRAIN-01` were:

```text
updates.wareville.local
soc.wareville.local
```

### Analysing Each Event

**08:11 – Approved Update Destination**

The controller connected to `updates.wareville.local`, which was on the approved destination list.

This appeared to be routine activity.

**08:12 – Test Account Sign-in**

A test account signed in from `TBFC-LAPTOP-07`.

Test accounts may be used by administrators for checks and rehearsals. This was useful context, but it did not prove who was using the laptop or whether an unauthorised action occurred.

**08:13 – Unapproved Destination**

The controller connected to:

```text
10.10.24.19
```

This IP address was not included in the approved destinations list.

The connection occurred three times.

**08:14 – Heartbeat Lost**

One minute after the repeated connection, the controller's heartbeat stopped.

### Important Observation

The sequence that required further investigation was:

1. A connection to an unapproved destination.
2. The connection repeated three times.
3. The controller heartbeat stopped immediately afterwards.

**Screenshot:**

![Pinned evidence showing unapproved connection and heartbeat loss](day13-blackout-pinned.png)

### Evidence Selection

I pinned two important timeline entries:

- The repeated connection to the unapproved destination.
- The controller heartbeat loss.

These records provided the strongest evidence for further investigation.

### Deciding What to Do With the Alert

Wareville Watch provided three response options:

1. Close as Expected.
2. Escalate for Investigation.
3. Declare a Confirmed Attack.

**My Decision: Escalate for Investigation**

Why?

- Closing the alert would ignore suspicious activity.
- Declaring a confirmed attack would go beyond what the available evidence proved.
- Escalating allowed another analyst to investigate the suspicious activity without making unsupported assumptions.

**Key Lesson:** Suspicious activity is not automatically a confirmed attack. A SOC analyst must distinguish between evidence, leads, and conclusions.

---

## 6. Task 5: From Investigation to Hand-off

Escalating an alert is not the final step.

SOC analysts work in shifts, so important findings must be documented for the next analyst. This is known as a **Hand-off**.

A good hand-off should contain:

- What was observed.
- Which asset was affected.
- What evidence was found.
- What action should happen next.

### Observations vs. Conclusions

| Keep in the Hand-off | Leave Out |
|---|---|
| **Observations:** Facts supported by available evidence. | **Unsupported conclusions:** Claims about who caused the activity or why. |

At this stage, the Grid Training Centre activity was a lead, not a confirmed incident.

The evidence showed an unapproved destination being contacted three times before the heartbeat stopped. However, it did not establish who initiated the connection, what data was transferred, or whether the activity caused the wider blackout.

### Building the Hand-off Note

**Screenshot:**

![Empty hand-off form](day13-handoff-empty.png)

### Hand-off Fields

| Field | Value |
|---|---|
| **Affected Asset** | `GRID-TRAIN-01` |
| **Useful Observation** | It contacted an unapproved destination three times before its heartbeat stopped. |
| **Next Action** | Escalate for further investigation. |

**Completed Hand-off:**

![Completed hand-off note](day13-handoff-filled.png)

### Submitted Note

> GRID-TRAIN-01 contacted an unapproved destination three times before its heartbeat stopped. Escalate the alert for further investigation.

The note focused on the available evidence and avoided making unsupported claims.

### Case Closed

**Screenshot:**

![Case closed investigation summary](day13-case-closed.png)

*The flag is hidden.*

### Investigation Summary

| Metric | Value |
|---|---:|
| Records collected by SIEM | 2,481 |
| Events on controller timeline | 4 |
| Relevant evidence pieces | 2 |
| Alerts escalated | 1 |

**Key Observation:** Thousands of records were narrowed down to four relevant events, two important pieces of evidence, and one alert requiring further investigation.

This demonstrates the importance of structured log analysis and alert triage in SOC operations.

---

## 7. Investigation Chain

```text
2,481 SIEM Records
        |
        v
4 Relevant Events on GRID-TRAIN-01
        |
        v
Compare Destinations Against Approved List
        |
        v
Identify Repeated Unapproved Connection
        |
        v
Heartbeat Stops
        |
        v
Pin Two Relevant Pieces of Evidence
        |
        v
Escalate for Further Investigation
        |
        v
Prepare Evidence-Based Hand-off
```

---

## 8. Mistakes and Observations

| What Happened | What I Learned |
|---|---|
| My first reaction to "Generator controller accessed" was that it looked suspicious. | Alert titles alone are not enough; supporting context must be checked. |
| I initially considered the test account sign-in as a possible explanation. | A test account sign-in is a lead, not proof of who performed an action or why. |
| The grid controller connected to an unapproved destination three times. | Comparing network destinations against an approved list helps identify suspicious activity. |
| The heartbeat stopped after the repeated connection. | Timeline analysis helps establish the sequence of events without assuming causation. |

---

## 9. Tools and Concepts Used

| Tool / Concept | Purpose |
|---|---|
| **Wareville Watch** | Interactive SOC console used to review records, investigate alerts, and prepare hand-offs. |
| **Maintenance Schedule** | Used to determine whether generator access was expected. |
| **Approved Destinations List** | Used to identify unexpected network connections. |
| **Event Timeline** | Used to reconstruct activity before the controller heartbeat stopped. |
| **Alert Triage** | Used to decide whether activity should be closed or escalated. |

---

## 10. Defender's Perspective

This lab highlighted several important SOC and blue-team practices:

- **Never judge alerts by their titles alone.** Review supporting logs, maintenance schedules, and approved destinations.
- **Document alert closures.** A documented expected-activity decision helps future analysts understand why an alert was closed.
- **Treat test account activity carefully.** A successful account login does not establish the identity or intent of the person behind it.
- **Monitor unexpected destinations.** Compare outbound connections against approved destination lists.
- **Avoid unsupported conclusions.** Separate observations from assumptions and escalate unresolved questions.
- **Track SOC investigation metrics.** Records reviewed, events identified, evidence collected, and alerts escalated demonstrate the work involved in threat detection.

---

## 11. Key Takeaways

1. A **SOC** monitors, detects, investigates, and responds to security events.
2. A **SIEM** centralises logs from different network and host sources and applies detection rules.
3. Host logs show activity on devices, while network logs show communication between devices.
4. The security terminology follows the sequence **Event → Log → Alert → Incident**.
5. An alert is a signal for investigation, not proof of an attack.
6. Context such as maintenance schedules and approved destinations is essential during alert triage.
7. A suspicious lead should be escalated when the evidence is insufficient to confirm an incident.
8. A good hand-off communicates facts and next actions without unsupported attribution.

**My biggest takeaway:** Effective SOC analysis is not about treating every alert as an attack. It is about understanding normal behaviour, analysing evidence, identifying suspicious patterns, and making decisions supported by facts.

---


## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: [maha27798](https://github.com/maha27798)
- LinkedIn: [Maha Fatima](https://www.linkedin.com/in/maha-fatima-cyberdesign/)

*Learning by doing. One challenge at a time. 🔐*
