# RC002-M6-WP01-F08 — Laboratory Preflight and Readiness Record

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability

**Date:** 31 December 2026 (UTC)

**Scope:** Original A03 controlled-access comparator (SERVER-1 to TELEMETRY-1 on TCP/22); not WP01-F08-SUPP.

**Disposition:** Operational and capture prechecks passed at the recorded checkpoints following WAN restoration. Operator approval was recorded on 2026-12-31 and becomes effective upon the protocol commit; no official comparator trial was executed during these checks.

## 1. Infrastructure issue and restoration

During the initial EDGE-R1 preflight, eth3 was link-up but had no IPv4 address or default route. IPv4 forwarding was enabled; the FORWARD policy was ACCEPT with no explicit rules, and POSTROUTING retained the existing MASQUERADE rule on eth3. The persistent interface configuration specified DHCP on eth3, and udhcpc was running. A renewal signal did not restore the lease.

A capture attempt on EDGE-R1 eth3 to NAT2 nat0 failed with uBridge/tunnel errors (connection refused, network unreachable and capture state inconsistency). The Windows host successfully pinged the GNS3 VM tunnel destination 192.168.56.102. GNS3 reported both NAT2 and EDGE-R1 on the GNS3 VM. A targeted EDGE-R1 restart after configuration preservation did not restore the uplink. A subsequent attempt to remove the stale uplink reported that the bridge/link did not exist.

The operator reloaded the existing GNS3 project; capture and WAN connectivity were subsequently restored. The precise root cause and DHCP lease acquisition exchange were not independently established. No experimental firewall DROP rule was installed during troubleshooting.

Post-restoration EDGE-R1 configuration, as reported by the operator:

| Field | Observed state |
|---|---|
| eth0 | 192.168.10.1/24 |
| eth1 | 192.168.20.1/24 |
| eth2 | 192.168.30.1/24 |
| eth3 | 192.168.42.184/24 |
| Default route | via 192.168.42.1 dev eth3 metric 205 |
| FORWARD | ACCEPT, no explicit rules |
| POSTROUTING | MASQUERADE on eth3 |
| IPv4 forwarding | Enabled (1) |

## 2. Host and service readiness

| Item | Verified observation |
|---|---|
| SERVER-1 | 192.168.20.10/24, default via 192.168.20.1 |
| TELEMETRY-1 | 192.168.30.10/24, default via 192.168.30.1 |
| Probe implementation | BusyBox netcat v1.36.1; -z, -v and -w supported |
| TELEMETRY-1 TCP/22 | Listener present; successful connection from SERVER-1 |
| TELEMETRY-1 TCP/514 | rsyslog listener present; successful connection from SERVER-1 |
| TELEMETRY-1 UDP/514 | rsyslog listener present; exact test marker received |
| Capture interface | EDGE-R1 eth1 to SERVER-SW1 Ethernet0 (operator-reported designated capture point); captured endpoints and traffic consistent with the intended link |

## 3. Operational controls — observations

| Check | Source and destination | Console result | Packet evidence |
|---|---|---|---|
| Internal ICMP | SERVER-1 to TELEMETRY-1 | 3/3 replies; 0% loss; mean RTT 2.791 ms | Frames 5–10: three requests and three matching replies |
| TCP/22 | SERVER-1 to TELEMETRY-1 | open; netcat exit 0 | Frames 11–13: complete TCP handshake; frame 16: SSH banner |
| TCP/514 | SERVER-1 to TELEMETRY-1 | open; netcat exit 0 | Frames 20–22: complete TCP handshake |
| External ICMP | SERVER-1 to 1.1.1.1 | 3/3 replies; 0% loss; mean RTT 118.730 ms | Frames 27–32: three requests and three matching replies |
| UDP/514 | SERVER-1 to TELEMETRY-1 | Exact marker found in receiver syslog | Frame 34: matching UDP payload |
| HTTP | TELEMETRY-1 to SERVER-1 | HTTP/1.1 200 OK | Frame 48: HEAD request; frame 50: HTTP/1.1 200 OK |

