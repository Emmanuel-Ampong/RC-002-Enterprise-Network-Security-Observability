# RC002-M6-WP01-F08 - NORMAL Baseline Results

**Project:** Project Aegis - RC-002 Enterprise Network Security Observability

**Date of execution:** 2026-12-31 (UTC)

**Scope:** Official WP01-F08 A03 controlled-access comparator; NORMAL condition only.

**Status:** Five NORMAL trials executed and available evidence audited. TCP/22 baseline established (25/25 successful attempts). One operational-control exception retained. Official WP01-F08 remains OPEN; DENIED and RECOVERY trials and the final comparative analysis are pending.

**Protocol:** [Approved A03 comparator protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md), frozen in commit `474eeec` before official trial execution. See also [laboratory preflight](F08-Preflight-Readiness.md).

## 1. Method and experimental condition

SERVER-1 (192.168.20.10) initiated five zero-I/O TCP/22 connection attempts to TELEMETRY-1 (192.168.30.10) per trial, using BusyBox netcat with a three-second connection timeout and a two-second interval between consecutive attempts. Five trials (F08-N01 through F08-N05) were conducted. The resulting 25 attempts constitute the NORMAL comparator baseline, not the reverse-direction supplementary SSH service-availability experiment (WP01-F08-SUPP).

The designated packet observation point was the EDGE-R1 eth1 to SERVER-SW1 Ethernet0 link, as identified by the operator. One original PCAPNG capture was retained per trial. The approved operational checkpoints were conducted separately from the five TCP/22 attempts. The firewall rule under investigation was absent; FORWARD was ACCEPT with no explicit rules in the recorded firewall snapshots. Routing and the existing eth3 MASQUERADE configuration were retained.

## 2. Primary TCP/22 outcomes

| Trial | SERVER-1 log interval (UTC) | Attempts | Successful | Timed out | Other failures | Initial SYNs | Observed SYN retransmissions | SYN-ACKs | Matched final ACKs |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| F08-N01 | 15:17:53-15:18:01 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-N02 | 15:31:20-15:31:28 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-N03 | 15:52:34-15:52:42 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-N04 | 16:00:04-16:00:12 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| F08-N05 | 16:08:06-16:08:14 | 5 | 5 | 0 | 0 | 5 | 0 | 5 | 5 |
| **Total** | | **25** | **25** | **0** | **0** | **25** | **0** | **25** | **25** |

All 25 source attempts returned `NC_EXIT=0`. Packet evidence independently corroborates five complete TCP handshakes per trial, with the initial SYN, reverse SYN-ACK and matching final ACK identified by direction, client port and sequence/acknowledgement numbers. The observed TCP/22 connection success rate is 100% (25/25) within this sample. This is a transport-layer reachability result, not proof of successful SSH authentication.

Firewall DROP packet and byte counters are recorded as NA for NORMAL because the experimental DROP rule was absent, not as measured zero counters.

## 3. Operational preservation checkpoints

| Trial | Internal ICMP replies | Internal mean RTT (ms) | TCP/514 | UDP/514 marker received | HTTP HEAD status | External ICMP replies | External mean RTT (ms) | Operational preservation |
|---|---|---:|---|---|---:|---|---:|---|
| F08-N01 | 3/3 | 2.365 | PASS | PASS | 200 | 2/3 | 37.900 | EXCEPTION |
| F08-N02 | 3/3 | 3.053 | PASS | PASS | 200 | 3/3 | 93.962 | PASS |
| F08-N03 | 3/3 | 2.711 | PASS | PASS | 200 | 3/3 | 51.383 | PASS |
| F08-N04 | 3/3 | 2.673 | PASS | PASS | 200 | 3/3 | 247.828 | PASS |
| F08-N05 | 3/3 | 2.908 | PASS | PASS | 200 | 3/3 | 62.977 | PASS |
| **Total** | **15/15** | | **5/5** | **5/5** | **5/5 HTTP 200** | **14/15** | | **4 PASS; 1 EXCEPTION** |

The internal ICMP, TCP/514 and UDP/514 checks ran from SERVER-1 to TELEMETRY-1. HTTP HEAD requests ran from TELEMETRY-1 to SERVER-1. External ICMP probes ran from SERVER-1 to 1.1.1.1. Reported mean RTTs are taken from the source ping logs and cover received replies only.

All five unique UDP/514 markers appear in the source controls logs, corresponding packet captures and collector logs:

| Trial | Marker |
|---|---|
| F08-N01 | `RC002-F08-N01-UDP514-20261231T151814Z` |
| F08-N02 | `RC002-F08-N02-UDP514-20261231T153237Z` |
| F08-N03 | `RC002-F08-N03-UDP514-20261231T155258Z` |
| F08-N04 | `RC002-F08-N04-UDP514-20261231T160022Z` |
| F08-N05 | `RC002-F08-N05-UDP514-20261231T160831Z` |

All five EDGE-R1 firewall logs show the default route via 192.168.42.1 on eth3, the three directly connected internal networks, FORWARD ACCEPT without explicit rules and POSTROUTING MASQUERADE on eth3. SERVER-1 and TELEMETRY-1 retained their respective default gateways of 192.168.20.1 and 192.168.30.1.

### 3.1 N01 external ICMP exception

The original F08-N01 external ICMP control recorded two replies out of three requests (33% loss as displayed by ping). The capture independently contains three corresponding echo requests and two matching replies. The original NORMAL summary therefore retains `External_ICMP=2/3` and `Operational_Preservation=EXCEPTION`.

