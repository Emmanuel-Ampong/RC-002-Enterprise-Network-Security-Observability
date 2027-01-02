# RC-002 — M6 WP-01 Evidence Audit and Integrity Report

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability and Telemetry  
**Milestone:** M6 — Research Execution  
**Work Package:** WP-01 — Evidence Audit and Integrity  
**Audit Scope:** M3, M4, and M5  
**Status:** IN PROGRESS  
**Report Date:** 2026-10-12
**Corrective-action update:** 2027-01-01 — WP01-F08 closure revision; effective upon operator acceptance and commit. Original audit date and historical observations retained.

**Corrective-action update:** 2027-01-02 — WP01-F09 evidence reconciliation; operator approval recorded, effective upon destination archive checksum verification and commit. Historical A04 records and limitations retained.

---

## 1. Purpose and Scope

This report documents the systematic review of experimental evidence generated during milestones M3–M5 of RC-002.

The audit evaluates:

- **Evidence completeness:** Whether expected experimental results, screenshots, packet captures, and supporting records are available.
- **Evidence consistency:** Whether reported findings agree with retained experimental datasets and observations.
- **Evidence integrity:** Whether retained artifacts can be identified, fingerprinted, and preserved for future verification.
- **Research reproducibility:** Whether the available records sufficiently describe the experiments and their outcomes.
- **Research limitations:** Whether unresolved gaps, measurement constraints, and exceptions are accurately documented.

The audit supports the RC-002 Requirements Traceability Matrix (RTM) and informs subsequent M6 research-execution work packages.

### 1.1 Audit Boundaries

This work package reviews previously collected evidence. It does not retrospectively replace original M3–M5 measurements or establish new detection capabilities. Separately identified M6 corrective-action experiments (including F08) provide new evidence addressing selected historical gaps; these are not presented as original M3–M5 evidence.

A successful audit confirms the quality and traceability of available evidence; it does not automatically establish that every RC-002 functional or non-functional requirement has been satisfied.

### 1.2 Evidence Integrity Principle

SHA-256 fingerprints are used to verify file consistency between observed copies and recorded reference fingerprints.

Matching fingerprints support byte-for-byte consistency at the time of verification. They do not independently establish when an artifact was originally created or whether it was modified before its first recorded fingerprint.

---

## 2. M3–M5 Evidence Inventory and Availability Assessment

### 2.1 M3 — Centralized Telemetry Evidence

The M3 evidence inventory includes six retained screenshots under `Images/M3-Evidence/`.

The previously audited evidence references include:

- `M3-02-SERVER1-Centralized-Telemetry.png`
- `M3-03-EDGER1-Centralized-Telemetry.png`
- `M3-04-Multi-Source-Telemetry-Attribution.png`
- `M3-05-Post-Reboot-Telemetry-Persistence.png`

These artifacts support the documented centralized telemetry configuration, source attribution, and post-reboot persistence observations.

**Audit limitation:** File existence and current SHA-256 fingerprints were checked for selected artifacts, but the visual contents of all six screenshots have not yet been independently verified during WP-01.

**Assessment:** AVAILABLE — VISUAL CONTENT VERIFICATION INCOMPLETE.

### 2.2 M4 — Normal Baseline Evidence

The M4 evidence inventory includes four baseline scenarios:

| Scenario | Measurement or Observation | Retained Evidence |
|---|---|---|
| N01 — ICMP Interzone | Five trials; mean RTT 3.388 ms; no reported packet loss | Trial CSV and five PCAP captures |
| N02 — HTTP Application | Five trials; mean completion time 0.0097632 seconds; HTTP 200 responses | Trial CSV and five PCAP captures |
| N03 — Internet ICMP | Five trials; mean RTT 116.3288 ms; no reported packet loss | Trial CSV and five PCAPNG captures |
| N04 — System Activity | Two source-attribution observations involving SERVER-1 and EDGE-R1 | Trial CSV and supporting text records |

Supporting summary documents include:

- `results/M4-Normal-Baseline/M4-Baseline-Summary.csv`
- `results/M4-Normal-Baseline/M4-Observations.md`

**Audit limitations:** N04 does not establish a quantitative normal Syslog event rate. Recorded collector observation times and source-event timestamps also exhibit a discrepancy requiring investigation before reliable cross-source temporal correlation can be claimed.

**Assessment:** AVAILABLE — BASELINE COVERAGE AND TIME-CORRELATION LIMITATIONS.

### 2.3 M5 — Controlled Abnormal Behavior Evidence

M5 contains four controlled experimental scenarios:

| Scenario | Trials | Evidence Assessment |
|---|---:|---|
| A01 — Connection Frequency | 5 | Result report, trial CSV, screenshots, and five independently inspected packet captures available |
| A02 — Destination and Service Diversity | 5 | Result report, trial CSV, and screenshots available; unresolved T02 UDP/514 marker observation |
| A03 — Controlled Denied Access | 5 | Result report, trial CSV, and screenshots available; operational recovery and comparator limitations remain |
| A04 — Infrastructure Event Burst | 5 | Result report, trial CSV, 31 supplied screenshots and recovered historical collector extract reviewed under F09; trial exceptions, incomplete protocol and timestamp limitations retained |

The four M5 result reports were reviewed against their corresponding trial-summary CSV records, with no numerical inconsistencies identified in the reviewed fields.

The evidence inventory identified 87 M5 screenshots: four associated with A01, twenty with A02, thirty-three with A03, and thirty with A04.

Screenshot inventory counts establish file availability, not independent verification of every image's contents.

