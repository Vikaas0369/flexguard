# FlexGuard

FlexGuard is an independent reliability-assurance prototype for offline field applications.

It combines a small reference field-inspection application with a failure-injection and validation framework that tests how important data behaves under unreliable connectivity, retries, server failures, and evidence-upload problems.

The project contains two main components:

- **FieldSync**, a reference field-inspection application used as the system under test
- **FlexGuard**, a reliability-assurance framework that injects failures, validates recovery and data integrity, records test results, and produces a release decision

> **Independent project:** FlexGuard is not affiliated with FlexManager. It does not access, test, reverse engineer, or make reliability claims about FlexManager software.

---

## Why FlexGuard

Offline field applications can fail in ways that a normal successful API request does not reveal.

FlexGuard focuses on three reliability questions:

- What happens when an inspection cannot reach the server?
- What happens when the server saves a record but the client never receives the acknowledgement?
- What happens when an inspection is created but its evidence upload fails?

The project tests whether those operations can be recovered without losing data, creating duplicate business records, or silently accepting missing evidence.

> **Goal:** verify that important field data remains recoverable and consistent when communication between the client and server becomes unreliable.

---

## Architecture

```text
                       FIELD USER
                           |
                           v
                 +-------------------+
                 |   FieldSync UI    |
                 |      :7861        |
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 |   Chaos Proxy     |
                 |      :9000        |
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 |   FieldSync API   |
                 | FastAPI + SQLite  |
                 |      :8000        |
                 +---------+---------+
                           |
                           v
                     Server State


                 FLEXGUARD ENGINE
                           |
              +------------+------------+
              |                         |
              v                         v
      Scenario Controller        Integrity Checks
              |                         |
              +------------+------------+
                           |
                           v
                   Risk / Outcomes
                           |
                           v
                   Release Decision
                           |
                           v
                    GitHub Actions
```

FieldSync now sends its API traffic through the FlexGuard Chaos Proxy.

This allows FlexGuard to change network behavior while the real reference application workflow continues to use the normal API endpoints.

---

## FieldSync

FieldSync is the purpose-built reference application used to demonstrate FlexGuard.

It allows a user to:

- create an inspection
- enter inspector information
- record findings
- add notes
- assign a risk level
- attach image evidence
- submit an inspection
- view synchronization status

### FieldSync capabilities

| Capability | Purpose |
|---|---|
| Inspection creation | Capture field inspection information |
| Evidence upload | Attach image evidence |
| Submission | Submit completed inspection records |
| Offline queue | Preserve records when the backend path is unavailable |
| Retry | Synchronize queued records after connectivity is restored |
| Idempotency | Prevent duplicate business records during retries |
| Sync status | Track pending, synced, and failed records |

FieldSync uses a persistent local SQLite queue for offline records.

A queued inspection retains the same idempotency key when retried so that uncertain network outcomes do not automatically create duplicate records.

---

# FlexGuard Test Model

FlexGuard currently runs **13 checks**.

They are deliberately separated into two categories:

```text
4 Application Resilience Scenarios
+
9 FlexGuard Detector Checks
=
13 Total Checks
```

This distinction is important.

A detector passing means FlexGuard successfully detected an intentionally injected fault.

A resilience scenario passing means the reference application actually preserved or recovered the business operation safely.

---

## Application Resilience

These are the most important FlexGuard scenarios.

They test real end-to-end behavior rather than simply confirming that an HTTP error can be detected.

| Scenario | What FlexGuard proves |
|---|---|
| Normal Request | Inspection creation and retrieval work normally |
| Offline Recovery | An inspection survives temporary connectivity failure, remains locally queued, later synchronizes, uploads evidence, submits successfully, and creates exactly one server record |
| Lost Acknowledgement | The server commits an inspection, the success response is deliberately lost, the client retries the same operation, and idempotency prevents a duplicate |
| Evidence Upload Recovery | An evidence upload fails, connectivity is restored, the evidence is retried, its checksum is verified, and the inspection is submitted successfully |

### Offline Recovery

In the automated suite, this scenario models temporary API unavailability through the Chaos Proxy; it is a recovery test for an unavailable backend path, not a physical network-disconnection emulator.

FlexGuard validates this flow:

```text
Network/API path unavailable
        |
        v
Inspection cannot reach server
        |
        v
Saved to local queue
Status = PENDING
        |
        v
Connectivity restored
        |
        v
Same queued operation retried
        |
        v
Evidence uploaded
        |
        v
Inspection submitted
        |
        v
Local queue = SYNCED
        |
        v
Exactly one server record exists
```

