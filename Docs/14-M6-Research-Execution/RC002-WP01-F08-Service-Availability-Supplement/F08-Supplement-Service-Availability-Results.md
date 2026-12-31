# M6 / WP01-F08-SUPP — SSH Service Availability (Supplementary Experiment)

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability
**Experimental execution:** 29 November–30 December 2026 (UTC)
**Status:** Supplementary experiment and available evidence audit complete, with documented partial packet capture coverage. **Official WP01-F08 remains OPEN.**

**Protocol deviation and disposition:** This experiment was executed using an active service-availability design that differed from the original A03 controlled-access comparator protocol dated 2026-11-24 (`Docs/14-M6-Research-Execution/RC002-WP01-F08-A03-Comparator-Protocol.md`). This report supersedes the earlier draft classification of these data as F08 completion. The data and raw evidence are preserved unchanged under a proposed supplementary identifier, WP01-F08-SUPP. No official protocol measurements are inferred or retroactively substituted.

## 1. Protocol comparison and objective

| Design parameter | Original WP01-F08 protocol | Supplement actually executed |
|---|---|---|
| Source | SERVER-1 (192.168.20.10) | TELEMETRY-1 (192.168.30.10) |
| Target | TELEMETRY-1 (192.168.30.10), TCP/22 | SERVER-1 (192.168.20.10), TCP/22 |
| Controlled condition | FORWARD-chain firewall DROP | Dropbear service shutdown |
| Fault-condition evidence | Timeout, packet evidence and matching firewall counters | Nonzero netcat exit; connection refusal at fault-isolation checkpoint |
| Delay between attempts | 2 seconds between attempts | 1-second sleep after attempts |
| Capture plan | One packet capture per trial | Complete capture coverage not verified |
| Operational controls | ICMP, TCP/514, UDP/514 receipt, HTTP, external ICMP, routing/NAT | ICMP and HTTP at fault-isolation checkpoint |
| Acceptance | Network-policy comparator and evidence-integrity audit | Descriptive service-availability comparison |

The original A03 and its planned comparator are not replaced by this work. Firewall counters, SYN/retransmission metrics and other uncollected measurements are not assigned zero values.

Evaluate whether active TCP connection probes from TELEMETRY-1 distinguish the normal availability, controlled shutdown and subsequent restoration of the SSH listener on SERVER-1, while the server and another application service remain reachable during the injected fault.

## 2. Experimental environment

| Component | Configuration |
|---|---|
| Probe source | TELEMETRY-1 (192.168.30.10) |
| Target | SERVER-1 (192.168.20.10) |
| Service | Dropbear SSH, TCP/22 |
| Independent application control | lighttpd HTTP, TCP/80 |
| Host reachability control | ICMP echo |
| Probe | `nc -z -w 3 192.168.20.10 22` |
| Conditions | NORMAL, FAULT, RECOVERY |
| Replication | Five trials per condition; five attempts per trial |
| Sampling | One-second sleep following each connection attempt; timestamp recorded before probe |
| Dataset | F08-Supplement-Service-Availability.csv |

A successful probe is a zero exit status from netcat; a failed probe is a nonzero exit status. This measures TCP connection availability, not SSH authentication or application-layer session functionality.

## 3. Method

1. With Dropbear running, execute five normal-condition trials.
2. Verify the service state and listener using the SERVER-1 console.
3. Introduce a controlled service fault with `rc-service dropbear stop`, then confirm that the service is stopped and TCP/22 is no longer listening.
4. Verify fault isolation from TELEMETRY-1 using ICMP, HTTP and a verbose TCP/22 probe.
5. With the SSH service stopped, execute five fault-condition trials.
6. Restore the service via `rc-service dropbear start`, then verify that the listener has returned.
7. Execute five recovery-condition trials from TELEMETRY-1.
8. Consolidate the raw records into a CSV containing UTC timestamp, condition, trial, attempt number and result. Verify total records and unique condition/trial/attempt keys.

## 4. Observations and results

### Service state and isolation controls

| Observation | Result |
|---|---|
| Pre-fault service verification (30 Dec 2026, 16:03:35 UTC) | Dropbear started; 192.168.20.10:22 listening; PID 1649 |
| Fault verification (30 Dec 2026, 16:07:42 UTC) | Dropbear stopped; no TCP/22 listener |
| ICMP during fault | 3/3 replies, 0% packet loss, mean RTT 2.627 ms |
| HTTP during fault | HTTP/1.1 200 OK |
| SSH probe during fault isolation | Connection refused |
| Restoration verification (30 Dec 2026, 17:26:48 UTC) | Dropbear started; 192.168.20.10:22 listening; PID 1867 |

