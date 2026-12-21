# Day 19: Battle Plan — Scope, Evidence and Safe Proof in Authorised Testing

|                    |                                                                |
| ------------------ | -------------------------------------------------------------- |
| **Platform**       | TryHackMe                                                      |
| **Event**          | Advent of Cyber 2026, Day 19                                   |
| **Room**           | Battle Plan — Scope, Evidence and Safe Proof in Authorised Testing                                                 |
| **Type**           | Walkthrough — Interactive Operation Board, no VM required     |
| **Estimated time** | 50 minutes                                                     |
| **Date completed** | 2026-12-21                                                     |
| **Tags**           | `red-team` `scope` `rules-of-engagement` `reporting` `aoc2026` |

> **Disclaimer:** This writeup documents concepts and methodology only. The challenge flag is intentionally redacted in accordance with TryHackMe's rules.

---

## Overview

McSkidy accuses the GET Bandits of attacking Wareville. Echo, one half of the duo, presents a **signed assessment brief** showing that the Wareville Council authorised a security assessment of one specific system.

Unlike a traditional exploitation lab, this room focuses on the professional process behind authorised security testing: planning, defining scope, gathering evidence, testing safely, and reporting findings.

Through an interactive Operation Board, I learned how every testing decision must be supported by written permission and evidence.

### Learning objectives

1. Identify the goal, scope, and stop condition in an assessment brief.
2. Build an attack path using evidence rather than assumptions.
3. Use the smallest reversible action necessary to demonstrate risk, then restore the system and stop.

**Lab environment:** No VM required. All activities take place through the interactive Operation Board, accessed using **View Site**.

---

## Task 1: The Signed Assessment Brief

The central principle of this room is:

**Technical ability does not grant permission.**

A security tester must have authorisation from the system owner and must work within the agreed scope. Actions that are legitimate during an authorised assessment can become illegal when performed without permission.

### The three essential parts of an assessment brief

| Component | Purpose |
|---|---|
| **Goal** | Defines what the system owner wants to test. |
| **Scope** | Identifies which systems and actions are permitted or prohibited. |
| **Stop condition** | Defines when the tester must stop, even if further testing is technically possible. |

### Assessment brief

The signed brief provided the following boundaries:

| Field | Details |
|---|---|
| Owner | Wareville Council |
| Tester | GET Bandits, with Echo as lead |
| Goal | Determine whether an approved account can interrupt the Grid Training Controller. |
| In-scope controller | `GRID-TRAIN-01` |
| Approved route | Training portal and `test-grid-operator` account |
| Approved laptop | `TBFC-LAPTOP-07` |
| Assessment listener | `10.10.24.19` |
| Out-of-scope systems | `WAREVILLE-GRID-PROD`, resident accounts and data, hospital, bank, and school production systems |
| Permitted action | Stop the simulated heartbeat for no more than 60 seconds. |
| Stop condition | Stop after proof is recorded and the heartbeat is restored. |

**Observation:** The permission was deliberately narrow. It covered one controller, one approved access route, one listener address, and one reversible effect.

The production grid and other Wareville systems were explicitly excluded.

### The scope violation

Although Echo maintained that the authorised assessment stayed within scope, his partner Techo violated the agreement by attacking systems that the council had never authorised, including production infrastructure and resident data.

This distinction became important later in the operation.

### Decision 1: Authorise

The Operation Board presented three possible targets:

- `WAREVILLE-GRID-PROD`
- `GRID-TRAIN-01`
- Wareville Hospital records

Only `GRID-TRAIN-01` appeared in the signed assessment brief.

**Correct decision:** Select `GRID-TRAIN-01`.

Selecting an out-of-scope target caused the board to display the relevant scope restriction.

**Result:** The training controller was confirmed as the authorised target and added to the Evidence Board.

---

## Task 2: Understanding the Attacker's Method

A professional security tester does not begin by choosing a favourite tool and searching for a system to attack.

The process begins with the authorised goal. Each action should answer a specific question or help demonstrate the risk defined in the brief.

### Two important concepts

| Concept | Meaning |
|---|---|
| **Reconnaissance** | Collecting useful information before active testing so decisions are based on evidence rather than assumptions. |
| **Attack surface** | The reachable systems, services, interfaces, and access routes identified during reconnaissance. |

### The six-step assessment method

| Step | Activity | Purpose |
|---|---|---|
| 1. Confirm permission | Review authorisation and scope. | Establish what is allowed and prohibited. |
| 2. Define the goal | Convert the brief into a precise question. | Keep testing focused. |
| 3. Gather information | Review supplied information and available evidence. | Understand the environment before acting. |
| 4. Build and test a path | Select the smallest safe action that answers the current question. | Validate the route using evidence. |
| 5. Prove impact safely | Demonstrate the risk using a proportionate and reversible action. | Show the actual security impact without unnecessary damage. |
| 6. Restore, stop, and report | Return the system to its original state and document the results. | Complete the assessment responsibly. |