**F09 inventory update (2027-01-02):** The later supplied A04 review archive contained 31 screenshots and four documents; all 31 screenshots were inspected. The historical audit recorded 30 A04 screenshots and 87 total M5 screenshots. The one-image difference is recorded without inferring when or why it arose; the historical total is not recomputed without re-inventorying the other scenarios. Historical collector records were also recovered from TELEMETRY-1 and preserved in a separate M6 dataset; see Section 4.2.5.

**Assessment:** AVAILABLE WITH LIMITATIONS — EVIDENCE COMPLETENESS AND MEASUREMENT GAPS REMAIN.

### 2.4 A01 Packet-Capture Recovery

Five A01 packet captures were discovered under the M4 N03 dataset directory rather than the intended M5 A01 directory.

All five captures were copied to:

`datasets/M5-Controlled-Abnormal-Behavior/A01-Connection-Frequency/`

Each copied file passed SHA-256 comparison against its previously recorded original fingerprint.

The five verified captures were committed to Git as commit `46f2183` and successfully pushed to `origin/main`.

The original captures were preserved.

**Assessment:** RECOVERY COMPLETE — COPY INTEGRITY VERIFIED AND GIT PRESERVATION CONFIRMED.

The recorded fingerprints establish consistency between the audited copies and reference files at verification time, not an uninterrupted chain of custody from initial experiment execution.

---

## 3. Evidence Consistency, Integrity, and Research Limitations

### 3.1 M3 — Centralized Telemetry

The retained M3 evidence supports the documented implementation of centralized Syslog collection and source attribution.

The audit identified the following limitations:

- The visual contents of all six M3 screenshots have not yet been independently reviewed during WP-01.
- Availability of screenshots does not, by itself, establish complete telemetry coverage.
- Cross-source timestamp synchronization has not been demonstrated.

**Audit disposition:** Evidence available; visual verification and time-correlation assurance remain incomplete.

### 3.2 M4 — Normal Baseline

The reviewed M4 baseline summaries and trial datasets are consistent with the reported measurements for N01, N02, and N03.

N04 originally provided categorical evidence of Syslog source attribution without establishing a quantitative normal event-generation or collection rate.

WP01-F03 remediation was conducted on 2026-10-19 using a controlled 60-minute observation window (13:38:50–14:38:50 UTC). The centralized collector retained five EDGE-R1 events and five SERVER-1 events, establishing observed collection rates of 5 events/hour per source and 10 events/hour combined.

The event records, observation-window metadata, and SHA-256 checksum manifest are preserved in `RC002-WP01-F03-Repeat-Baseline/`. The methodology, measurements, integrity verification, and limitations are documented in `RC002-M6-WP01-F03-Quantitative-Baseline.md`.

The measurement represents one observation window of routine cron-related syslog activity. It does not establish long-term variability, complete source-to-collector event delivery, or a statistically representative baseline.

The historical source-versus-collector timestamp discrepancy was investigated separately under WP01-F04, which is recorded as CLOSED WITH LIMITATIONS.

**Audit disposition:** WP01-F03 CLOSED WITH LIMITATIONS. A controlled quantitative Syslog collection-rate comparator has been established and supported by integrity-verified evidence. Long-term baseline characterization and delivery-completeness assurance remain outside the demonstrated results.

### 3.3 M5 A01 — Connection Frequency

Independent packet-level inspection of the five recovered A01 captures supports the following aggregate observations:

| Metric | Verified Observation |
|---|---:|
| Trials | 5 |
| HTTP GET requests | 100 |
| HTTP 200 responses | 100 |
| TCP conversations | 100 |
| Filtered TCP packets | 1,000 |
| Filtered TCP bytes | 132,800 |

Each trial contains 20 HTTP transactions and 20 corresponding TCP conversations.

The captures support the reported increase in transaction count relative to the M4 N02 single-transaction trial structure.

However, the experiment does not independently establish malicious behavior, automated detection, or a statistically validated detection threshold.

The five PCAPNG files contain no recorded capture-interface statistics entries. Consequently, the reported zero capture drops cannot be independently verified from retained PCAPNG interface statistics.

All five recovered copies passed SHA-256 comparison against previously recorded reference fingerprints and were preserved in Git commit `46f2183`.

**Audit disposition:** Packet-level findings verified; capture-drop verification and detection claims remain limited.

### 3.4 M5 A02 — Destination and Service Diversity

The A02 results describe five trials involving internal and external destinations and multiple protocols or services.

Collector-side confirmation of the UDP/514 marker was documented in four of the five trials.

For T02, the expected UDP/514 marker was absent from the retained filtered capture and collector observation. The underlying cause remains unresolved.

The available evidence does not justify classifying this absence as a confirmed transmission failure.

The original A02 trial-summary records lack quantitative packet-count, captured-byte, and duration measurements.


**WP01-F07 — Historical Evidence Recovery and Quantitative Remediation:**

Initial remediation recovered historical A02-T05 packet-level evidence from the original GNS3 capture `SERVER-1_eth0_to_SERVER-SW1_Ethernet1.pcap`. The reconstructed observation window (frames 40–72) contained 33 packets, 2,549 captured bytes, and a duration of 31.410 seconds. Frame 66 contained the confirmed `RC002-A02-T05-UDP514` marker.

The recovery methodology, original capture SHA-256 fingerprint, recovered measurements, and limitations are documented in `RC002-M6-WP01-F07-T05-Capture-Recovery.md`.

These historical measurements describe a reconstructed capture window rather than independently verified complete-trial boundaries. Equivalent quantitative measurements remain unavailable for the original A02-T01–T04 trials.

