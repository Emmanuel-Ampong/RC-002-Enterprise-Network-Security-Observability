# M6 / WP01-F08-SUPP — Packet Capture Evidence Audit

- **Project:** Project Aegis — RC-002 Enterprise Network Security Observability
- **Audit date:** 30 December 2026 (UTC)
- **Tool:** TShark / Wireshark 4.6.7
- **Disposition:** Existing supplementary captures inspected; partial packet-level coverage established. Official WP01-F08 firewall DROP comparator remains OPEN.

## 1. Scope and provenance

This audit examines existing captures associated with active TCP/22 service-availability probes from TELEMETRY-1 (192.168.30.10) to SERVER-1 (192.168.20.10). It does not evaluate the original A03 firewall DROP comparator, which has a different source, destination, fault-injection mechanism and capture plan.

Findings are based on the operator's reported local capinfos and TShark outputs, the archived original trial logs, and the previously verified consolidated CSV. The PCAPNG bytes were not independently transferred to the report preparer. Original capture filenames and repository paths must be preserved; no timestamps or captures have been modified.

## 2. Capture inventory and integrity

Existing capture directory: [datasets/M4-Normal-Baseline/N03-Internet-ICMP](../../../datasets/M4-Normal-Baseline/N03-Internet-ICMP/).

| Original capture | Packets | Duration (s) | First packet (UTC) | Last packet (UTC) | SHA-256 (reported by capinfos) |
|---|---:|---:|---|---|---|
| F08-PREFLIGHT-TCP22.pcapng | 15 | 5.072664 | 2026-11-29 19:39:37.278155 | 2026-11-29 19:39:42.350819 | `4a69d0c50d2e2275588eeb67eb0152adb67f5a02b90487a2c0d475ea5efac00c` |
| F08-NORMAL-T01.pcapng | 76 | 328.592728 | 2026-11-29 19:39:37.278155 | 2026-11-29 19:45:05.870883 | `be4ae5539748b6929410deab12fcc0e538cf143fec813446620aa9c2d1a5c5de` |
| F08-NORMAL-T02.pcapng | 65 | 171.676238 | 2026-12-08 23:30:07.053113 | 2026-12-08 23:32:58.729351 | `8652b86a58dc04716414e977a474d0b94f2f806776481fe52f7f22412cebfca1` |

Packet timestamps in the handshake extraction were reported using the explicit TShark field `frame.time_utc`. Capture-window endpoints are consistent with the reported capinfos output.

## 3. TCP connection verification

Matching client SYN, server SYN-ACK, and final client ACK packets were identified by direction, TCP port, per-capture TCP stream identifier and packet order. The final ACK extraction used relative sequence and acknowledgment values of 1, zero payload, and no SYN, FIN or RST flags.

| Capture | SYN | SYN-ACK | Final ACK | Complete handshake sequences | Trial-related handshakes |
|---|---:|---:|---:|---:|---:|
| PREFLIGHT | 1 | 1 | 1 | 1 | 0 |
| NORMAL T01 | 6 | 6 | 6 | 6 | 5 |
| NORMAL T02 | 5 | 5 | 5 | 5 | 5 |

The preflight connection is represented in both PREFLIGHT and NORMAL T01 captures: stream 0, client port 41710, frames 1–3, beginning at 2026-11-29T19:39:37.278155Z. These matching handshake records represent one observed connection, not two. No assertion is made that every packet in the preflight capture is duplicated.

After excluding the observed duplicate preflight handshake, the captures contain 11 distinct observed complete handshakes: one preflight and ten trial-associated connections.

### Per-stream evidence

Frame numbers are local to each capture. Streams are not globally unique across capture files.

| Capture | Association | Stream | Client port | SYN frame | SYN-ACK frame | Final ACK frame | SYN timestamp (UTC) |
|---|---|---:|---:|---:|---:|---:|---|
| PREFLIGHT | Preflight | 0 | 41710 | 1 | 2 | 3 | 2026-11-29 19:39:37.278155 |
| NORMAL T01 | Preflight overlap | 0 | 41710 | 1 | 2 | 3 | 2026-11-29 19:39:37.278155 |
| NORMAL T01 | T01 candidate 1 | 1 | 46764 | 16 | 17 | 18 | 2026-11-29 19:43:43.750063 |
| NORMAL T01 | T01 candidate 2 | 2 | 46772 | 27 | 28 | 29 | 2026-11-29 19:43:44.953666 |
| NORMAL T01 | T01 candidate 3 | 3 | 46782 | 38 | 39 | 40 | 2026-11-29 19:43:46.134521 |
| NORMAL T01 | T01 candidate 4 | 4 | 46798 | 49 | 50 | 51 | 2026-11-29 19:43:47.344315 |
| NORMAL T01 | T01 candidate 5 | 5 | 46814 | 60 | 61 | 62 | 2026-11-29 19:43:48.535372 |
| NORMAL T02 | T02 candidate 1 | 0 | 53716 | 10 | 11 | 12 | 2026-12-08 23:32:53.669483 |
| NORMAL T02 | T02 candidate 2 | 1 | 53726 | 21 | 22 | 23 | 2026-12-08 23:32:54.740310 |
| NORMAL T02 | T02 candidate 3 | 2 | 53728 | 32 | 33 | 34 | 2026-12-08 23:32:55.808795 |
| NORMAL T02 | T02 candidate 4 | 3 | 53744 | 42 | 43 | 44 | 2026-12-08 23:32:56.874310 |
| NORMAL T02 | T02 candidate 5 | 4 | 53756 | 53 | 54 | 55 | 2026-12-08 23:32:57.941523 |