### Lost Acknowledgement

This scenario reproduces an important distributed-systems uncertainty:

```text
Client sends create request
        |
        v
Server commits inspection
        |
        v
FlexGuard hides successful response
        |
        v
Client cannot know whether request succeeded
        |
        v
Same operation is retried
        |
        v
Server recognizes idempotency key
        |
        v
Existing inspection returned
        |
        v
Exactly one business record exists
```

The scenario validates the **business outcome**, rather than assuming how a production platform must implement duplicate protection internally.

### Evidence Upload Recovery

FlexGuard also validates evidence recovery:

```text
Inspection created
        |
        v
Evidence upload attempted
        |
        v
Failure injected
        |
        v
Evidence not falsely recorded as uploaded
        |
        v
Connectivity restored
        |
        v
Same evidence retried
        |
        v
Server stores evidence
        |
        v
SHA-256 checksum matches
        |
        v
Inspection submitted
```

---

## FlexGuard Detector Checks

These checks verify that the FlexGuard harness can identify injected network and data-integrity conditions.

| Detector Check | Purpose |
|---|---|
| Timeout | Detect a request exceeding its allowed response time |
| HTTP 500 | Detect a server-side failure |
| Slow Response | Detect degraded response performance |
| Missing Record | Detect a deliberately removed inspection |
| Duplicate Record | Detect duplicate stored records |
| Changed Data | Detect unexpected changes to stored inspection data |
| Missing Attachment | Detect missing evidence |
| Checksum Validation | Validate evidence integrity using a file checksum |
| Failure Replay | Record retry attempts and the final failure state |

A detector result of `DETECTED` means the test harness correctly found the injected condition.

It does **not** mean that FieldSync suffered an unresolved production failure.

---

## Test Status, Type, and Outcome

FlexGuard separates three concepts:

| Concept | Values | Meaning |
|---|---|---|
| Test Status | `PASS` / `FAIL` | Whether the check verified its expected condition |
| Scenario Type | `RESILIENCE` / `DETECTOR` | Whether the test validates application recovery or fault detection |
| System Outcome | `SAFE` / `DETECTED` / `UNSAFE` | The resulting reliability interpretation |

A resilience scenario passes only when the reference application preserves or recovers the required business operation safely.

A detector check passes when FlexGuard correctly identifies an intentionally injected fault.

---

## Risk Engine and Release Decision

Each scenario has a risk level:

```text
Low
Medium
High
Critical

FlexGuard calculates a weighted Test Assurance Score across all checks, while release approval is based on the application-resilience scenarios.

A successful run currently reports:
Application Resilience: 4/4 SAFE
Detector Checks: 9/9 PASS
Test Assurance Score: 100.0%
Overall Risk: Low
Release Decision: RELEASE APPROVED

Release rules:
Any required resilience scenario UNSAFE
→ BLOCK RELEASE

All required resilience scenarios SAFE
→ RELEASE APPROVED

Any detector check FAIL
→ CI pipeline FAIL

The assurance score is a supporting test metric, not a claim of production reliability.

---

## Failure Replay

FlexGuard records retry attempts and the final state of a failed operation.

Example:

```text
Request started
Retry attempt 1 → HTTP 500
Retry attempt 2 → HTTP 500
Retry attempt 3 → HTTP 500
Maximum retries reached
Final state: FAILED
```

This makes failure behavior reproducible and easier to investigate than a single generic error message.


---

## Dashboard

The FlexGuard dashboard separates:

- **Application Resilience** — whether FieldSync safely recovered the operation
- **Detector Checks** — whether FlexGuard correctly detected injected faults

A successful run shows:

```text
Application Resilience: 4/4 SAFE
Detector Checks: 9/9 PASS
Failed Checks: 0
Test Assurance Score: 100.0%
Overall Risk: Low
Release Decision: RELEASE APPROVED
```

---

## Screenshots

### FieldSync

FieldSync captures field inspection data, evidence, risk classification, and synchronization state.

![FieldSync inspection workflow](docs/screenshots/fieldsync.png)

### FlexGuard Dashboard

The FlexGuard dashboard separates application resilience from detector checks and produces a release decision.

![FlexGuard reliability dashboard](docs/screenshots/flexguard-dashboard.png)

### GitHub Actions

The same validation executes automatically in CI.

![FlexGuard GitHub Actions pipeline](docs/screenshots/github-actions.png)

---

# CI/CD

FlexGuard uses GitHub Actions on pushes and pull requests to `main`.

The pipeline:

```text
Install dependencies
→ Run release-gate tests
→ Start FieldSync API
→ Start Chaos Proxy
→ Run all 13 FlexGuard checks
→ Generate JSON report
→ Apply release decision

