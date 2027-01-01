# RC002-M6-WP01-F08 — Consolidated Experimental Results

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability\
**Milestone:** M6 — Research Execution; WP01 — Evidence Audit and Integrity\
**Finding:** WP01-F08 (original M5-A03 comparator)\
**Analysis date:** 2027-01-01 (UTC)\
**Status:** Evidence synthesis complete; formal finding closure pending evidence-audit and requirements-traceability reconciliation.

## 1. Scope and frozen protocol

The [approved comparator protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md) was frozen in commit `474eeec` on 2026-12-31. Official execution spans 2026-12-31 to 2027-01-01 UTC. The objective is a directly comparable quantitative TCP/22 baseline, denied condition and restored condition, addressing the gap identified in the original M5-A03 evidence audit.

The source is SERVER-1 (192.168.20.10); the destination is TELEMETRY-1 (192.168.30.10); enforcement is at EDGE-R1 FORWARD; the designated packet observation point is EDGE-R1 eth1 to SERVER-SW1 Ethernet0 (operator-reported; packet endpoints are consistent). Each complete trial uses five netcat zero-I/O attempts, a 3-second timeout and a 2-second interval. DENIED uses the exact scoped TCP/22 DROP rule from the protocol. No deliberate SSH service stop is part of this experiment. Operational checkpoint probes are separate from the five attempts.

| Phase | Evidence report | Git checkpoint |
|---|---|---|
| Readiness | [Preflight](F08-Preflight-Readiness.md) | `474eeec` |
| NORMAL | [Baseline results](F08-NORMAL-Baseline-Results.md) | `a6fbcb2` |
| DENIED | [Denied results](F08-DENIED-Results.md) | `76e24ea` |
| RECOVERY | [Recovery results](F08-RECOVERY-Results.md) | `4d9032f` |

The operator's Git output confirms these commits were pushed to origin/main. The [trial summary](../../../datasets/M6-WP01-F08/F08-Trial-Summary.csv) has 15 primary rows, five in each condition. The original A03 and supplementary reverse-direction SSH service-availability experiments remain separate.

## 2. Primary trial results