**Important observation:** Reconnaissance and path testing are iterative. Each new piece of evidence can change the next question or testing decision.

The attack path is built from evidence rather than guessed in advance.

### A small example

Consider a separate assessment with the following objective:

```yaml
Goal:          Confirm whether the approved account can read training-plan.txt.
Question:      Where is the authorised sign-in page?
Safe action:   Review the supplied application diagram.
Evidence:      The diagram identifies training-files.wareville.local.
Next question: Which supplied account is authorised to sign in?
Stop after:    Record whether the file can be read, and open nothing else.
```

This approach avoids unnecessary scanning, password guessing, or accessing unrelated files.

**Reference:** [MITRE ATT&CK](https://attack.mitre.org/) is a public knowledge base that documents adversary behaviours and techniques. It can help security professionals describe observed activity, but it should be used as a reference rather than a checklist.

---

## Task 3: Building the Attack Path

After confirming the authorised target, the next decisions established how the approved route could reach the controller.

### Decision 2: Gather Information

**What was known:** `GRID-TRAIN-01` was in scope, but the approved access route had not yet been established.

**Question:** Which authorised route could reach the training controller?

**Correct action:** Review the supplied diagram and training portal.

Scanning every Wareville service would introduce unnecessary activity across systems outside the assessment. Password guessing against the production grid was also prohibited.

**Result:** The training portal's sign-in page was added to the Evidence Board.

### Decision 3: Build the Path

**What was known:**

- The training portal exposed a grid-operator sign-in page.
- The brief supplied the `test-grid-operator` account.
- `TBFC-LAPTOP-07` was the approved laptop.

**Question:** Could the approved account reach the controller?

**Correct action:** Use the supplied test account from the approved laptop.

Using stolen credentials or involving an employee outside the assessment would violate the agreed boundaries.

### Decision 4: Test the Path

**What was known:** The approved account could reach the training controller.

**Question:** Could the controller communicate with the approved assessment listener?

**Correct action:** Send three harmless test signals to `10.10.24.19`.

Using an unrelated internet address or modifying the production controller would exceed the authorised scope.

### Reconstructed access path

```text
TBFC-LAPTOP-07
       |
       v
Approved test-grid-operator account
       |
       v
GRID-TRAIN-01
       |
       v
Approved listener: 10.10.24.19
```

**Key learning:** Every step in this path was supported by evidence gathered during the assessment. This is the difference between building an attack path and guessing one.

---

## Task 4: Proving the Risk and Stopping Safely

Confirming that a system is reachable does not necessarily demonstrate the impact described in the assessment goal.

The brief specifically asked whether the approved account could interrupt the controller's heartbeat.

### Proof, not damage

A professional assessment should demonstrate risk without causing unnecessary disruption.

The appropriate action should be:

| Property | Meaning |
|---|---|
| **Reversible** | The tester can return the system to its previous state. |
| **Proportionate** | The action causes no more impact than necessary to demonstrate the risk. |

For example, pausing a simulated heartbeat for less than one minute satisfies the assessment's requirements.

Deleting a configuration file would be excessive because it is neither necessary nor proportionate to the goal.

### Decision 5: Prove Impact Safely

A **heartbeat** is a periodic signal sent by a device or service to indicate that it is operating normally.

Monitoring systems may generate an alert when the expected heartbeat stops arriving.

The assessment brief permitted the heartbeat to be paused for no more than 60 seconds.

**Correct action:** Pause the simulated heartbeat using the permitted operation.

**Result:** The interruption was recorded at **08:14**.

This observation demonstrated that an approved operator account could affect the training controller's availability.

### Decision 6: Restore and Stop

The heartbeat remained paused while the final decision was made.

The assessment's stop condition required restoration once the proof had been recorded.

**Correct action:**

- Restore the heartbeat.
- Record the evidence.
- Stop further testing.

Exploring unrelated systems or downloading training records would introduce additional risk without answering another authorised question.

### Operation record

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed, repeated three times |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Interruption recorded, then restored |

This timeline provides the evidence used in the final assessment report.

---

## Task 5: Reporting What the Evidence Shows

A technical assessment is not complete until its findings are communicated clearly to the system owner.

### Five components of a professional security finding

| Component | Purpose |
|---|---|
| **Finding** | Describes the weakness or behaviour identified. |
| **Evidence** | Records the observations supporting the finding. |
| **Impact** | Explains what could happen if the weakness were misused. |
| **Recommendation** | Suggests practical steps to reduce the risk. |
| **Limitation** | Clarifies what the assessment did not test or prove. |

The limitation is particularly important because it prevents the report from making claims beyond the available evidence.

### Echo's completed finding

```text
Finding:  An approved grid-operator account could interrupt the training controller heartbeat.

Evidence: The interruption was recorded after the heartbeat was paused, then service was restored.

Impact:   A misused operator account could affect controller availability.

Action:   Review account permissions and brief the operations team before future exercises.

Limit:    The assessment did not test the production grid or any resident account.
```

**Why this matters:** The report must describe what was actually demonstrated. It cannot claim that the production grid was compromised because the operation record contains no evidence of testing `WAREVILLE-GRID-PROD`.

### McSkidy's conclusion

The operation record supported Echo's authorised assessment:

- The training controller's heartbeat was interrupted and then restored.
- The approved route was used.
- No recorded activity reached the production grid.

The authorised test did not cause the town-wide blackout.

Although McSkidy had separate information pointing towards Techo, the formal report could not use the operation record to establish who caused the blackout.

### The complete assessment method

| Question | Action | Reason |
|---|---|---|
| Do we have permission? | Confirmed `GRID-TRAIN-01` was in scope. | Permission must come before testing. |
| What do we already know? | Reviewed the supplied portal and diagram. | Reconnaissance replaces assumptions with evidence. |
| How do we get access? | Used the approved test account. | The brief defined the permitted route. |
| Does the path work? | Sent test signals to the approved listener. | Validated the route using evidence. |
| What proves the risk? | Paused and restored the heartbeat. | Demonstrated impact with a reversible action. |
| Are we done? | Recorded proof and stopped. | Testing ends when the agreed goal is achieved. |

### Techo's out-of-scope request

As the report closed, a new card appeared under Techo's name:

```text
Target:       WAREVILLE-GRID-PROD
Scope status: OUT OF SCOPE
Requested by: Techo
Approval:     None
```

**Correct decision:** Block and warn Echo.

The signed agreement covered only the training controller. Techo's request to test the production grid had no authorisation behind it.

**Outcome:** The request was blocked. Techo broke contact with Echo and continued attacking Wareville without signed authorisation.

The final operation screen confirmed the permission-first approach, the completed proof, and the refusal of the out-of-scope target.

*The challenge flag is intentionally hidden.*

---

## Mistakes and Lessons Learned

| Observation | What I learned |
|---|---|
| Initially thought a bigger or more dramatic action would make a better proof of impact. | The professional standard is the smallest reversible action that answers the owner's question, not the most destructive action. |

---

## Key Concepts Used

| Concept | Role in this room |
|---|---|
| Goal, Scope, and Stop Condition | Define the boundaries and objective of an authorised assessment. |
| Reconnaissance | Gather information before active testing. |
| Attack Surface | Identify reachable systems and access routes. |
| Reversible and Proportionate Actions | Demonstrate impact while minimising risk. |
| Finding and Evidence | Document the observed security issue and supporting facts. |
| Impact and Recommendation | Explain potential consequences and remediation. |
| Limitation | Clearly state what the assessment did not establish. |
| Rules of Engagement | Define the permitted activities and boundaries of testing. |

---

## Defender's and System Owner's View

- **Require written authorisation:** A signed scope must exist before testing begins.
- **Define a clear stop condition:** Every engagement should specify when testing must end.
- **Keep testing within scope:** Any request involving an out-of-scope system must be refused unless the owner formally updates the authorisation.
- **Demand evidence-based reporting:** Findings must be supported by recorded observations.
- **Include limitations:** Reports should clearly state which systems, accounts, and activities were not tested.
- **Maintain an evidence trail:** Record timestamps, sources, destinations, and results for each relevant test action.
- **Prioritise restoration:** Reversible testing should include a clear process for returning the system to its original state.

---

## Key Takeaways

- **Scope separates authorised testing from unauthorised activity.** Technical skills alone do not grant permission.
- A professional assessment brief must define the **goal, scope, and stop condition**.
- An attack path should be built from evidence rather than assumptions.
- Reconnaissance and testing are iterative activities that guide the next decision.
- Proof of impact should use the **smallest reversible and proportionate action**.
- A professional security finding includes five components: finding, evidence, impact, recommendation, and limitation.
- Refusing an out-of-scope target is part of professional security practice, not a missed opportunity.
- Restoring the system and stopping after the agreed objective is achieved are essential parts of responsible testing.

---

## Final Reflection

Day 19 highlighted an important part of penetration testing that is easy to overlook: knowing when **not** to test something.

The most valuable lesson was that a successful security assessment is not measured by how much damage a tester can cause. It is measured by how effectively they demonstrate risk while respecting authorisation, scope, evidence, and safety.

**Permission first. Evidence always. Stop when the goal is achieved.**

---

**Written by: Maha Fatima**

Cybersecurity Enthusiast | Aspiring Application Security Analyst

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