A successful run reports:
Application Resilience: 4/4 SAFE
Detector Checks: 9/9 PASS
Test Assurance Score: 100.0%
Overall Risk: Low
Release Decision: RELEASE APPROVED
PIPELINE RESULT: PASS

The generated JSON report is uploaded as a GitHub Actions artifact rather than committed to the repository.

---

# Running the Project

## 1. Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## 2. Install dependencies

```powershell
pip install -r requirements.txt
```

## 3. Start the complete environment

```powershell
python app.py
```

One command starts the FlexGuard lab.

```text
FieldSync UI
http://127.0.0.1:7861

FlexGuard Dashboard
http://127.0.0.1:7860

Chaos Proxy
http://127.0.0.1:9000

FieldSync API
http://127.0.0.1:8000

FastAPI Documentation
http://127.0.0.1:8000/docs
```

The FieldSync and FlexGuard browser tabs open automatically.

---

# Demo Flow

1. Start the environment:

```powershell
python app.py

2. In FieldSync, create a normal inspection and show that it can reach SUBMITTED / SYNCED.
3. Explain the three important recovery cases:
API unavailable
→ queue locally
→ retry
→ recover

Lost acknowledgement
→ retry same idempotency key
→ exactly one server record

Evidence upload failure
→ preserve operation
→ retry evidence
→ verify SHA-256 checksum

4. Run the FlexGuard test suite from the dashboard.
5. Show the final result:
Application Resilience: 4/4 SAFE
Detector Checks: 9/9 PASS
Release Decision: RELEASE APPROVED

The same validation is also executed automatically by GitHub Actions.

---

# Technology Stack

| Area | Technology |
|---|---|
| Language | Python |
| Backend API | FastAPI |
| User Interface | Gradio |
| Local / Server Storage | SQLite |
| ORM | SQLAlchemy |
| HTTP Client / Testing | HTTPX |
| Automated Tests | Pytest |
| Failure Injection | Custom FastAPI Chaos Proxy |
| CI/CD | GitHub Actions |
| Source Control | Git and GitHub |

---

# Project Structure

```text
FlexGuard/
├── app.py
├── fieldsync/
│   ├── main.py
│   ├── frontend.py
│   ├── offline_queue.py
│   ├── database.py
│   └── models.py
├── guard_engine/
│   ├── runner.py
│   ├── ci_runner.py
│   ├── risk_engine.py
│   ├── dashboard.py
│   ├── chaos/
│   │   └── proxy.py
│   └── scenarios/
│       ├── offline_recovery.py
│       ├── lost_acknowledgement.py
│       ├── evidence_upload_recovery.py
│       └── other detector scenarios
├── tests/
│   └── test_release_gate.py
├── docs/screenshots/
├── requirements.txt
└── README.md

The repository is organized around three layers: the FieldSync reference application, the FlexGuard reliability engine, and the automated CI/release-gate tests.

---

# Engineering Concepts Demonstrated

FlexGuard demonstrates practical work with:

- offline and retry workflow design
- persistent local queues
- API failure injection
- idempotent request handling
- lost-acknowledgement recovery
- duplicate prevention
- evidence-upload recovery
- SHA-256 integrity validation
- automated reliability testing
- CI/CD release gates
- distributed-systems failure reasoning

---

# Scope and Limitations

FlexGuard is a portfolio reliability-engineering prototype.

FieldSync is a purpose-built reference application created specifically as the system under test.

The project does **not**:

- integrate with FlexManager
- test FlexManager systems
- reverse engineer FlexManager
- claim that FlexManager has any of the simulated defects
- attempt to reproduce FlexManager's internal implementation
- guarantee evidence recovery across app restarts or temporary-file cleanup; the prototype currently stores the selected evidence file path rather than copying the file into queue-owned durable storage

The simulated scenarios represent general engineering risks that can occur in offline and distributed field applications.

The Chaos Proxy and reference application are designed for demonstration and engineering validation, not production-scale network emulation or load testing.

---

# Author

**Vikas Y**

Software & DevOps Engineer

GitHub: **Vikaas0369**