Times above are verification timestamps recorded in the supplied console evidence, not precise transition instants.

### Connectivity trial results

| Condition | T01 | T02 | T03 | T04 | T05 | Successes | Failures | Observed availability |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| NORMAL | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 | 25 | 0 | 100% |
| FAULT | 0/5 | 0/5 | 0/5 | 0/5 | 0/5 | 0 | 25 | 0% |
| RECOVERY | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 | 25 | 0 | 100% |

Trial cells report successful TCP connections out of attempts. All 75 outcomes agree with the expected state of their respective condition; this is not an estimate of production uptime or detector accuracy.

| Condition | First recorded probe (UTC) | Last recorded probe (UTC) |
|---|---|---|
| NORMAL | 2026-11-29 19:43:43 | 2026-12-30 16:00:19 |
| FAULT | 2026-12-30 17:10:29 | 2026-12-30 17:24:14 |
| RECOVERY | 2026-12-30 17:28:33 | 2026-12-30 17:39:56 |

## 5. Analysis

The controlled removal of the SSH listener reduced observed TCP/22 availability by 100 percentage points (100% to 0%), with all fault-condition probes unsuccessful. At the fault-isolation checkpoint, ICMP and HTTP remained available while TCP/22 returned connection refused; coupled with the stopped service and absent listener, this supports the attribution of the observed fault to an isolated SSH service outage rather than a complete network or host outage.

After Dropbear restarted, TCP/22 availability returned to 100% for the observed recovery samples. These results demonstrate that active service-specific checks can provide operationally useful evidence of service availability transitions in an enterprise testbed. Such checks can complement passive telemetry and be used to develop detection logic in later research components.

## 6. Limitations and next steps

- Successful TCP connections establish listener reachability only; SSH authentication, command execution and authorization were not tested.
- The 75 samples are repeated probes within three deliberately selected conditions, not 75 independent induced incidents. The service was shut down and restored once. Results should not be generalized to a population of outages.
- The normal baseline was collected on three dates. Time gaps and possible environmental changes limit direct comparability.
- ICMP and HTTP were checked at the isolation checkpoint; their continuous availability across the full duration of the fault was not measured.
- Probes were manually initiated with gaps between trials. The exact downtime, detection latency and recovery time cannot be established from these records. Timestamped service verification and first successful recovery probes are distinct observations; cross-host clock synchronization was not independently verified.
- Automated alerts, passive telemetry correlation and detection false-positive/false-negative rates were not evaluated.
- The original logs and screenshots are now archived. See [packet capture audit](F08-SUPP-Packet-Capture-Audit.md) for ten trial-associated handshakes, one distinct preflight connection, the T02 timestamp discrepancy and missing capture coverage for the other 65 attempts; the official WP01-F08 comparator remains open. Future experiments could repeat independent shutdown/recovery cycles and collect continuous time-aligned telemetry.

## 7. Disposition and evidence

The original raw files retain the labels used at execution (F08-NORMAL-Txx, F08-FAULT-Txx and F08-RECOVERY-Txx). These labels are historical identifiers, not proof of protocol compliance. Do not rename or overwrite the original A03 evidence or existing F08 packet captures. Keep the supplementary dataset separate from the planned firewall comparator.

- Fifteen original per-trial logs archived in datasets/M6-WP01-F08-SUPP/F08-SUPP-Raw-Logs.tar.gz, with individual SHA-256 checksums. Archive SHA-256: 3e5cff220cd1912636b8033c6568dcea233a4496d7899f2c173def0fbd622418. All 15 checksums verified, and the regenerated consolidated CSV matches the published dataset checksum exactly.
- F08-Supplement-Service-Availability.csv, copied from the reported consolidated data; 75 distinct observation keys.
- Console screenshots of service state, controlled fault, isolation checks, restoration, trial results and consolidated totals. Evidence directory: Images/M6-WP01-F08-SUPP/ (20 PNG screenshots and a SHA-256 manifest). NORMAL T01-T03 terminal screenshots remain unavailable; their recorded outcomes are preserved in the consolidated CSV.

Dataset SHA-256 (consolidated copy as supplied): `ba1c7ba2448fd1fbacabb6a63ddda6a72fd3ba230cb0bb2c68b363c671c23cd4`