Subsequent remediation involved five newly executed controlled quantitative repeat trials, R01–R05, conducted on November 16–17, 2026.

The repeat trials established:

- 161 captured packets across five marker-defined observation windows.
- 12,647 total captured frame bytes.
- 61.266 seconds of combined experimental observation time.
- Consistent observation of 12 ICMP packets per trial.
- Successful internal and external ICMP connectivity across all five trials.
- Successful TCP/22 and TCP/514 connectivity checks across all five trials.
- Independent collector confirmation of all 15 controlled UDP/514 experimental markers.
- Five preserved PCAP files with documented SHA-256 fingerprints.
- Independently validated descriptive and protocol-level statistics.

**Consolidated Verification Evidence:**

[A02-F07 Consolidated Quantitative Repeat Trial Analysis](RC002-WP01-F07-A02-Repeat-Trials/A02-F07-Consolidated-Repeat-Trial-Analysis.md)

These new measurements provide quantitative evidence supporting controlled destination and service diversity observations and preliminary experimental repeatability.

However, the repeat trials do not retrospectively recover missing original A02 measurements or reproduce every original HTTP/HTTPS activity. Background traffic, limited trial count, and cross-system timestamp discrepancies also constrain interpretation.

The original A02-T02 UDP/514 marker remains unverified in the retained historical evidence. WP01-F06 has been administratively CLOSED WITH LIMITATIONS following the documented investigation. A procedural omission is a plausible but unconfirmed explanation; neither the original transmission nor collector receipt has been established. See the [WP01-F06 A02-T02 Marker Investigation](RC002-M6-WP01-F06-A02-T02-Marker-Investigation.md).


**WP01-F07 Final Disposition:** CLOSED WITH LIMITATIONS. Five controlled quantitative repeat trials have been completed, independently analyzed, and published. The original A02 measurements remain partially unrecovered, and the repeat procedure does not fully reproduce the original experiment.

**Audit disposition:** The A02 quantitative evidence gap has been addressed through five newly executed, independently analyzed controlled repeat trials (R01–R05). The original A02-T01–T04 quantitative measurements remain unrecovered, and the repeat procedure does not fully reproduce the original experiment. WP01-F07 is CLOSED WITH LIMITATIONS. The separate WP01-F06 investigation examined the missing original A02-T02 UDP/514 marker using historical execution records, shell history, packet-capture evidence, and collector logs. A procedural omission is plausible but unconfirmed. The original T02 transmission and collector receipt remain unverified. WP01-F06 is CLOSED WITH LIMITATIONS as an investigated historical evidence gap, not as a confirmed successful transmission. See [F06 Investigation Report](RC002-M6-WP01-F06-A02-T02-Marker-Investigation.md).


### 3.5 M5 A03 — Controlled Denied Access

The A03 results document five controlled trials using a narrowly scoped temporary firewall DROP rule.

Across the five trials, the reports record:

- 25 connection attempts affected by the rule.
- 25 corresponding connection timeouts.
- 50 dropped packets in the firewall counters.
- 3,000 dropped bytes in the firewall counters.

The evidence supports controlled denial behavior and documented restoration testing.

Limitations include transient external connectivity variation, incomplete normal-versus-denied comparator coverage, and the need to distinguish firewall counter observations from broader network-security detection capability.

**Historical audit disposition:** Controlled denial observations supported; quantitative normal comparator and operational-regression evidence were incomplete in the original M5 dataset.

**WP01-F08 corrective-action update (2027-01-01):** The approved and frozen F08 A03 comparator protocol (commit `474eeec`) established five NORMAL, five DENIED and five RECOVERY primary trials with five TCP/22 attempts per trial. See [consolidated results](RC002-WP01-F08-A03-Comparator/F08-Results.md), [A03 comparator analysis](RC002-WP01-F08-A03-Comparator/F08-Comparator-Analysis.md), and [evidence manifest](RC002-WP01-F08-A03-Comparator/F08-Evidence-Manifest.md). Original A03 data are unchanged.

| Metric | Original A03 | F08 NORMAL | F08 DENIED | F08 RECOVERY |
|---|---:|---:|---:|---:|
| Trials | 5 | 5 | 5 | 5 |
| Connection attempts | 25 | 25 | 25 | 25 |
| Successful connections | 0 (inferred from 25 timeouts) | 25 | 0 | 25 |
| Timeouts | 25 | 0 | 25 | 0 |
| Initial SYNs | 25 | 25 | 25 | 25 |
| SYN retransmissions observed | 25 | 0 | 25 | 0 |
| Observed SYN-ACKs | NA (not in historical summary) | 25 | 0 | 25 |
| Firewall DROP packets | 50 | NA | 50 | NA |
| Firewall DROP IP bytes | 3000 | NA | 3000 | NA |

The supplied original [A03 trial summary](../../datasets/M5-Controlled-Abnormal-Behavior/A03-Controlled-Denied-Access/A03-Trial-Summary.csv) records identical shared quantitative counts to F08 DENIED in all five trial-number comparisons. The historical raw A03 captures are not independently re-audited by this comparison. New F08 normal measurements address the missing comparable TCP/22 baseline without modifying M4. Five attempted connections per denied trial generated five initial SYNs plus five observed retransmissions, not ten distinct attempted connections.

The approved target rule was removed after D05; separate post-rollback source and firewall checks and the complete recovery trials corroborate sampled restoration. The original N01 external ICMP control was 2/3; the later 3/3 recheck is separate. All 15 accepted trials recorded successful TCP/514, exact UDP/514 collector receipt and HTTP 200; internal ICMP was 45/45 and external ICMP was 44/45. Fourteen of 15 primary operational-preservation checkpoints were PASS.