A separately recorded recheck at 15:29:05 UTC returned 3/3 replies, 0% loss and mean RTT 275.944 ms. The recheck is retained in the SERVER-1 archive and is not substituted for the original control, added to the original trial capture, or included in the 14/15 primary external ICMP result. The precise cause of the missed reply was not determined. No experimental DROP rule was present during the NORMAL checkpoint; this observation does not establish a firewall-induced denial.

## 4. Packet capture audit

| Trial | Captured packets | Captured frame bytes | Capture duration (s) | PCAPNG size (bytes) |
|---|---:|---:|---:|---:|
| F08-N01 | 68 | 5467 | 49.557692 | 8140 |
| F08-N02 | 68 | 5421 | 95.885679 | 8092 |
| F08-N03 | 69 | 5487 | 45.741522 | 8192 |
| F08-N04 | 72 | 5858 | 41.042954 | 8664 |
| F08-N05 | 70 | 5601 | 63.070293 | 8340 |
| **Total** | **347** | **27834** | Not pooled | **41428** |

The original uploaded captures were parsed locally using a PCAPNG/Ethernet/IPv4 decoder. Initial SYNs are grouped by client port and sequence number within the fixed TCP/22 endpoint pair; duplicate SYNs in that group are counted as observed retransmissions. Reverse SYN-ACKs and final ACKs were correlated using TCP sequence and acknowledgement numbers. None of the 347 captured packets had a captured length below its reported original frame length. Capture completeness and capture drops were not independently established.

Capture totals include unrelated or control traffic, including background CRON telemetry in N04. Captured frame bytes exclude PCAPNG container overhead. Capture duration is the timestamp span from earliest to latest captured frame, not TCP connection latency. Because capture windows are not identical across trials, raw duration and total traffic volume should not be treated as direct measures of application performance or denial effectiveness.

## 5. Evidence inventory and integrity

The [trial summary CSV](../../../datasets/M6-WP01-F08/F08-Trial-Summary.csv) contains the five NORMAL rows. The [NORMAL capture manifest](../../../datasets/M6-WP01-F08/F08-NORMAL-Capture-Manifest.csv) records the original PCAPNG filenames, file sizes and SHA-256 hashes. The manifest hashes match the independently inspected uploaded captures. Original PCAPNG files are retained locally under `datasets/M6-WP01-F08/NORMAL/`; the repository's existing PCAPNG ignore policy is respected. Git-tracked documentation and manifests do not constitute a remote copy of these captures.

| Evidence | Original log count | Archive size (bytes) | Archive SHA-256 |
|---|---:|---:|---|
| [EDGE-R1 raw logs](../../../datasets/M6-WP01-F08/NORMAL/F08-NORMAL-EDGER1-Raw-Logs.tar.gz) | 5 | 697 | `881089847199f1a43fad0c87a7f7beaa109a78351e887f6dd9da88cfa13de469` |
| [SERVER-1 raw logs](../../../datasets/M6-WP01-F08/NORMAL/F08-NORMAL-SERVER1-Raw-Logs.tar.gz) | 11 | 1793 | `f81f3c891e58384d7d5f50b4e27225f865cbd6f21bf806efe303bdbb9f559a8a` |
| [TELEMETRY-1 raw logs](../../../datasets/M6-WP01-F08/NORMAL/F08-NORMAL-TELEMETRY1-Raw-Logs.tar.gz) | 5 | 1021 | `3a32502e4954ff856db7ae495ab580ad204a39bb23c3e276c4bd1a45142c6075` |
| **Total** | **21** | **3511** | |

The archives each contain an internal SHA-256 manifest in addition to the original logs. All 21 log hashes were independently verified after Base64 transfer and the three archive hashes were confirmed again by the operator using Windows CertUtil after copying into the local repository. SERVER-1's archive includes five TCP/22 logs, five controls logs and the N01 recheck; the other two archives each contain five logs.

## 6. Timing and interpretation limitations

Capture timestamps and console/application timestamps differ across sources. For example, N01's UDP marker embeds 15:18:14 UTC while the matching captured UDP frame is timestamped 15:18:11.141344 UTC. N05's marker contains 16:08:31 UTC, its collector log shows 16:08:32 UTC and its matching captured UDP frame is timestamped 16:08:28.587861 UTC. These differences are consistent with possible timebase offsets and differing timestamp resolution; their exact cause and offset were not independently measured. Raw timestamps remain unchanged. Use event identifiers, endpoints and TCP sequence correlation rather than deriving cross-host latency from these timestamps.

The five-trial baseline is a controlled laboratory sample. Operational checks demonstrate observations at discrete checkpoints, not continuous availability. The external ICMP exception illustrates that control traffic may experience variability without an experimental firewall rule.

## 7. Phase disposition and next gate

The NORMAL phase establishes a verified TCP/22 baseline of 25/25 successful attempts, supported by five raw captures and original device logs. Operational preservation is reported separately with the recorded N01 exception retained.

Before introducing the experimental DROP rule, commit the NORMAL evidence checkpoint, reverify the current firewall and routing baseline and follow the frozen protocol's exact rule insertion, counter measurement and rollback procedures. Record the five DENIED trials and five RECOVERY trials separately. No final H2 behavioral differentiation conclusion or WP01-F08 closure is claimed by this baseline report.