Association of the five candidate connections in each normal capture with the five logged attempts is based on endpoint, order, counts, timing and, for T02, server syslog corroboration. Individual netcat log entries do not record the client ephemeral port or a unique cross-source event identifier.

## 4. Cross-source timestamp correlation

### NORMAL T01

The probe timestamps were recorded before the netcat invocation at whole-second precision. The five candidate SYNs occur in the same sequence close to the logged timestamps (differences from the displayed whole-second timestamp: +0.750, +0.954, +1.135, +0.344 and +0.535 s). These differences are not direct measurements of clock skew or network latency.

### NORMAL T02

| Ordered attempt | Probe log (UTC) | Captured SYN (UTC) | SYN minus displayed probe timestamp (s) | Embedded Dropbear child event time | Captured child syslog packet (UTC) |
|---|---|---|---:|---|---|
| 1 | 23:32:46 | 23:32:53.669483 | +7.669 | 23:32:47 | 23:32:53.684937 |
| 2 | 23:32:48 | 23:32:54.740310 | +6.740 | 23:32:48 | 23:32:54.752672 |
| 3 | 23:32:49 | 23:32:55.808795 | +6.809 | 23:32:49 | 23:32:55.823788 |
| 4 | 23:32:50 | 23:32:56.874310 | +6.874 | 23:32:50 | 23:32:56.885553 |
| 5 | 23:32:51 | 23:32:57.941523 | +6.942 | 23:32:51 | 23:32:57.957913 |

All rows refer to 8 December 2026. The embedded syslog times do not encode an explicit timezone; they are transcribed as displayed, not converted or independently authenticated as UTC.

Five child connection messages and five corresponding "Exit before auth" messages from Dropbear identify matching client ports 53716, 53726, 53728, 53744 and 53756. The embedded child-event times are about 6.685–6.958 seconds earlier than their corresponding packet capture UTC timestamps when interpreted using the same date/time basis. A separate CRON syslog record also exhibits a similar displayed time difference (23:30:00 versus 23:30:07.053113).

The repeated discrepancy supports a possible clock/timebase difference between the server/probe logs and capture timestamps, but clock synchronization, syslog timezone, logging delay and packet capture timestamp provenance were not independently measured. Retain all raw timestamps. Do not apply an offset correction or calculate precise cross-host detection latency from these data.

The complete handshakes and server events support TCP listener reachability. The exits before authentication are consistent with connection-only probes, and do not establish authenticated SSH sessions.

## 5. Derived audit outputs and reproducibility

The operator confirmed these four derived files were created in [datasets/M6-WP01-F08-SUPP/Packet-Audit](../../../datasets/M6-WP01-F08-SUPP/Packet-Audit/). Their expected row counts follow from the reported filters and packet listings; verify the actual exported row counts locally before committing.

| Derived file | Format | Expected data rows (excluding header) |
|---|---|---:|
| F08-PREFLIGHT-TCP22-Handshakes.csv | CSV | 3 |
| F08-NORMAL-T01-Handshakes.csv | CSV | 18 |
| F08-NORMAL-T02-Handshakes.csv | CSV | 15 |
| F08-NORMAL-T02-Syslog.tsv | TSV | 11 (5 child, 5 exit, 1 CRON) |

Handshake display filter:

```text
ip.addr == 192.168.30.10 && ip.addr == 192.168.20.10 && tcp.port == 22 && (tcp.flags.syn == 1 || (ip.src == 192.168.30.10 && tcp.dstport == 22 && tcp.flags.ack == 1 && tcp.flags.fin == 0 && tcp.flags.reset == 0 && tcp.len == 0 && tcp.seq == 1 && tcp.ack == 1))
```

Extracted fields: `frame.number`, `frame.time_utc`, `ip.src`, `ip.dst`, `tcp.srcport`, `tcp.dstport`, `tcp.stream`, `tcp.flags`. Relative TCP sequence numbers are assumed enabled as in the reported TShark extraction.

Syslog filter:

```text
ip.src == 192.168.20.10 && ip.dst == 192.168.30.10 && syslog
```

Extracted fields: `frame.number`, `frame.time_utc`, `_ws.col.Info`.

The original capture bytes remain at their original paths. Derived exports supplement rather than replace them. The committed [consolidated CSV](../../../datasets/M6-WP01-F08-SUPP/F08-Supplement-Service-Availability.csv) and [raw-log archive](../../../datasets/M6-WP01-F08-SUPP/F08-SUPP-Raw-Logs.tar.gz) remain the primary quantitative records for all 75 outcomes.

## 6. Coverage, limitations and disposition

- Available raw capture coverage: preflight and two NORMAL trials (ten trial-associated handshakes out of 25 normal probes).
- No validated raw captures were located for NORMAL T03–T05, any FAULT trial, or any RECOVERY trial. These 65 remaining attempts are supported by original logs and applicable screenshots, not verified per-attempt packet-level capture evidence.
- The experiment used one controlled Dropbear shutdown/restoration cycle. It did not test sustained SSH authentication, authorization, automated alerts or cross-source detection accuracy.
- The available capture audit establishes partial evidence coverage; it does not imply complete per-trial captures or validated firewall counters. It does not close the original WP01-F08 firewall DROP comparator.
- Preserve raw files, timestamps, differing labels and evidence gaps. Future work should use synchronized time sources, explicit event identifiers, complete planned capture coverage and independent repeats.

WP01-F08-SUPP may be documented as a completed descriptive service-availability experiment with a documented partial packet capture audit, subject to local export inventory verification. The official WP01-F08 comparator remains OPEN.