**Disposition:** CLOSED WITH LIMITATIONS upon operator acceptance and commit of this revision. The new primary comparator and sampled recovery satisfy the corrective-action objective. See Section 4.2.4 for exclusions and qualifications. No claim of continuous access, automatic detection, or causal attribution for historical external connectivity exceptions is made.

### 3.6 M5 A04 — Infrastructure Event Burst

The A04 results document five trials involving 20 unique benign Syslog markers per trial.

The retained records report:

- 100 intended markers.
- 100 received markers.
- 100 unique received markers.
- Zero missing or duplicate markers in the reported trial observations.

These results support successful marker collection within the documented trial conditions.

However, T01 and T04 contain recorded operational exceptions. Some supporting screenshots are missing or insufficiently clear, and the frozen trial protocol does not fully capture the reconstructed execution procedure.

Clock synchronization was not verified, so precise event-delivery latency cannot be established.

The experiment also lacks a quantitative M4 normal Syslog event-rate comparator.

**F09 evidence reconciliation (2027-01-02):** Recovered trial-marker records from the original source-specific collector log corroborate 100 distinct intended identifiers and all five recorded collector timestamp ranges. Each trial contains E01–E20 exactly once. The supplied archive was independently decoded and both embedded SHA-256 checksums reverified. The recovered extract resolves the T02 numeric-count evidence gap without altering the original screenshot; it does not recreate missing T01 generation or operational-check screenshots, establish clock synchronization, or authenticate the historical UDP sender.

HTTP checks shown were local to SERVER-1; internal ICMP separately supports cross-zone reachability. Discrete pre/post checks, including the T01 and T04 pretrial exceptions, do not prove uninterrupted availability. No new A04 generation was executed during this reconciliation.

**Audit disposition:** CLOSED WITH LIMITATIONS for WP01-F09 upon the operator-approved checksum/commit gate. The scoped reconciliation, missing-evidence inventory and limitations are documented in [F09 A04 Evidence Reconciliation](RC002-WP01-F09-A04-Reconciliation/F09-A04-Evidence-Reconciliation.md) and Section 4.2.5. Original A04 classifications are unchanged, and F10 delivery latency remains OPEN.

### 3.7 Integrity and Reproducibility Conclusions

The audit establishes that substantial M3–M5 evidence is retained and that the recovered A01 captures are consistent with their recorded reference fingerprints.

It does not establish a complete historical chain of custody for every artifact.

The initial audit identified screenshot inspection, timestamp discrepancies, the A02 T02 UDP/514 observation, comparator coverage, operational recovery, and security verification as corrective-action matters. The current dispositions are governed by the register in Section 4.2, including documented limitations on administratively closed findings. F08 adds a selected TCP/22 comparator and sampled recovery verification; F09 reconciles A04 retained evidence and exceptions, with 100/100 historical markers independently corroborated. Broader differentiation thresholds, A04 delivery latency, and telemetry security remain open. Continue preservation of evidence references and experimental exceptions.

These findings inform the remaining M6 work packages and must be reflected accurately in subsequent requirements-traceability updates.

---

## 4. Audit Findings and Corrective-Action Register

### 4.1 Findings Classification

The WP-01 audit classifies outstanding issues according to their effect on research validity, evidence completeness, reproducibility, and requirements traceability.

**HIGH:** A gap that materially limits the strength of a research conclusion, requirement verification, or reproducibility claim.

**MEDIUM:** A gap that reduces evidence quality or completeness but does not invalidate the principal observations already supported by retained records.

A finding is marked **CLOSED** only when its corrective action has been completed and independently verified. **CLOSED WITH LIMITATIONS** records completion and verifies the scoped corrective action while explicitly retaining unresolved evidence gaps, departures, and research limitations. It does not assert complete historical evidence recovery or unrestricted requirement satisfaction.

### 4.2 Corrective-Action Register

| Finding ID | Finding | Priority | Required Corrective Action | Status |
|---|---|---|---|---|
| WP01-F01 | A01 captures were stored under the M4 N03 directory | MEDIUM | Copy captures into M5 A01, verify SHA-256 fingerprints, and preserve them in Git | CLOSED |
| WP01-F02 | M3 screenshot contents had not all been independently inspected | MEDIUM | Independently inspect all six M3 screenshots, assess whether each supports its stated claim, and document evidentiary limitations | CLOSED WITH LIMITATIONS |
| WP01-F03 | M4 N04 lacks a quantitative normal Syslog event-rate baseline | HIGH | Establish a controlled, measurable normal event-rate comparator | CLOSED WITH LIMITATIONS |
| WP01-F04 | Source and collector timestamps showed a substantial discrepancy | HIGH | Verify clocks, time zones, and timestamp interpretation before correlation analysis | CLOSED WITH LIMITATIONS |
| WP01-F05 | A01 PCAPNG files lack capture-interface statistics entries | MEDIUM | Qualify capture-drop claims, document the historical measurement limitation, and define verifiable capture-quality measurements for future trials | CLOSED WITH LIMITATIONS |
| WP01-F06 | A02 T02 UDP/514 marker was not confirmed in retained evidence | HIGH | Investigate the missing transmission/receipt observation, preserve historical uncertainty, and document suspected procedural omission in [F06 Investigation Report](RC002-M6-WP01-F06-A02-T02-Marker-Investigation.md) | CLOSED WITH LIMITATIONS |
| WP01-F07 | A02 trial records lack quantitative packet, byte, and duration metrics | MEDIUM | Define and collect measurable traffic-diversity observations | CLOSED WITH LIMITATIONS |
| WP01-F08 | A03 lacks a complete normal-versus-denied comparator | HIGH | Establish controlled comparator evidence and verify operational recovery; see [F08 Comparator Analysis](RC002-WP01-F08-A03-Comparator/F08-Comparator-Analysis.md) and Section 4.2.4 | CLOSED WITH LIMITATIONS |
| WP01-F09 | A04 contains trial exceptions and incomplete supporting documentation | MEDIUM | Reconcile trial records, identify missing evidence, and preserve explicit limitations; see [F09 A04 Evidence Reconciliation](RC002-WP01-F09-A04-Reconciliation/F09-A04-Evidence-Reconciliation.md) and Section 4.2.5 | CLOSED WITH LIMITATIONS |
| WP01-F10 | A04 event-delivery latency cannot be established without verified clock synchronization | HIGH | Validate time synchronization before making quantitative latency claims | OPEN |
| WP01-F11 | Normal-versus-abnormal detection thresholds have not been validated | HIGH | Define and test measurable differentiation criteria without assuming malicious intent | OPEN |
| WP01-F12 | Telemetry security and access protections remain incompletely verified | HIGH | Conduct authorized configuration and access-control verification | OPEN |

