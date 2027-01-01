# RC002-M6-WP01-F08 — A03 Comparator Analysis and Closure Assessment

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability\
**Milestone:** M6 — Research Execution; WP01 — Evidence Audit and Integrity\
**Finding:** WP01-F08 (original M5-A03 comparator)\
**Analysis date:** 2027-01-01 (UTC)\
**Status:** Evidence synthesis complete; formal finding closure pending evidence-audit and requirements-traceability reconciliation.

## 1. Research question and sources

Does the specified TCP/22 path display distinguishable connection and packet behavior when permitted, denied by a scoped firewall DROP rule, and restored after removal? The frozen [protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md) identifies H2 — Behavioral Differentiation and expressly requires a new quantitative comparator, not retrospective alteration of M4 or M5 data.

Sources:
- [Original A03 trial-summary CSV](../../../datasets/M5-Controlled-Abnormal-Behavior/A03-Controlled-Denied-Access/A03-Trial-Summary.csv), supplied by the operator from the historical dataset; five original rows reviewed. SHA-256 of supplied file: `fe9377346f7f7230fc681a4eef1a7605b8f436754b4d8eef00b2c2a24b50a25b`. Historical measurements are taken as reported in that summary; the original A03 packet captures, source logs and rule snapshots were not independently re-audited in this synthesis.
- [New F08 consolidated results](F08-Results.md), [trial summary](../../../datasets/M6-WP01-F08/F08-Trial-Summary.csv), three phase reports and [evidence manifest](F08-Evidence-Manifest.md); the 15 primary captures and original archived device evidence were audited.
- The separate reverse-direction F08-SUPP experiment changes SSH service availability, rather than the forward network-path rule, and is not pooled here.

## 2. Original A03 to F08 DENIED: trial-level comparison

The comparison aligns five trial summaries by trial number for readability only. Trials are not statistical pairs or identical events.

| A03 trial | F08 trial | Attempts (A03 / F08) | Timeouts (A03 / F08) | Initial SYN (A03 / F08) | Retransmissions (A03 / F08) | DROP packets (A03 / F08) | DROP IP bytes (A03 / F08) |
|---|---|---|---|---|---|---|---|
| A03-T01 | F08-D01 | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 | 10 / 10 | 600 / 600 |
| A03-T02 | F08-D02 | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 | 10 / 10 | 600 / 600 |
| A03-T03 | F08-D03 | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 | 10 / 10 | 600 / 600 |
| A03-T04 | F08-D04 | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 | 10 / 10 | 600 / 600 |
| A03-T05 | F08-D05 | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 | 10 / 10 | 600 / 600 |

| **Total** | | **25 / 25** | **25 / 25** | **25 / 25** | **25 / 25** | **50 / 50** | **3000 / 3000** |

All six shared quantitative columns match in all five trial-number comparisons and in the aggregates. All A03 attempts are reported timed out, implying no successful attempts; the A03 CSV does not contain a separate success or other-failure column. Its SYN-ACK count, matched final ACKs, capture volume and capture spans are not available in the historical CSV; these remain NA, not inferred zero or copied from F08. Original A03 before/after connectivity restoration is described in the historical evidence reviewed by the frozen protocol, not a quantitative 25-attempt NORMAL or RECOVERY series.

| Primary measure | Original A03 | F08 NORMAL | F08 DENIED | F08 RECOVERY |
|---|---:|---:|---:|---:|
| Trials | 5 | 5 | 5 | 5 |
| Attempts | 25 | 25 | 25 | 25 |
| Successes | 0 (inferred from all attempts timing out) | 25 | 0 | 25 |
| Success proportion | 0% | 100% | 0% | 100% |
| Timeout proportion | 100% | 0% | 100% | 0% |
| Initial SYNs | 25 | 25 | 25 | 25 |
| Observed SYN retransmissions | 25 | 0 | 25 | 0 |
| Observed SYN-ACKs | NA | 25 | 0 | 25 |
| DROP packets | 50 | NA | 50 | NA |
| DROP IP bytes | 3000 | NA | 3000 | NA |
| Captured frames | NA | 347 | 246 | 402 |
| Captured frame bytes | NA | 27834 | 20041 | 31161 |

