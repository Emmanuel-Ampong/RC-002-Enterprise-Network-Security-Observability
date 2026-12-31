# RC002-M6-WP01-F08 - DENIED Comparator Results and Deviation Record

**Project:** Project Aegis - RC-002 Enterprise Network Security Observability

**Date of execution:** 2026-12-31 (UTC)

**Scope:** Official WP01-F08 A03 controlled-access comparator; DENIED condition and post-DENIED firewall restoration.

**Status:** Five valid DENIED trials executed and audited. The experimental rule was removed and restoration verified. Two additional executions were excluded from the primary trial summary for the documented reasons below. Official WP01-F08 remains OPEN pending the RECOVERY trials, final comparative analysis and traceability reconciliation.

**Protocol:** [Approved comparator protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md), frozen in commit `474eeec`. The [NORMAL baseline](F08-NORMAL-Baseline-Results.md) was committed in `a6fbcb2` before DENIED execution.

## 1. Method and intervention

SERVER-1 (192.168.20.10) initiated five TCP/22 zero-I/O netcat connection attempts toward TELEMETRY-1 (192.168.30.10) per trial, with a three-second connection timeout and a two-second interval between consecutive attempts. The defined EDGE-R1 FORWARD chain intervention was:

```sh
iptables -I FORWARD 1 -s 192.168.20.10 -d 192.168.30.10 -p tcp --dport 22 -j DROP
```

The rule applied to the specified source, destination, protocol and destination port only. The rule was verified at position 1 and its counters reset before each valid trial. Routing and existing NAT were preserved, and the TCP/22 service itself was not deliberately stopped. One original capture per valid trial was retained at the operator-designated EDGE-R1 eth1 to SERVER-SW1 Ethernet0 observation point; operational control traffic is separate from the five TCP/22 attempts.

## 2. Primary results

| Trial | Source log interval UTC | Attempts | Success | Timeout | Other failure | Initial SYN | SYN retransmission | SYN-ACK | Final ACK | Drop packets | Drop IP bytes |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| F08-D01 | 19:18:46-19:19:09 | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 0 | 10 | 600 |
| F08-D02 | 21:28:01-21:28:24 | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 0 | 10 | 600 |
| F08-D03 | 22:31:40-22:32:03 | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 0 | 10 | 600 |
| F08-D04 | 22:40:33-22:40:56 | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 0 | 10 | 600 |
| F08-D05 | 22:49:54-22:50:17 | 5 | 0 | 5 | 0 | 5 | 5 | 0 | 0 | 10 | 600 |
| **Total** | | **25** | **0** | **25** | **0** | **25** | **25** | **0** | **0** | **50** | **3000** |

All 25 valid DENIED attempts reported "Operation timed out" and `NC_EXIT=1`. A local PCAPNG/Ethernet/IPv4 audit identified five initial TCP/22 SYNs and five duplicate SYNs per capture, grouped by the fixed endpoint pair, client port and TCP sequence number. No corresponding SYN-ACK or completed handshake was observed. Each of the ten matching TCP/22 SYN packets per capture carried 60 IP bytes, corroborating the 10-packet/600-byte DROP counter increment per trial.

The exact rule was present at all three recorded checkpoints in every valid trial, with zero initial counters, 10 packets/600 bytes after the five attempts, and the same counters after the operational controls. Counts are summed across five separately reset counters, not taken from a single cumulative firewall counter.

## 3. Operational preservation

| Trial | Internal ICMP | Internal mean RTT (ms) | TCP/514 | UDP/514 receipt | HTTP | External ICMP | External mean RTT (ms) | Preservation |
|---|---|---:|---|---|---:|---|---:|---|
| F08-D01 | 3/3 | 2.855 | PASS | PASS | 200 | 3/3 | 42.624 | PASS |
| F08-D02 | 3/3 | 2.769 | PASS | PASS | 200 | 3/3 | 126.044 | PASS |
| F08-D03 | 3/3 | 3.000 | PASS | PASS | 200 | 3/3 | 67.860 | PASS |
| F08-D04 | 3/3 | 2.644 | PASS | PASS | 200 | 3/3 | 70.833 | PASS |
| F08-D05 | 3/3 | 3.074 | PASS | PASS | 200 | 3/3 | 31.824 | PASS |
| **Total** | **15/15** | | **5/5** | **5/5** | **5/5** | **15/15** | | **5/5** |

These observations apply only to the five valid trial executions. They do not erase the two deviation executions. Mean RTTs are from the original source ping logs. Internal ICMP, TCP/514, UDP/514 and external ICMP originate at SERVER-1; HTTP HEAD originates at TELEMETRY-1 and targets SERVER-1. All five packet captures corroborate both ICMP checks, the TCP/514 handshake, the unique UDP marker and HTTP 200 response. The collector logs independently establish receipt of each exact marker:

| Trial | Unique marker |
|---|---|
| F08-D01 | `RC002-F08-D01-UDP514-20261231T192213Z` |
| F08-D02 | `RC002-F08-D02-UDP514-20261231T213155Z` |
| F08-D03 | `RC002-F08-D03-UDP514-20261231T223220Z` |
| F08-D04 | `RC002-F08-D04-UDP514-20261231T224114Z` |
| F08-D05 | `RC002-F08-D05-UDP514-20261231T225038Z` |

EDGE-R1 retained the three internal subnet routes and WAN route via 192.168.42.1 on eth3, plus the existing eth3 MASQUERADE rule. The host routes retained the respective default gateways 192.168.20.1 and 192.168.30.1.

## 4. Packet capture audit and cross-source timing

| Trial | Captured packets | Captured frame bytes | Capture timestamp span (s) | PCAPNG size (bytes) |
|---|---:|---:|---:|---:|
| F08-D01 | 52 | 4235 | 679.182168 | 6364 |
| F08-D02 | 51 | 4121 | 307.384379 | 6216 |
| F08-D03 | 48 | 3891 | 134.362702 | 5888 |
| F08-D04 | 47 | 3825 | 200.005872 | 5788 |
| F08-D05 | 48 | 3969 | 117.847405 | 5968 |
| **Total** | **246** | **20041** | Not pooled | **30224** |

No captured frame had a captured length below its reported original length. This does not independently establish capture completeness or absence of capture drops. Capture durations are spans between first and last recorded frames, not TCP latency. Manual pauses, unrelated background traffic and control traffic affect duration and total frame volume. Background CRON telemetry occurs in D01 and D02; it is separate from the exact trial markers. The D03 firewall precheck at 21:49:50 precedes the source attempt block at 22:31:40 by approximately 42 minutes. The rule and matching traffic and counters were corroborated by the later evidence, but continuous rule state between recorded checkpoints cannot be asserted.

Cross-source timestamp differences persist: the D01 marker embeds 19:22:13 UTC and its captured UDP packet is timestamped 19:22:10.329232 UTC; the D02 marker embeds 21:31:55 UTC and its captured UDP packet is timestamped 21:31:52.192715 UTC. Actual source timestamps are retained; correlation uses trial markers, directions and TCP sequence numbers. The exact timebase offset and synchronization accuracy were not independently measured. Do not interpret the differences as end-to-end delivery latency.

## 5. Protocol deviations and exception disposition

Two additional executions, comprising ten TCP/22 source attempts, are retained separately. The primary comparator comprises the five valid trials per condition; the additional attempts are not counted toward its planned 75 attempts. Exclusion reflects execution validity and completeness, not a desire to remove unfavorable outcomes. The following evidence remains relevant to limitations and sensitivity of the operational-preservation findings.

### 5.1 F08-D01-INVALID-01 - wrong intervention state

At 17:50:15 UTC the experimental rule had been observed in place. At the original D01 pre-attempt snapshot (19:04:03) it was absent, and it remained absent at the subsequent recorded checkpoints. The source log from 19:04:56 to 19:05:05 reports five successful connections. The capture contains five initial SYNs, five SYN-ACKs and five matching final ACKs. The cause of the rule's disappearance was not established.

The capture also contains two sets of controls and two separate UDP markers (19:05:31 and 19:06:18 UTC), both of which are present in the preserved collector log. The preserved source controls log represents the later set; an independent raw source controls log for the first set is not in the archive. The initial external ICMP set has three requests and no matching replies in the capture, whereas the later set has three requests and three replies. Do not treat the later observation as a replacement for the first. This execution is invalid as a DENIED comparator because the required experimental rule was absent. It is not evidence that an installed DROP rule failed.

The repeat used a fresh directory and capture, with explicit rule and counter verification before and after attempts, and exact marker correlation.

### 5.2 F08-D02-EXCEPTION-01 - interrupted operational checks

The original D02 attempt block (19:45:04-19:45:27 UTC) produced five TCP/22 timeouts. The recorded rule was present before and after the attempts, with a 10-packet/600-byte DROP counter increment; the packet audit independently matches five initial SYNs and five retransmissions with no SYN-ACK.

The original source controls output (19:45:44 UTC) recorded 3/3 internal replies, TCP/514 success and 0/3 external ICMP replies. A repeat of the controls block at 19:51:47 UTC produced 3/3 external replies (mean RTT 229.272 ms). The operator reported that the rule had not been removed during that recheck. The post-recheck snapshot at 20:48:35 still showed the exact rule and 10 packets/600 bytes. Both ICMP probe sets and both UDP markers (19:45:46 and 19:51:49 UTC) are independently present in the original continuous capture; the collector exception log confirms both markers. No HTTP test was observed in this capture. A temporary external connectivity loss is established, but its cause and the rule's continuous state between checkpoints were not independently determined.