### 4.2.1 WP01-F02 — M3 Screenshot Inspection Results

All six retained M3 screenshots were independently visually inspected during WP-01.

| Screenshot | Verified observation | Assessment |
|---|---|---|
| M3-01 | TELEMETRY-1 rsyslog service active and listening on TCP/UDP port 514 | PASS |
| M3-02 | SERVER-1 routine and controlled Syslog messages visible in its collector log | PASS |
| M3-03 | EDGE-R1 routine and controlled messages visible in the collector log | PASS WITH LIMITATION |
| M3-04 | Separate SERVER-1 and EDGE-R1 source-specific log records visible | PASS WITH LIMITATION |
| M3-05 | Post-reboot-labelled verification messages present for both sources | PASS WITH LIMITATION |
| M3-06 | Internal ICMP, external ICMP, and HTTP connectivity tests successful | PASS |

Limitations: The screenshots do not independently authenticate sender identity, establish synchronized clocks, prove actual reboot execution or uninterrupted telemetry continuity, or demonstrate sustained network availability. EDGE-R1 messages display `_gateway` rather than the explicit source IP in the log entries. These limitations remain relevant to subsequent M6 work packages.

**Finding disposition:** CLOSED WITH LIMITATIONS. All six screenshots were inspected and their supported claims assessed; the remaining research dependencies are not considered resolved by this inspection.

### 4.2.2 WP01-F05 — Capture-Drop Verification and Measurement Limitations

**Scope:** Five M4 N02 HTTP baseline PCAP files and five M5 A01 HTTP connection-frequency PCAPNG files were independently inspected using Wireshark `capinfos`.

**Verified observations:**

- All five M4 N02 baseline captures contain 10 packets and 1,328 captured data bytes per trial, for 50 packets across the baseline trials.
- All five M4 N02 captures report one capture interface and zero interface statistics entries.
- All five M5 A01 captures likewise report zero interface statistics entries. The previously verified A01 HTTP packet and transaction counts remain supported by packet-level inspection.
- The absence of interface statistics does not establish that packet drops occurred, nor does it independently establish that zero drops occurred.

**Claim qualification:** The original A01 results report states that no capture drops were reported in retained Wireshark statistics and records zero kernel capture drops for M4 N02. These statements are retained as historical reported observations, not independently verified zero-drop measurements. The saved captures do not provide sufficient capture-drop metadata to substantiate them. No packet-loss rate or capture completeness percentage is inferred.

**Required measurement procedure for future controlled trials:**

1. Record the capture tool, version, capture interface, filter, start and stop times, and expected traffic-generation count.
2. Preserve contemporaneous capture-tool output reporting packets captured, packets received by the capture filter where available, and packets dropped by the kernel where available. Explicitly record when a counter is unavailable.
3. Record relevant interface or operating-system drop/error counters before and after each trial, distinguishing these from capture-tool drops and intentional firewall DROP counters.
4. Preserve capture files, measurement logs, trial identifiers, timestamps, and SHA-256 fingerprints together.
5. Cross-check application transaction counts against observed packet traces and independently retained sender/receiver records where available. Do not equate observed application success with proof of zero capture loss.
6. Verify measurement availability and clock consistency before using drop counts, rates, or timing metrics in research conclusions.

**Finding disposition:** CLOSED WITH LIMITATIONS. The historical capture-drop claims have been qualified in the audit report and RTM, and a measurement procedure has been defined for future trials. Actual capture-drop counts for the completed trials remain unverified because the retained captures contain no capture-interface statistics entries. This disposition closes the documentation corrective action; it does not establish historical capture completeness or prove zero packet drops.


### 4.2.3 WP01-F04 — Timestamp Discrepancy Remediation and Verification

**Scope:** Investigation of source-versus-collector timestamp discrepancies affecting EDGE-R1 and TELEMETRY-1.

**Verified observations:**

- EDGE-R1 initially exhibited an NTP-reported clock offset of approximately 21,372 seconds.
- TELEMETRY-1 initially lacked functional DNS resolution and verified NTP synchronization.
- Corrective actions restored NTP synchronization on both devices.
- Two controlled syslog events demonstrated matching source and stored timestamps at one-second precision.
- An independent collector-side packet capture confirmed close timestamp agreement for a third test event.
- The third event was also verified in centralized syslog storage.