The original M4 baseline lacked a directly comparable TCP/22 series as documented by the approved protocol. The new F08 NORMAL and RECOVERY measurements supply that missing comparator without changing the historical baseline.

## 3. Operational preservation comparison

| Observed check | Original A03 | F08 DENIED |
|---|---|---|
| Internal ICMP trial checkpoints | 5/5 PASS (probe counts not supplied in historical CSV) | 5/5 PASS; 15/15 replies |
| TCP/514 trial reachability | 5/5 PASS | 5/5 PASS |
| UDP/514 collector receipt | 5/5 confirmed | 5/5 exact markers confirmed |
| HTTP status | 5/5 HTTP 200 | 5/5 HTTP 200 |
| External ICMP initial/primary replies | 13/15 (86.7%) | 15/15 (100%) |
| Operational preservation | 4 PASS; 1 PASS_WITH_EXCEPTION | 5 PASS |

Original A03-T01 recorded 1/3 external ICMP replies (CSV labels loss 66%; exact loss is 2/3, about 66.7%); repeat 3/3. A03-T04 reported average RTT 152.122 ms and maximum 262.432 ms. The original cause of T01 loss is unknown. F08 DENIED's five complete trials all passed sampled checks; the interrupted original D02 retained 0/3 external ICMP replies before a successful recheck, and the rule-absent D01 original capture also showed an unsuccessful external probe set before a successful set. Primary NORMAL N01 retained 2/3 replies, with a separate 3/3 recheck. Recovery P04 and P05 recorded high RTT despite full primary reply counts. Therefore the sample does not establish that F08 improved network availability relative to A03, that denial can never coexist with control failures, or that the historical loss was caused by the firewall rule.

## 4. Bounded H2 assessment

Within the tested RC-002 topology and endpoint pair, the complete primary trials exhibit 100% success in both permitted conditions and 100% timeout in the scoped denied condition. The packet-level distinguishing feature is observed initial SYN plus retransmitted SYN without matching SYN-ACK under the confirmed DROP rule, versus completed three-way handshakes without observed matching SYN retransmissions in NORMAL and RECOVERY. Firewall rule counters match the denied SYN traffic exactly, supporting policy-based denial rather than relying on timeout alone. The historical A03 shared quantitative counts reproduce exactly in the accepted F08 DENIED trials.

**Assessment:** the evidence supports the tested behavioral-differentiation component of H2, with the specified intervention, observation point, sampling boundaries and deviations. The exact formal H2 wording and broader acceptance requirements must be checked against the current research-hypothesis and traceability documents before any program-level hypothesis disposition.

The observed differences do not establish malicious intent, attack classification/detection, automated detection, a trained model, universal firewall behavior, security effectiveness outside the lab, continuous service availability or causal attribution for historical exceptions. A SYN retransmission/time-out alone is not a unique indicator of malicious behavior: loss, routing problems, service failure or other conditions can also cause it. Corroborating independent configuration/counter and packet evidence is essential.

## 5. Design deviations and interpretation limits