The initial controls file was overwritten when the same logging block was repeated. Its visible console output and raw packet capture support the original result; the preserved source file is explicitly named `F08-D02-Controls-Recheck.log`. No reconstructed log is represented as original. The interruption, incomplete HTTP checkpoint and lost original controls file are the basis for excluding this execution from the primary comparator, not the external failure itself. The initial failure and subsequent successful recheck are retained here.

The experimental rule was subsequently removed for a readiness check. At 21:24:26 UTC, the separate `Pre-D02-Repeat/F08-D02-Readiness.log` records TCP/22 exit 0 and 3/3 internal and external ICMP replies. The rule was reinstalled for the valid D02 repeat. This documented intervention interruption separates the valid D01 and D02 executions; it does not represent an official RECOVERY trial or an uninterrupted DENIED phase.

### 5.3 Deviation capture inventory

| Capture | Packets | Captured frame bytes | Timestamp span (s) | File size (bytes) |
|---|---:|---:|---:|---:|
| F08-D01-INVALID-01.pcapng | 89 | 7106 | 121.199458 | 10488 |
| F08-D02-EXCEPTION-01.pcapng | 90 | 6983 | 3775.889283 | 10380 |

Both captures are retained under `datasets/M6-WP01-F08/DENIED/Exceptions/` locally, with a separate exception manifest. Neither is substituted for a valid trial capture.

## 6. Controlled firewall restoration

After D05, EDGE-R1 recorded the exact rule at position 1 with final counters of 10 packets and 600 bytes. At 22:57:01 UTC, the operator removed only that rule using the approved exact deletion command. The archived restoration log records `REMOVAL_EXIT=0`, FORWARD ACCEPT without explicit rules, the preserved NAT rule and routing table, and `net.ipv4.ip_forward = 1`. The pre-DENIED iptables-save backup confirms the baseline FORWARD policy and MASQUERADE configuration.

At 22:57:34 UTC, SERVER-1 recorded a successful TCP/22 connection (`TCP22_EXIT=0`), internal ICMP 3/3 (mean RTT 3.426 ms) and external ICMP 3/3 (mean RTT 31.728 ms). This verifies restoration at a discrete checkpoint. It is not included in the 25 official RECOVERY attempts and is not a measured time-to-recovery.

## 7. Evidence inventory and integrity

- [Consolidated trial summary](../../../datasets/M6-WP01-F08/F08-Trial-Summary.csv)
- [Valid DENIED capture manifest](../../../datasets/M6-WP01-F08/F08-DENIED-Capture-Manifest.csv)
- [DENIED exception capture manifest](../../../datasets/M6-WP01-F08/F08-DENIED-Exception-Capture-Manifest.csv)

All seven manifest hashes and lengths match the independently audited uploaded original PCAPNGs. The repository's existing PCAPNG ignore policy is respected; the original captures remain local and their manifests do not constitute remote copies of their bytes.

| Raw archive | Valid logs | Deviation files | Readiness/backup/restoration files | Archive size | SHA-256 |
|---|---:|---:|---:|---:|---|
| [SERVER-1](../../../datasets/M6-WP01-F08/DENIED/F08-DENIED-SERVER1-Raw-Logs.tar.gz) | 10 | 4 | 2 | 2536 | `8adc7dd2fa8bca8083b500dad6a3557fafaf41f8ab18b2d0f422a42c6adf8b12` |
| [TELEMETRY-1](../../../datasets/M6-WP01-F08/DENIED/F08-DENIED-TELEMETRY1-Raw-Logs.tar.gz) | 5 | 2 | 0 | 1327 | `5d57107f84f89a6e9a25497bd2b499b31dcee4ccc754a78350ddf89ba86ca83d` |
| [EDGE-R1](../../../datasets/M6-WP01-F08/DENIED/F08-DENIED-EDGER1-Raw-Logs.tar.gz) | 5 | 2 | 2 | 1969 | `3658be7386c0bb66f15c296faf69db97c3930d340680288341b6c353c73ff2cc` |
| **Total** | **20** | **8** | **4** | **5832** | |

Each archive contains an additional internal checksum manifest. All 32 available original evidence files (31 logs and one firewall backup) were individually verified against those manifests. The three archive hashes also matched after transfer to the operator's Windows repository. Directory paths within the archives distinguish accepted trials from deviation and readiness evidence.

## 8. Phase disposition

The five valid DENIED trials demonstrate 25/25 observed timeouts with exact aggregate traffic/counter agreement (50 SYN packets, 3000 IP bytes) and successful operational controls at the measured checkpoints. The NORMAL baseline demonstrated 25/25 successful TCP connections. The two additional executions and the NORMAL N01 external ICMP exception qualify this comparison: it describes controlled, sampled observations, not universal availability or an uninterrupted DENIED interval.

The firewall intervention has been removed and connectivity restoration established at a checkpoint. The approved RECOVERY trials, full comparative analysis, and WP01-F08 closure remain pending. No final H2 conclusion is claimed by this phase report.