UDP marker: `RC002-F08-PREFLIGHT-UDP514-20261231T144827Z`.

Collector screenshot shows the marker in `/var/log/remote/192.168.20.10/syslog.log`, with recorded syslog timestamp `2026-12-31T14:48:29+00:00`. This establishes matching receipt evidence, not independently measured arrival latency. TCP/22 success establishes TCP connection availability, not authenticated SSH session functionality.

## 4. Raw capture inventory and integrity

Retain both original PCAPNG files unchanged in [datasets/M6-WP01-F08/Preflight](../../../datasets/M6-WP01-F08/Preflight/). The supplied files were inspected with a local PCAPNG/Ethernet/IPv4 parser; file hashes are computed from the original uploaded bytes. Interface designations are based on the operator's capture context, not independently embedded interface names.

| Capture | Size (bytes) | Packet count | Start UTC | End UTC | Duration (s) | SHA-256 |
|---|---:|---:|---|---|---:|---|
| [F08-PREFLIGHT-WAN-Restoration.pcapng](../../../datasets/M6-WP01-F08/Preflight/F08-PREFLIGHT-WAN-Restoration.pcapng) | 19136 | 199 | 2026-12-31 14:32:08.977242 | 2026-12-31 14:36:13.009469 | 244.032227 | `dc7008fe2557c0ca3f2937f05ed130b33f5e26259220af294e66873164f6ebd8` |
| [F08-PREFLIGHT-Operational-Checks.pcapng](../../../datasets/M6-WP01-F08/Preflight/F08-PREFLIGHT-Operational-Checks.pcapng) | 8388 | 73 | 2026-12-31 14:47:36.617215 | 2026-12-31 14:54:13.267914 | 396.650699 | `6550d02c421145b22f96188fe72fd6785bd3009ef9a888d16dbb1400752eeeef` |

WAN capture at EDGE-R1 eth3 to NAT2 nat0: three matched ICMP echo requests/replies to 192.168.42.1 and three to 1.1.1.1, plus 18 NTP request-response pairs. No DHCP traffic was identified in this capture window. Operational capture contains 26 TCP, 22 ARP, 12 ICMP, 12 UDP and one other IPv6 frame (total 73); no captured packet had a captured length smaller than its reported original length. Capture completeness and capture drops were not independently established.

## 5. Timing and limitations

The UDP marker contains a generation timestamp of 14:48:27 UTC and an embedded syslog timestamp of 14:48:29; capture frame 34 is timestamped 14:48:26.461566 UTC. The HTTP console response shows a server Date of 14:50:35 GMT while packet frame 50 is timestamped 14:50:32.520518 UTC. These differences are consistent with a possible cross-source timebase discrepancy and coarse embedded timestamp resolution; their cause and exact offset were not independently measured. Preserve raw timestamps and use event identifiers, endpoint direction and sequence for correlation. NTP exchanges do not by themselves establish clock synchronization accuracy. Do not derive cross-host latency from these differences.

The operational observations establish successful checks at discrete checkpoints only. They are separate from the 75 planned F08 trial attempts, and neither preflight capture may be substituted for a trial capture.

## 6. Execution gate

Before commencing F08-N01, freeze and commit the reviewed comparator protocol. Define a consistent per-trial operational verification sequence, preserve the unique trial identifiers, retain one original capture per trial at the specified observation point, and record matching firewall counters only during the DENIED condition. Before installing the experimental rule, record the exact removal/rollback command and verify current baseline state. No unsupported measurements are to be recorded as zero; use NA where inapplicable or unavailable.

Official WP01-F08 remains OPEN until the normal, denied and recovery trials, evidence audit, rollback verification and traceability reconciliation satisfy the acceptance criteria.

## 7. Raw capture storage policy

The repository intentionally excludes PCAPNG files through its existing gitignore policy. Both verified preflight captures are retained at the documented local paths, with original copies in OneDrive Documents. These paths identify local evidence, not downloadable GitHub artifacts. SHA-256 fingerprints are recorded above.