- Five sequential attempts per trial are not independent draws from a broad network population. Five trials per condition, single topology and fixed sequence (NORMAL then DENIED then RECOVERY), manual pauses, and environment restart constrain generalizability. This is a descriptive comparison, not a randomized experiment or formal significance/equivalence test.
- Section 9's once-installed continuous DENIED condition was interrupted. Initial D01 had an absent rule; D02 interruption required rule removal/readiness/reinstallation. Three verified rule snapshots and matching traffic/counters support each complete denied trial but no continuous state claim. D03's extended precheck interval further limits temporal certainty.
- Initial P04's five timeouts were retained with missing controls/packet evidence and uncertain cause. After a reported GNS3 restart, readiness was re-established before the repeated P04. The accepted 25/25 recovery result must be reported alongside the incomplete original 5/5 timeouts. The restarted segment is a confound; 15/15 successes in P01–P03 and separate post-rollback readiness were recorded before the restart. The restored policy alone cannot be asserted to explain all later successes.
- The original N01 external miss and D02 interrupted control failure are not overwritten by rechecks. All 15 extra TCP/22 attempts remain separate from the 75 primary attempts. Sensitivity: 30/30 timeouts in recorded rule-confirmed denied attempts including incomplete D02; 25/30 successes across all recovery-labeled attempt blocks including incomplete P04; D01's five successes do not constitute a failure of an active rule. See [consolidated results](F08-Results.md) and phase deviation reports for evidence and rationale.
- Capture window differences, background traffic, cross-source timestamp discrepancies, lack of independently verified capture-drop statistics, and no authenticated SSH transactions limit performance and complete-visibility claims. No missing historical metrics are filled by F08; no duration spans are treated as recovery time.
- The standardized controls were recorded after the connection attempts; the actual external ICMP/receiver HTTP order differs from the enumeration in protocol section 13.1. All specified checks were present in complete trials. This and the manual intervals are disclosed rather than silently modifying the frozen protocol.

## 6. Section 17 acceptance criteria

| Criterion | Evidence and qualification | Assessment |
|---|---|---|
| 1. Reproducible NORMAL TCP/22 comparator | 5 trials, 25/25 successful source attempts; 25 complete handshakes | Supported within sample |
| 2. DENIED source, packet and firewall evidence | 25/25 timeouts, 25 retransmissions, 50 DROP packets/3000 IP bytes; noted interrupted condition | Supported at verified trial checkpoints |
| 3. Independent post-rollback verification | Exact rule removal exit 0, discrete readiness success; 25/25 primary recovery handshakes; incomplete P04 and restart explicitly retained | Supported with deviation |
| 4. Comparable outcomes | Identical 5-attempt netcat procedure for 15 primary trials; original A03 CSV comparison | Supported |
| 5. Consistent qualified packet/counter interpretation | Separate attempt and packet counts, NA for absent rule, IP bytes vs frame bytes | Supported |
| 6. Operational preservation and exceptions documented | First tests retained, interrupted/incomplete trials, RTT anomalies, discrete checks | Supported with exceptions |
| 7. Evidence references and hashes | 19 retained unique original preflight/primary/exception captures; 9 verified archives and 79 internal evidence hashes; original P04 capture not located, no substitution | Supported for available evidence, declared gaps |
| 8. Measurement limitations disclosed | Timing, capture completeness, original A03 summary-only comparison, design/deviations | Supported |
| 9. Evidence audit and requirements traceability reconciled | Current audit, hypothesis and matrix documents still to be reviewed/updated | **PENDING** |

**Recommendation:** accept the quantitative comparator as technically complete with disclosed limitations, and proceed to reconciliation. Do not mark the high-priority finding formally CLOSED solely from this report. Final closure should explicitly record whether the documented deviations are acceptable for the frozen protocol's intended comparison and reflect the remaining evidence gaps. Keep the approved protocol and historical A03 files unchanged.

## 7. Closure actions

1. Retain this analysis, the consolidated results and the evidence manifest in the comparator documentation folder; review explicitly scoped Git changes.
2. Verify the original historical CSV hash against repository bytes and reconcile the current WP01 evidence-audit entry and exact H2 wording/requirements.
3. Update only relevant requirements traceability entries with links to the new comparator evidence and bounded results, retaining the pre-audit backup separately.
4. Record the operator's final acceptance of the documented departures, then commit the closure decision and evidence/traceability references. Do not force-add raw captures against the existing repository policy. The raw local data should also have a verified backup under operator control.
