# RC002-M6-WP01-F08 - RECOVERY Comparator Results and Deviation Record

**Project:** Project Aegis - RC-002 Enterprise Network Security Observability

**Execution date:** 2027-01-01 (UTC)

**Scope:** Official WP01-F08 A03 controlled-access comparator, RECOVERY condition, including the interrupted P04 execution and post-restart readiness.

**Status:** Five complete RECOVERY trials executed and packet-audited; final firewall checkpoint verified. The primary 15-trial experimental dataset is complete. WP01-F08 remains OPEN pending the final quantitative comparison, original A03 evidence review and requirements traceability reconciliation.

**Protocol:** [Approved comparator protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md), frozen in commit `474eeec`. Previous phases: [NORMAL baseline](F08-NORMAL-Baseline-Results.md) (commit `a6fbcb2`) and [DENIED results](F08-DENIED-Results.md) (commit `76e24ea`).

## 1. Method and intervention state

The experimental rule blocking TCP/22 from SERVER-1 (192.168.20.10) to TELEMETRY-1 (192.168.30.10) was removed at 22:57:01 UTC on 2026-12-31, with successful removal and a separate readiness check documented in the DENIED evidence archive. RECOVERY was measured using the restored baseline state, not by stopping or restarting the target SSH service for each trial.

Each primary trial uses five zero-I/O TCP/22 netcat connection attempts, a three-second connection timeout and two seconds between consecutive attempts. Source control traffic comprises three internal ICMP probes, one TCP/514 probe, a uniquely named UDP/514 marker and three external ICMP probes. TELEMETRY-1 independently verifies the exact marker and issues an HTTP HEAD request to SERVER-1. Routing, NAT, IPv4 forwarding and FORWARD rule state are recorded. The capture observation point is EDGE-R1 eth1 to SERVER-SW1 Ethernet0, consistent with the preceding phases.

Before and after each complete RECOVERY trial, the recorded FORWARD policy was ACCEPT with no explicit FORWARD rules, the WAN MASQUERADE rule remained present and IPv4 forwarding was enabled. Firewall DROP counters are therefore not applicable (NA), rather than being measured as zero.

## 2. Primary RECOVERY results

| Trial | Source attempt interval (UTC) | Attempts | Success | Timeout | Other failure | Initial SYN | SYN retransmission | SYN-ACK | Final ACK |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| F08-P01 | 00:04:07-00:04:15 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-P02 | 00:13:03-00:13:12 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-P03 | 00:21:46-00:21:54 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-P04 | 10:23:40-10:23:48 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-P05 | 10:40:40-10:40:48 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| **Total** | | **25** | **25** | **0** | **0** | **25** | **0** | **25** | **25** |

The source logs record `NC_EXIT=0` for every primary attempt. Independent PCAPNG/Ethernet/IPv4/TCP parsing confirms five matching three-way handshakes per capture and a server SSH banner in each connection. No matching SYN retransmissions were observed. These are TCP connection and banner observations, not authenticated SSH sessions or application workload validation.

The primary RECOVERY success proportion is 25/25 (100%). The additional incomplete P04 execution is explicitly retained and addressed below; its five timeouts are not silently removed or represented as successful observations.

## 3. Operational preservation at recorded checkpoints

| Trial | Internal ICMP | Internal mean RTT (ms) | TCP/514 | UDP/514 receipt | HTTP | External ICMP | External mean RTT (ms) | Preservation |
|---|---|---:|---|---|---:|---|---:|---|
| F08-P01 | 3/3 | 6.946 | PASS | PASS | 200 | 3/3 | 73.004 | PASS |
| F08-P02 | 3/3 | 7.084 | PASS | PASS | 200 | 3/3 | 124.425 | PASS |
| F08-P03 | 3/3 | 3.515 | PASS | PASS | 200 | 3/3 | 37.623 | PASS |
| F08-P04 | 3/3 | 2.729 | PASS | PASS | 200 | 3/3 | 1043.859 | PASS; latency anomaly |
| F08-P05 | 3/3 | 2.911 | PASS | PASS | 200 | 3/3 | 511.118 | PASS; elevated latency |
| **Total** | **15/15** | | **5/5** | **5/5** | **5/5** | **15/15** | | **5/5 at checkpoints** |

Each valid capture corroborates the corresponding internal/external ICMP request-reply pairs, TCP/514 handshake, UDP marker and HTTP HEAD/200 response. Collector logs independently record the exact trial markers:

