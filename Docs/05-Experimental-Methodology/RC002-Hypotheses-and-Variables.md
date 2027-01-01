# RC-002 Hypotheses and Variables

## Document Information

**Project:** RC-002 — Enterprise Network Security Observability and Telemetry  
**Project Aegis Phase:** OBSERVE  
**Document Version:** 0.1  
**Status:** Initial Experimental Hypotheses

---

## 1. Purpose

This document defines the initial hypotheses and experimental variables
used to evaluate the RC-002 research question.

The hypotheses are intentionally technology-neutral and are derived from
the research question, objectives, requirements, telemetry model, and
measurement framework.

---

## 2. Primary Research Question

**RQ-RC002**

> To what extent can centralized network telemetry improve the
> observability of normal and abnormal behavior within a segmented
> multi-site enterprise network while preserving legitimate network
> operations?

---

## 3. H1 — Centralized Observability

### Research Hypothesis H1

Centralized collection of selected network telemetry will provide
measurable visibility into events occurring across the required
enterprise telemetry sources and network sites.

### Null Hypothesis H01

Centralized collection of selected network telemetry will not provide
measurable visibility into events occurring across the required
enterprise telemetry sources and network sites.

### Primary Measurements

- M-01 — Telemetry Source Coverage
- M-02 — Event Visibility Rate
- M-06 — Evidence Completeness

### Independent Variable

Availability and use of the centralized telemetry architecture.

### Dependent Variables

- Number and proportion of required telemetry sources observable
- Number and proportion of controlled observable events producing
  usable centralized telemetry

---

## 4. H2 — Behavioral Differentiation

### Research Hypothesis H2

Selected telemetry measurements collected during predefined controlled
abnormal test periods will exhibit measurable differences from the same
measurements collected during defined normal-operation baseline periods.

### Null Hypothesis H02

Selected telemetry measurements collected during predefined controlled
abnormal test periods will not exhibit measurable differences from the
same measurements collected during defined normal-operation baseline
periods.

### Primary Measurement

- M-04 — Behavioral Differentiation

### Candidate Dependent Variables

Depending on technology capabilities, these may include:

- Connection frequency
- Destination diversity
- Port or service distribution
- Denied-access frequency
- Authentication-failure frequency
- Traffic volume
- Infrastructure-event frequency

### Independent Variable

Experimental operating condition:

- Normal-operation baseline
- Controlled abnormal test condition

### Important Interpretation Boundary

A measurable difference between experimental conditions does not, by
itself, demonstrate automated anomaly or threat detection.

RC-002 evaluates whether the selected telemetry makes behavioral
differences observable.

---

## 5. H3 — Operational Preservation

### Research Hypothesis H3

Introduction of the RC-002 observability architecture will preserve the
required legitimate connectivity and infrastructure services inherited
from the RC-001 experimental baseline.

### Null Hypothesis H03

Introduction of the RC-002 observability architecture will result in
failure or material degradation of one or more required legitimate
connectivity or infrastructure-service functions.

### Primary Measurement

- M-05 — Operational Preservation

### Independent Variable

Observability architecture state:

- Baseline/pre-observability condition where measurable
- RC-002 observability architecture active

### Dependent Variables

- Connectivity-test results
- DNS-resolution results
- Required web/intranet-service results
- Required management-connectivity results
- Routing-stability observations
- Other defined regression-test outcomes

---

## 6. Supporting Measurement — Observability Latency

M-03, Event Observability Latency, will initially be treated as a
supporting measurement rather than as the basis of a standalone
hypothesis.

Where the experimental environment provides sufficiently reliable
timestamps, RC-002 will measure:

**Event Observability Latency = Centralized observation time − Event occurrence time**

Latency results shall not be reported with greater precision than the
experimental environment supports.

---

## 7. Controlled Variables

Where technically possible, RC-002 experiments should control or record:

- Network topology
- Device configurations
- Routing configuration
- VLAN structure
- Security-policy configuration
- Telemetry-source configuration
- Test endpoints
- Test duration
- Test procedure
- Observation window
- Time synchronization
- Background traffic conditions

Variables that cannot be adequately controlled shall be documented as
experimental limitations.

---

## 8. Confounding Factors

Potential confounding factors include:

- Background network traffic
- Clock synchronization differences
- Telemetry buffering
- Collection or processing delays
- Packet loss
- Device resource constraints
- Simulator or emulator limitations
- Host operating-system behavior
- Differences between repeated test runs
- Telemetry-source configuration changes

These factors shall be considered when interpreting experimental
results.

---

## 9. Experimental Comparison Model

The basic RC-002 comparison model is:

**NORMAL BASELINE → CONTROLLED CHANGE → OBSERVATION → COMPARISON**

For behavioral experiments:

**State A:** Defined normal operation  
**State B:** Defined controlled abnormal activity

Measurements from State A and State B will be compared using predefined
metrics appropriate to the available telemetry.

---

## 10. Hypothesis Evaluation

Hypotheses shall not be accepted or rejected solely on the basis of
visual inspection of dashboards.

Evaluation shall use retained measurements and evidence associated with
the relevant acceptance criteria.

Where the experimental environment does not provide sufficient evidence
to evaluate a hypothesis, the result shall be reported as inconclusive
or not testable rather than inferred.

---

## 11. Current Status

**Initial hypotheses and variables defined.**

Final thresholds, sample sizes, observation durations, repetitions, and
statistical methods remain to be determined during detailed
experimental-methodology development.

---

### 11.1 M6 Evidence Update — WP01-F08 (2027-01-01)

This is an evidence-status addendum, not a revision of the initial research question, hypotheses, null hypotheses, candidate variables or measurement definitions above.

**H2 — Behavioral Differentiation / M-04:** The approved F08 A03 comparator evaluates one controlled network-path TCP/22 access condition (SERVER-1 to TELEMETRY-1). The 15 complete primary trials provide 25/25 normal successful connections, 25/25 denied timeouts with five initial SYNs and five retransmissions per trial, and 25/25 successful primary recovery connections. Normal and recovery captures showed matching SYN-ACKs without observed matching SYN retransmissions; denied captures showed no matching SYN-ACK, with 50 DROP packets/3000 IP bytes across the five denied trials. The historical A03 trial-summary counts match all six shared quantitative measures across the five denied trial-number comparisons. F08 adds new comparable observations; it does not retrospectively change M4 or M5.

**Scoped interpretation:** The evidence supports H2's predicted measurable difference for the tested controlled access-denial comparison. It does not establish a validated detection rule or threshold, statistical rejection of H02 across the research domain, reliable classification of unknown traffic, or automated intrusion/anomaly detection. Fixed condition order, repeated attempts, one endpoint pair, unequal capture windows, rule-state interruption, extra invalid/incomplete executions and reported GNS3 restart constrain interpretation. Timing comparisons across clocks are not an established delivery-latency measurement. The broader H2 evaluation (including M-04 differentiation criteria/threshold validation) remains open under WP01-F11 and WP-05.

**H3 — Operational Preservation / M-05:** F08 supplies supporting checkpoint evidence (selected services and routing/NAT preserved in complete trials; external ICMP 44/45, 14/15 primary trial preservation PASS, independent restoration checks). Original N01 loss, interrupted D02 and incomplete P04 including five timeouts and restart before successful repeat, and elevated recovery RTT are documented. These do not demonstrate uninterrupted operation of the inherited RC-001 environment or full before/after observability-architecture evaluation. The original H3 question and null remain unchanged; full hypothesis evaluation is not concluded here.

**H1 and M-03:** No new overall H1 or independent cross-source event-delivery latency conclusion is established by F08. Multi-site coverage and the timing-dependent research limitations remain separate.

**Evidence references:**
- [Approved F08 comparator protocol](../14-M6-Research-Execution/RC002-WP01-F08-A03-Comparator-Protocol.md)
- [F08 consolidated results](../14-M6-Research-Execution/RC002-WP01-F08-A03-Comparator/F08-Results.md)
- [F08 A03 comparator analysis](../14-M6-Research-Execution/RC002-WP01-F08-A03-Comparator/F08-Comparator-Analysis.md)
- [F08 evidence manifest](../14-M6-Research-Execution/RC002-WP01-F08-A03-Comparator/F08-Evidence-Manifest.md)
- [WP01 Evidence Audit](../14-M6-Research-Execution/RC002-M6-WP01-Evidence-Audit.md)

This addendum reports supported observations and research boundaries. Administrative closure of the scoped F08 corrective action with limitations does not close F11 or establish complete acceptance of H2 or H3.