**Evidence reference:** [RC002-M6-WP01-F04-Timestamp-Remediation.md](RC002-M6-WP01-F04-Timestamp-Remediation.md)

**Residual limitations:** Historical timestamps remain unverified. Precise event-delivery latency, millisecond-level clock skew, and long-term synchronization stability have not been established. Original console transcripts and packet-capture files were not independently archived.

**Finding disposition:** CLOSED WITH LIMITATIONS. The identified clock synchronization deficiencies were corrected and timestamp consistency was verified at the tested precision. The separate WP01-F10 latency finding remains OPEN.


### 4.2.4 WP01-F08 — A03 Quantitative Comparator and Recovery Verification

**Corrective-action scope:** Establish comparable permitted/denied TCP/22 observations and verify post-removal reachability in the existing laboratory. Do not reconstruct historical M4/A03 measurements or conflate the separate reverse-direction service-availability supplement with this network-path experiment.

**Verification:** Protocol frozen in `474eeec`; NORMAL `a6fbcb2`, DENIED `76e24ea`, and RECOVERY `4d9032f` were reported pushed to origin/main. Fifteen primary captures and original device evidence corroborate 75 primary attempts, 50 successes, 25 timeouts, and the per-trial packet/counter results in Section 3.5. The original A03 trial summary was reviewed per row; all six shared quantitative measures match the F08 DENIED rows. Exact rule/counter, packet-level, and source-side observations support the targeted denial rather than attributing every timeout to a firewall.

**Evidence integrity:** Available bytes were independently rechecked: 19 unique PCAPNG originals (15 primary, two DENIED deviations and two preflight); nine archives and all 79 internal original-evidence checksums. The capture sizes/hashes and archive hashes are listed in the [consolidated evidence manifest](RC002-WP01-F08-A03-Comparator/F08-Evidence-Manifest.md). The operator's capture/hash and archive transfer outputs support their local retention; PCAPNG files are ignored by Git and require a separately retained backup. Archive integrity does not establish completeness or pre-fingerprint custody. The supplied A03 CSV checksum is `fe9377346f7f7230fc681a4eef1a7605b8f436754b4d8eef00b2c2a24b50a25b`; confirm the repository copy before final commit (line-ending conversion may change the byte hash without changing CSV data).

**Controlled restoration:** After D05, exact rule removal at 22:57:01 UTC on 2026-12-31 returned exit 0. FORWARD ACCEPT, routing, NAT and IPv4 forwarding were recorded; independent SERVER-1 TCP/22 and ICMP readiness succeeded at 22:57:34 UTC. P01–P03 succeeded before the later interruption; P04 was repeated and P05 succeeded after post-restart readiness. Final firewall state was checked. These sampled checks are not a measurement of continuous availability or a precise time-to-recovery.

**Deviations and residual limitations:**
- NORMAL N01 recorded 2/3 external ICMP replies; the separate recheck had 3/3. Preserve original outcome and unknown cause.
- Original D01 had an absent DROP rule and five successful TCP/22 attempts, so it was invalid as a rule-on measurement. The cause of the disappearance is unestablished.
- Original D02 had five timeouts with matching rule-on counters, but external ICMP initially failed, its original controls log was overwritten by the recheck, and HTTP was missing. The recheck succeeded; rule removal/readiness/reinstallation interrupted the intended continuous DENIED phase.
- Original P04 had five timeouts after an extended precheck-to-attempt interval. Mandatory controls, original PCAPNG, collector and final firewall evidence were incomplete/unavailable; actual rule state at the attempt time and cause remain unestablished. A GNS3 project restart was reported, and subsequent readiness and repeated P04 succeeded. P04 and P05 accepted trials had elevated external ICMP RTT despite full reply counts; P04 replies were out of order.
- The three extra execution blocks (15 attempts) are retained separately, not counted toward the 75 primary attempts. Label-based sensitivity: 25/30 successes among all recovery-labeled attempt blocks; 30/30 timeouts among recorded rule-confirmed denied blocks including interrupted D02. Invalid D01 is not a failed active rule. These are descriptive sensitivity results, not a redefinition of the frozen primary sample.
- Extended manual precheck/collector-verification intervals, different observation spans, reversed order of external ICMP and HTTP relative to the enumerated checkpoints, background traffic, unverified capture completeness, cross-source timestamp differences, fixed condition order, and restart confounding limit inference. No time-to-recovery, throughput, one-way latency, uninterrupted service, or universal firewall/detection claim follows.

**H2 — Behavioral Differentiation:** The exact hypothesis in [Hypotheses and Variables](../05-Experimental-Methodology/RC002-Hypotheses-and-Variables.md), Section 4, predicts measurable differences between selected telemetry measurements in controlled abnormal and defined normal periods. The F08 denied-versus-normal packet features and outcomes support this selected M-04 comparison within the tested path. The formal broader H2 assessment remains bounded; no validated detection threshold, error-rate estimate, or automated anomaly detection follows. F11 remains OPEN. H3 and M-05 broader operational preservation are not fully established by the sampled controls.

**Protocol Section 17 reconciliation:** Criteria 1–8 are supported within the explicitly stated availability and design limitations; criterion 9 is addressed by this evidence-audit revision, the linked RTM revision, and the scoped H2 evidence update. The dated phase and comparator reports' earlier pending status is a historical snapshot; this later reconciliation provides the disposition upon approved commit. The RTM retains all overall requirement statuses and refines the selected integrity criterion, rather than asserting project-wide satisfaction.