| Trial | Marker |
|---|---|
| F08-P01 | `RC002-F08-P01-UDP514-20270101T000555Z` |
| F08-P02 | `RC002-F08-P02-UDP514-20270101T001418Z` |
| F08-P03 | `RC002-F08-P03-UDP514-20270101T002231Z` |
| F08-P04 | `RC002-F08-P04-UDP514-20270101T102513Z` |
| F08-P05 | `RC002-F08-P05-UDP514-20270101T104153Z` |

The preserved routes and default gateways were consistent with baseline: SERVER-1 via 192.168.20.1, TELEMETRY-1 via 192.168.30.1, EDGE-R1 WAN via 192.168.42.1 on eth3 (with MASQUERADE), and the three internal connected subnets. PASS denotes checkpoint reachability and configuration preservation under the defined controls, not uninterrupted service, guaranteed latency, performance equivalence or a service-level objective.

### External latency observations

P04 and P05 exhibit elevated external ICMP round-trip times despite 3/3 successful replies. P04 replies arrived in sequence order 1, 0, 2. The recorded source RTTs are corroborated by same-capture request/reply timestamps at the observation link:

| Trial | Sequence | Source RTT (ms) | Packet-derived RTT (ms) |
|---|---:|---:|---:|
| P04 | 0 | 1980.339 | 1976.743 |
| P04 | 1 | 976.106 | 975.085 |
| P04 | 2 | 175.132 | 174.028 |
| P05 | 0 | 481.567 | 480.347 |
| P05 | 1 | 751.663 | 750.960 |
| P05 | 2 | 300.126 | 299.237 |

No external ICMP packet loss was observed in either accepted trial. The latency observations are retained without replacing affected measurements. Their causes have not been established; the external path, lab execution and a project restart are potential uncontrolled influences. The observed difference cannot be attributed to the experimental firewall rule, which was absent at the recorded checkpoints.

## 4. Packet capture audit and timing limitations

| Trial | Captured packets | Captured frame bytes | Capture timestamp span (s) | PCAPNG file size (bytes) |
|---|---:|---:|---:|---:|
| F08-P01 | 77 | 5973 | 256.745411 | 8944 |
| F08-P02 | 75 | 5889 | 160.204109 | 8792 |
| F08-P03 | 82 | 6343 | 1399.226713 | 9476 |
| F08-P04 | 83 | 6437 | 384.923333 | 9608 |
| F08-P05 | 85 | 6519 | 497.122050 | 9756 |
| **Total** | **402** | **31161** | Not pooled | **46576** |

All five original PCAPNG file sizes and SHA-256 hashes matched the Windows capture manifest. No recorded frames had a captured length shorter than the reported original length. This does not independently prove no capture drops or uninterrupted observation. Capture duration is the timestamp span between the first and last recorded frames, not connection latency, firewall restoration time or duration of continuous service.

Background CRON telemetry was observed in P02-P05 and was kept separate from the exact experimental marker. In P03, the source marker time is 00:22:31 UTC and the collector verification command was recorded at 00:43:34 UTC, a manual verification interval of approximately 21 minutes. This accounts for the extended capture timestamp span alongside other traffic and pauses; it does not establish UDP delivery latency.

Cross-source timestamp discrepancies persist. For example, P01's marker embeds 00:05:55 UTC and the packet is timestamped 00:05:51.624215 UTC; P05's marker embeds 10:41:53 UTC and its UDP packet is timestamped 10:41:48.322671 UTC. The exact clock offset and synchronization accuracy were not independently measured. Trial correlation uses endpoint pair, TCP sequence/port observations and unique markers; captures are not retimed. Cross-host timestamps must not be interpreted as one-way latency or exact time-to-recovery.

## 5. Interrupted original P04 and restart disposition

The original P04 firewall precheck at 00:48:12 UTC showed the experimental rule absent and the baseline configuration intact. The attempt block occurred at 01:32:58-01:33:21 UTC, about 45 minutes after that checkpoint began. All five source TCP/22 attempts timed out with `NC_EXIT=1`. The original controls log is zero bytes, no original collector log or final firewall checkpoint was recorded, and no original P04 PCAPNG was found in the designated RECOVERY dataset folder. No packet-level corroboration, control availability or firewall state at the attempt times can therefore be asserted from this evidence.

The operator reported restarting the GNS3 project. The exact time and cause of the interruption were not independently established. At 09:48-09:49 UTC subsequent checks confirmed the expected addressing, routing and restored FORWARD/NAT configuration and the TCP/22 and TCP/514/UDP/514 listeners on TELEMETRY-1. The original P04 source logs and the original firewall precheck were preserved in `F08-P04-EXCEPTION-01/` on their respective hosts before new logs were generated.

Post-restart readiness was independently recorded in `Pre-P04-Repeat/`:

- EDGE-R1 configuration checkpoint at 09:57:03 UTC, including interfaces, FORWARD, NAT, routes and IPv4 forwarding.
- SERVER-1 readiness at 10:16:59 UTC: internal ICMP 3/3 (mean 2.605 ms), TCP/22 exit 0, TCP/514 exit 0, external ICMP 3/3 (mean 120.198 ms), preserved routes.
- Exact marker `RC002-F08-PRE-P04-REPEAT-UDP514-20270101T101701Z` recorded in the collector log at 10:19:13 UTC with HTTP 200 and preserved routing.

The readiness probe is not a primary trial attempt. The subsequent P04 repeat used a new directory and capture after a fresh firewall precheck at 10:21:29 UTC, as documented in Sections 2-4.

**Disposition:** The original P04 is an incomplete protocol execution because of missing mandatory control and final-state evidence and the subsequent restart. Its exclusion from the fixed 15-trial primary comparator is not based on the unfavorable outcome. All five observed timeouts remain substantive evidence of a laboratory interruption or reachability failure with unestablished cause; they preclude a claim of uninterrupted recovery. Including that extra attempt block gives 25 successes out of 30 observed RECOVERY-labeled experimental attempts (83.3%); this descriptive sensitivity count mixes complete and incomplete executions and is not the primary comparator success rate. The restart also limits inference that the restored state alone caused all later successful connections.

## 6. Final laboratory checkpoint

At 10:45:36 UTC on 2027-01-01, the final P05 firewall log confirms FORWARD ACCEPT with no explicit rules, preserved routing and NAT, and IPv4 forwarding enabled. No experimental DROP rule was reintroduced during the primary RECOVERY procedure. This records the final sampled configuration; it is not a continuous-state assertion across the interrupted P04 interval or project restart. The original DENIED restoration at 22:57:01 UTC on 2026-12-31 and its separate successful readiness checkpoint remain part of the DENIED phase evidence.

## 7. Evidence inventory and integrity

- [Consolidated primary trial summary](../../../datasets/M6-WP01-F08/F08-Trial-Summary.csv)
- [RECOVERY capture manifest](../../../datasets/M6-WP01-F08/F08-RECOVERY-Capture-Manifest.csv)
- All five original captures are retained locally in `datasets/M6-WP01-F08/RECOVERY/` under the existing PCAPNG ignore policy; capture hashes alone are not remote copies of the data.

| Raw archive | Valid evidence files | Exception files | Readiness files | Size (bytes) | SHA-256 |
|---|---:|---:|---:|---:|---|
| [SERVER-1](../../../datasets/M6-WP01-F08/RECOVERY/F08-RECOVERY-SERVER1-Raw-Logs.tar.gz) | 10 | 2 | 1 | 2079 | `e24ca70461d95ed80aae86b9a1eb6d0546bd56d1b2185e49d2be6e83f8b87876` |
| [EDGE-R1](../../../datasets/M6-WP01-F08/RECOVERY/F08-RECOVERY-EDGER1-Raw-Logs.tar.gz) | 5 | 1 | 1 | 1534 | `421650730eb223cff4df961e67cb3d774f6d8cacbeb4cf25db555221b8a320d1` |
| [TELEMETRY-1](../../../datasets/M6-WP01-F08/RECOVERY/F08-RECOVERY-TELEMETRY1-Raw-Logs.tar.gz) | 5 | 0 | 1 | 1194 | `c6fd55fca1d83dadeeabae85a3bc12a2e3d5c068e01382c47c43df8a34910019` |
| **Total** | **20** | **3** | **3** | **4807** | |

All 26 original evidence files, including the empty original P04 controls log, were individually verified against their internal SHA-256 manifests. Each archive additionally contains its manifest, for a total of 29 archive entries across the three archives. All three outer checksums also matched after transfer to the Windows repository. The corrupted terminal display seen during some pasted outputs was not treated as file corruption; the reconstructed archives were validated using actual bytes and internal manifests.

## 8. Phase disposition

The five primary RECOVERY trials show 25 successful TCP/22 connections, corroborated by 25 handshakes and no observed matching SYN retransmissions. The other services and connectivity checks passed at the sampled checkpoints with the documented external latency anomalies. Combined with the NORMAL and DENIED phases, this completes 15 primary trials and 75 planned primary attempts. The two additional DENIED executions and incomplete RECOVERY P04 execution remain preserved separately.

The final comparative report must address both the primary results and deviations, the restart, manual timing differences, service-versus-path intervention distinction, original A03 comparability and the limits of sampled observations. No final H2 conclusion or formal WP01-F08 closure is claimed in this phase report.