| Trial | Condition | Attempts | Success | Timeout | Other failure | Initial SYN | SYN retrans. | SYN-ACK | DROP packets | DROP IP bytes | Captured frames | Captured frame bytes | Span (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| F08-N01 | NORMAL | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 68 | 5467 | 49.557692 |
| F08-N02 | NORMAL | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 68 | 5421 | 95.885679 |
| F08-N03 | NORMAL | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 69 | 5487 | 45.741522 |
| F08-N04 | NORMAL | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 72 | 5858 | 41.042954 |
| F08-N05 | NORMAL | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 70 | 5601 | 63.070293 |
| F08-D01 | DENIED | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 10 | 600 | 52 | 4235 | 679.182168 |
| F08-D02 | DENIED | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 10 | 600 | 51 | 4121 | 307.384379 |
| F08-D03 | DENIED | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 10 | 600 | 48 | 3891 | 134.362702 |
| F08-D04 | DENIED | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 10 | 600 | 47 | 3825 | 200.005872 |
| F08-D05 | DENIED | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 10 | 600 | 48 | 3969 | 117.847405 |
| F08-P01 | RECOVERY | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 77 | 5973 | 256.745411 |
| F08-P02 | RECOVERY | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 75 | 5889 | 160.204109 |
| F08-P03 | RECOVERY | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 82 | 6343 | 1399.226713 |
| F08-P04 | RECOVERY | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 83 | 6437 | 384.923333 |
| F08-P05 | RECOVERY | 5 | 5 | 0 | 0 | 5 | 0 | 5 | NA | NA | 85 | 6519 | 497.122050 |

## 3. Condition-level descriptive comparison

| Outcome | NORMAL | DENIED | RECOVERY |
|---|---:|---:|---:|
| Complete primary trials | 5 | 5 | 5 |
| TCP/22 attempts | 25 | 25 | 25 |
| Successful | 25 (100%) | 0 (0%) | 25 (100%) |
| Timed out | 0 (0%) | 25 (100%) | 0 (0%) |
| Other failure | 0 | 0 | 0 |
| Initial SYNs | 25 | 25 | 25 |
| Observed SYN retransmissions | 0 | 25 | 0 |
| Matching SYN-ACKs | 25 | 0 | 25 |
| Completed handshakes | 25 | 0 | 25 |
| Matching DROP packets | NA | 50 | NA |
| Matching DROP IP bytes | NA | 3000 | NA |
| Captured frames | 347 | 246 | 402 |
| Captured frame bytes | 27834 | 20041 | 31161 |
| Internal ICMP replies | 15/15 | 15/15 | 15/15 |
| TCP/514 reachability | 5/5 | 5/5 | 5/5 |
| UDP/514 exact collector receipt | 5/5 | 5/5 | 5/5 |
| HTTP 200 | 5/5 | 5/5 | 5/5 |
| First/primary external ICMP replies | 14/15 | 15/15 | 15/15 |
| Operational-preservation PASS | 4/5 | 5/5 | 5/5 |

Primary total: 15 trials, 75 attempts, 50 successful, 25 timed out, 75 initial SYNs, 25 observed SYN retransmissions, 50 completed handshakes, 995 captured frames, 79036 captured frame bytes. Internal ICMP 45/45; external ICMP 44/45; one original external loss checkpoint, 14/15 trials with PASS, 15/15 trials with TCP/514, collector receipt and HTTP 200. No other failures in the primary connection records.

Success proportion changes by -100 percentage points from NORMAL to DENIED and +100 percentage points from DENIED to RECOVERY. The two permitted-state samples have the same observed success proportion (0 percentage-point difference; not a statistical equivalence claim). All individual trials show the same within-condition TCP/22 outcome. Each denied trial's five distinct attempts generated ten observed SYN packets (five original and five retransmitted) with no SYN-ACK. The exact DROP rule recorded ten packets and 600 IP bytes after the attempts and after controls; summed across separately reset counters, 50 packets and 3000 IP bytes. This is not 50 distinct denied connections. Layer-3 counters are not Ethernet frame-byte counts. NA represents an absent experimental rule, not a measured zero. TCP handshake success does not prove authenticated SSH.

### Packet-volume and duration descriptors

| Condition | Frames (min / median / max) | Frame bytes (min / median / max) | Capture span seconds (min / median / max) |
|---|---|---|---|
| NORMAL | 68 / 69 / 72 | 5421 / 5487 / 5858 | 41.043 / 49.558 / 95.886 |
| DENIED | 47 / 48 / 52 | 3825 / 3969 / 4235 | 117.847 / 200.006 / 679.182 |
| RECOVERY | 75 / 82 / 85 | 5889 / 6343 / 6519 | 160.204 / 384.923 / 1399.227 |

Capture span is first-to-last frame timestamp, not connection latency, throughput, downtime or time-to-recovery. Windows varied substantially due to manual pauses, control traffic and background CRON traffic. Comparisons of total captured frames/bytes are descriptive only. The capture audit found no recorded frame shorter than its reported original length; completeness and capture-drop statistics are not independently established. Cross-source clocks differ by seconds; exact synchronization and one-way latency are not known.

## 4. Operational exceptions and additional executions

| Evidence | Primary outcome / additional outcome | Interpretation and disposition |
|---|---|---|
| F08-N01 | Primary TCP/22 5/5; external ICMP 2/3 | Retain EXCEPTION in primary row. Separate 3/3 recheck does not replace it; cause unknown. |
| F08-D01-INVALID-01 | Additional 5/5 successful | DROP absent at recorded attempt checkpoints. Invalid intervention state; excluded from DENIED primary sample, original preserved. |
| F08-D02-EXCEPTION-01 | Additional 5/5 timeout; 10 DROP packets/600 IP bytes | Initial external ICMP 0/3, recheck 3/3; HTTP checkpoint missing and original control log overwritten. Raw capture and recheck preserved. Exclusion based on incomplete procedure, not unfavorable external result. Rule temporarily removed for readiness and reinstalled before valid repeat. |
| F08-D03 | Primary 5/5 timeout | Approx. 42-minute precheck-to-attempt gap; matching source/capture/counters establish sampled denial, not continuous rule state. |
| F08-P03 | Primary 5/5 success | Approx. 21-minute manual collector-verification interval; not telemetry-delivery delay. |
| F08-P04-EXCEPTION-01 | Additional 5/5 timeout | Original precheck about 45 minutes before attempts; controls file empty, no collector or final firewall checkpoint, original capture not located. Rule state at attempt time and failure cause unestablished. GNS3 restart reported; readiness verified before repeat. |
| F08-P04 | Primary 5/5 success | Repeat after restart; external 3/3 replies but mean RTT 1043.859 ms and out-of-order replies. |
| F08-P05 | Primary 5/5 success | External 3/3 replies but mean RTT 511.118 ms. |

The rule was originally observed installed but absent during initial D01; reason unknown. The approved once-installed continuous DENIED plan was interrupted, with reinstatement for repeats. Recorded checkpoints support the scoped active-rule condition in the five accepted denied trials; no claim of continuous DENIED state is made. Source checks performed external ICMP before the receiver-side HTTP HEAD verification, rather than the enumeration order in section 13.1; the required controls were retained in each complete trial, before capture termination. All exceptions are reported rather than repaired by replacing their original data.

Additional experimental attempts: 15 (five successful in invalid D01, five timeouts in interrupted D02, five timeouts in incomplete original P04). The primary 75 plus these 15 = 90 observed experimental attempts, not counting readiness probes. If the incomplete recovery block is included in a descriptive label-based sensitivity count, 25/30 recovery-labeled attempts succeeded (83.3%); the mechanism of the extra five failures is unestablished. Among recorded rule-confirmed denied blocks including the interrupted D02, 30/30 timed out; invalid D01 must not be treated as actual rule-on denial. These sensitivity counts do not redefine the frozen sample.

## 5. Rollback and final state

The exact experimental rule was removed on 2026-12-31 at 22:57:01 UTC (exit 0); baseline FORWARD ACCEPT, routing, NAT and IPv4 forwarding were recorded. At 22:57:34 a separate SERVER-1 readiness probe returned TCP/22 success and full internal/external ICMP replies. The first three complete RECOVERY trials succeeded before the subsequent P04 interruption/restart; after the restart, independent readiness and two further complete RECOVERY trials succeeded. Final P05 firewall state on 2027-01-01 at 10:45:36 UTC showed no explicit FORWARD rules, preserved routing/NAT and IPv4 forwarding enabled.

These are discrete restoration observations, not uninterrupted availability or an exact time-to-recovery measurement.

## 6. Disposition

The quantitative primary experimental dataset is complete and directly supports differentiation between the permitted and narrowly denied network-path conditions at observed checkpoints. Refer to [comparator analysis](F08-Comparator-Analysis.md) for original A03 comparison, bounded H2 assessment and the acceptance-criteria status. Refer to [evidence manifest](F08-Evidence-Manifest.md) for retained original bytes, hashes, provenance and unavailable evidence. Formal WP01-F08 remains OPEN until the evidence audit and requirements traceability matrix are reconciled and the operator reviews closure.