**Closure decision:** CLOSED WITH LIMITATIONS, effective upon operator acceptance of the documented deviations, verification of the local evidence/reference checks, and commit of the reconciliation. No remaining F09–F12 corrective action is closed by this decision.

### 4.2.5 WP01-F09 — A04 Historical Evidence Reconciliation

**Scope:** Original M5 A04 trials T01–T05 (9–11 October 2026). Review of the incomplete frozen scenario protocol, master M5 methodology, trial summary, original result report and all 31 supplied A04 screenshots. No new A04 trial was executed.

**Recovered evidence:** On 2 January 2027, the operator extracted historical A04 trial-marker lines from TELEMETRY-1's original source-specific log (`/var/log/remote/192.168.20.10/syslog.log`). The operator verified 100 lines, 100 unique identifiers, 20 in every trial and exact comparison with the expected marker set (exit 0). Independent reconstruction of the transferred Base64 archive matched the operator's SHA-256 reference. Both embedded file checksums were independently reverified, and the 100 records were programmatically checked for the expected source field, tag and exact T01–T05/E01–E20 identifier set. All five first/last recorded collector timestamp pairs agree with the historical CSV.

| Metric | Original A04 summary | Recovered collector extract |
|---|---:|---:|
| Intended markers | 100 | 100 expected identifiers |
| Received records | 100 | 100 |
| Unique identifiers | 100 | 100 |
| Missing identifiers | 0 | 0 |
| Duplicate identifiers | 0 | 0 |
| Per-trial completeness | 20/20 in every trial | 20/20 in every trial |

**Evidence integrity:** The [recovered archive](../../datasets/M6-WP01-F09/F09-A04-Collector-Evidence.tar.gz) contains the filtered historical collector extract, dated verification log and internal checksum manifest. Archive SHA-256: `29e6e22cdc6fe69ba86aa18b5ec6a5b87d2976dea1d775996a72ca19a73d8e7b`; collector extract SHA-256: `ca3f1df1cabf2ac9ac2f171e351788c89e934adedc91e62da902705f54ecc264`. These hashes establish byte consistency for the recovered copies, not independent authentication of historical syslog senders or custody before hashing. The operator confirmed the destination filename; final repository-copy checksum verification is required before committing the approved closure. The detailed inventory, constituent hashes and trial reconciliation appear in the [F09 A04 Evidence Reconciliation](RC002-WP01-F09-A04-Reconciliation/F09-A04-Evidence-Reconciliation.md) report.

**Retained limitations and exceptions:**

- T01: original generation/operational-check screenshots unavailable; reported pretrial external ICMP loss 33%, post-trial 0%. Historical operational classification PASS_WITH_EXCEPTION retained.
- T02: numeric total not clearly visible in the original count screenshot. Recovered historical records independently establish exactly 20 distinct identifiers; the original screenshot itself remains unchanged.
- T03: reported elevated pretrial external RTT; no attribution to the generated markers.
- T04: earlier pretrial internal connectivity failures are reported without separate supporting screenshots in the reviewed set; degraded external ping (33% loss, mean RTT 3210.547 ms) and subsequent external recovery independently visible. Cause unknown; historical PASS_WITH_EXCEPTION retained.
- T05: generation duration 22 s rather than 20 s; elevated external RTT and no demonstrated causal relationship to the burst.
- Dedicated A04 frozen protocol ends prematurely in Section 3; master M5 protocol provides broad methodological context, but the detailed trial procedure was reconstructed retrospectively. No missing frozen text or unavailable contemporaneous evidence was fabricated.
- HTTP evidence shows SERVER-1 checking its own HTTP service; internal ICMP provides separate interzone reachability evidence. Sampled pre/post observations do not establish continuous availability, cross-zone HTTP access, or absence of performance impact.
- Recorded collector timestamps are not independently verified receipt times; the review does not establish source/collector synchronization, precise delivery latency, automated classification, a quantified baseline-to-burst frequency difference or sustained high-volume capacity. Source labels are not cryptographic attribution.

**Closure decision:** CLOSED WITH LIMITATIONS, operator approval recorded on 2027-01-02, effective upon verification of the local archive SHA-256 and commit of the reconciliation and linked RTM update. The original A04 trial summary, results, screenshots and frozen protocol are retained unchanged. The dated F09 review report's proposed-disposition wording is a pre-approval snapshot; this register records the approved conditional disposition. No additional A04 trial is necessary solely to reconcile the original evidence. F10, F11 and F12 remain OPEN. No requirement or hypothesis is upgraded by this disposition.

### 4.3 Closed Finding — WP01-F01

The five A01 packet captures were recovered from their previous M4 N03 location and copied into the intended M5 A01 directory.

The copied files were checked against previously recorded SHA-256 fingerprints, and all five comparisons passed.

The captures were committed as `46f2183` and pushed successfully to GitHub.

The original copies were retained.

**Closure basis:** Correct destination confirmed, five SHA-256 comparisons passed, local Git commit created, and remote push confirmed.

**Residual limitation:** Historical integrity before the first recorded fingerprints remains unproven.

### 4.4 Open Findings and Research Dependencies

The remaining open findings after approved F09 closure are WP01-F10 (A04 delivery latency), WP01-F11 (differentiation thresholds), and WP01-F12 (telemetry security and access protection). They require a combination of evidence inspection, controlled measurements, operational verification, and explicit documentation of unresolved limitations.

Their planned treatment is:

- **WP-01 — Evidence Audit and Integrity:** Review retained evidence, identify unsupported claims, and document unresolved gaps.
- **WP-02 — Operational Regression Baseline:** Address operational recovery and regression-verification gaps.
- **WP-03 — Time Synchronization and Event Correlation:** Investigate timestamp discrepancies and establish defensible correlation measurements.
- **WP-04 — Telemetry Coverage and Controlled Source Expansion:** Address coverage gaps if justified by the requirements review and available resources.
- **WP-05 — Normal-versus-Abnormal Event Differentiation:** Establish measurable comparator conditions and evaluate differentiation criteria.
- **WP-06 — Telemetry Security and Access Protection:** Verify authorized telemetry access and relevant protection controls.

Assignment to a work package is a proposed treatment, not evidence that a finding has been resolved.

### 4.5 Closure Criteria

A corrective-action finding may be closed only when:

1. The corrective action has been performed.
2. Supporting evidence is retained and identifiable.
3. The evidence supports the stated result without exceeding its measurement limitations.
4. Any remaining exceptions are explicitly documented.
5. Relevant requirements-traceability entries are updated where necessary.

Findings that cannot be resolved within M6 must remain open or be formally classified as accepted limitations with justification.

---

## 5. WP-01 Audit Summary and Next Actions

### 5.1 Audit Summary

The M6 WP-01 audit reviewed retained evidence from milestones M3, M4, and M5 to assess evidence availability, consistency, integrity, and research limitations.

The audit confirmed that:

- M3 centralized telemetry screenshots and supporting evidence references are retained.
- M4 baseline measurements and supporting experimental datasets are available.
- M5 A01–A04 result reports and trial-summary records are available.
- Five A01 packet captures were independently inspected at packet level.
- The five A01 captures were recovered into the correct M5 directory and passed SHA-256 copy-integrity verification.
- The recovered A01 captures were preserved in Git commit `46f2183` and pushed successfully to GitHub.
- F09 independently corroborates all 100 intended historical A04 event identifiers, while retaining the original trial exceptions and unavailable supporting documentation.
- Several measurement, operational, timestamp-correlation, and evidence-completeness limitations remain unresolved.

These observations support continued research execution but do not establish complete satisfaction of all RC-002 requirements.

### 5.2 Corrective-Action Status

| Classification | Number of Findings |
|---|---:|
| CLOSED | 1 |
| CLOSED WITH LIMITATIONS | 8 |
| OPEN | 3 |
| TOTAL | 12 |

WP01-F01 is closed following recovery, SHA-256 verification, Git preservation, and successful publication of the five A01 packet captures.

WP01-F02 is closed with limitations following independent visual inspection of all six M3 screenshots. The screenshots support their respective operational and telemetry observations, subject to documented evidentiary limitations.

WP01-F05 is closed with limitations after the capture-drop claims were qualified in the audit report and RTM, and a capture-quality measurement procedure was documented for future trials. Historical capture-drop counts remain unverified because the ten inspected M4 N02 and M5 A01 captures contain no retained capture-interface statistics entries.

WP01-F03, F04, F06 and F07 are closed with limitations as recorded in the corrective-action register. WP01-F08 closure was recorded in commit `cb7cba1` (Section 4.2.4). WP01-F09 is closed with limitations subject to the approved checksum/commit gate (Section 4.2.5). Summary counts for the approved revision are reconciled against all 12 register rows: one CLOSED, eight CLOSED WITH LIMITATIONS, and three OPEN. Nine of twelve findings (75%) will be administratively dispositioned upon the approved commit; WP-01 as a whole is not complete.

The remaining three findings (F10–F12) require additional verification, controlled experimentation, documentation, or formal acceptance of limitations. Administrative closure of selected findings with limitations does not resolve their underlying historical evidence gaps.

### 5.3 Research Implications

The audit provides a stronger evidence foundation for RC-002 by distinguishing experimentally supported observations from unverified assumptions.

The principal research implications are:

1. **Evidence preservation:** Retained artifacts should be organized, fingerprinted, and referenced consistently.
2. **Measurement validity:** Claims about capture drops, event latency, and detection effectiveness require appropriate supporting measurements.
3. **Temporal correlation:** Cross-source event timing should not be treated as reliable until clock and timestamp interpretation are verified.
4. **Experimental comparability:** Normal and controlled-abnormal conditions require clearly defined, measurable comparison criteria.
5. **Operational resilience:** Security-control experiments should include evidence of service restoration and post-test regression checks.
6. **Requirements traceability:** The RTM should distinguish verified requirements from partial results and unresolved limitations.

### 5.4 Recommended Next Actions

The next WP-01 activities are:

- F10: validate time synchronization and measurement feasibility before making A04 event-delivery latency claims.
- F11: define and test measurable differentiation criteria and thresholds; candidate feature differences observed in F08 are not a validation of classification performance.
- F12: conduct authorized telemetry security and access-control verification.
- Continue evidence-reference, integrity and traceability checks; preserve unresolved evidence gaps without converting them into unsupported PASS claims.
- Update the corrective-action register as verification progresses.

After the remaining WP-01 checks, proceed with the selected M6 work packages according to their documented dependencies.

### 5.5 Audit Status

**WP-01 STATUS: IN PROGRESS**

The initial evidence inventory, consistency review, A01 capture recovery, and corrective-action register have been documented.

Final WP-01 closure remains dependent on F10–F12 after the F09 checksum/commit gate, outstanding evidence/reference verification and requirements-traceability review. F08 addresses its scoped comparator corrective action; F09 addresses historical A04 evidence reconciliation only.

No unresolved finding should be represented as closed solely because this report has been prepared.