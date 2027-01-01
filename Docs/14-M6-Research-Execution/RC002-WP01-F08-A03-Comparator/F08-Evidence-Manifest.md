# RC002-M6-WP01-F08 — Consolidated Evidence Manifest

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability\
**Milestone:** M6 — Research Execution; WP01 — Evidence Audit and Integrity\
**Finding:** WP01-F08 (original M5-A03 comparator)\
**Analysis date:** 2027-01-01 (UTC)\
**Status:** Evidence synthesis complete; formal finding closure pending evidence-audit and requirements-traceability reconciliation.

## 1. Evidence provenance and retention

This manifest consolidates the evidence associated with the [frozen protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md), [consolidated results](F08-Results.md), and [comparison](F08-Comparator-Analysis.md). File sizes and SHA-256 values below were recomputed from the available original uploaded PCAPNG bytes and reconstructed original raw-log archives, not invented from console text. The nine archive hashes match the operator's reported Windows CertUtil verification, and all 79 internal evidence-file checksums were reverified during this synthesis. The primary capture measurements were re-parsed and match the phase reports and provided trial-summary values.

Paths are repository-relative. PCAPNG files are retained locally, not tracked remotely, per the repository's established ignore policy. A Git-tracked manifest and archive do not provide a remote copy of the ignored packet captures. The operator should maintain verified independent backup copies of original captures. A duplicate upload of F08-N01 matched the original bytes exactly; it is not counted as a second capture.

## 2. Primary raw capture inventory (15)

Observation point for all primary captures: **EDGE-R1 eth1 — SERVER-SW1 Ethernet0**, per operator configuration/context; the observed endpoint directions corroborate this designation, not an independently embedded reliable GNS3 link label. All files are original PCAPNG. The capture parser found zero recorded frames shorter than their reported original frame length; capture completeness and capture-drop statistics are not independently established. Timestamp spans are within-capture, not connection latency or interruption duration.

| Trial ID | Original filename | Local directory (relative to datasets/M6-WP01-F08/) | File bytes | SHA-256 | Specific limitation |
|---|---|---|---:|---|---|
| F08-N01 | F08-N01.pcapng | NORMAL/ | 8140 | `fe0854b3d30e38a22e6ae4e50b1bc0701404fa6b792ac8169b2a601a62fdc786` | 2/3 external ICMP; separate recheck |
| F08-N02 | F08-N02.pcapng | NORMAL/ | 8092 | `2af5c3efb2b6890606e719ff5f4fe792ec12084aa23ece7a714e474fa6b11a2a` | General capture limitations apply |
| F08-N03 | F08-N03.pcapng | NORMAL/ | 8192 | `12810e47cc4fcd1306d0841348d0201717a020ba99cec7abb22e9aa120308a0a` | General capture limitations apply |
| F08-N04 | F08-N04.pcapng | NORMAL/ | 8664 | `65a929fcba48a29dbcf3b3ff9a8fcc27aa666ab3bd9f11a68e8829efc7676f46` | Background CRON traffic |
| F08-N05 | F08-N05.pcapng | NORMAL/ | 8340 | `6b719c82e3ceb95508b387fbd981ddcefb86b35190bbeeed534aa592dedeb76f` | General capture limitations apply |
| F08-D01 | F08-D01.pcapng | DENIED/ | 6364 | `184c9ea733c5a4c21fdf17610122da6c294ea5cb6222a58bcc986a3699d67d60` | Valid repeat; initial invalid preserved; background traffic |
| F08-D02 | F08-D02.pcapng | DENIED/ | 6216 | `bea7860eed7f5c9ec22dbe761d4623b4f46e82b05d20527f5166c5b8bd99f042` | Valid repeat; interrupted original preserved; background traffic |
| F08-D03 | F08-D03.pcapng | DENIED/ | 5888 | `e280819ed54efa1a339f520e53b33b48f2da9d13fdfc43965c55d414fe26e90b` | Extended precheck interval |
| F08-D04 | F08-D04.pcapng | DENIED/ | 5788 | `9b1266e49cb75316cd04c09556452661c6ecad5543c827044941987f36673a05` | General capture limitations apply |
| F08-D05 | F08-D05.pcapng | DENIED/ | 5968 | `db5d71b21175e63ddc0c397020197daf5434c0e8b530da8f06d464f03063eddb` | General capture limitations apply |
| F08-P01 | F08-P01.pcapng | RECOVERY/ | 8944 | `12629b5279d556383953828f781b5b53aa6ee52dce8146338600bef3e2f1aac2` | General capture limitations apply |
| F08-P02 | F08-P02.pcapng | RECOVERY/ | 8792 | `6e0fe99b15a802b8bb8e2195e870a0cdfceb6196b3d92a52efdb4d6657915816` | Background CRON traffic |
| F08-P03 | F08-P03.pcapng | RECOVERY/ | 9476 | `772320e18993e4aca45abf16baa1a576faaa2142da65228f31573c85a15f8e18` | Extended collector verification; background traffic |
| F08-P04 | F08-P04.pcapng | RECOVERY/ | 9608 | `84d4179e1c02b48f1d58e153b09eafca99064a1e65f0a855c1f02dfd1fc5bbb2` | Post-restart repeat; high RTT/out-of-order ICMP |
| F08-P05 | F08-P05.pcapng | RECOVERY/ | 9756 | `9b915d8b3109b75981b825350c2bfb846f5159f82a01735c8d96d0f95754f7c4` | Elevated external RTT |

All primary captures share the cross-source clock and nonuniform window limitations documented in the phase reports. For exact packet metrics and duration, see the trial summary and consolidated results. There are five captures per condition.

## 3. Preserved deviations and preflight captures (4)

| Evidence ID | Original filename | Local directory (relative to datasets/M6-WP01-F08/) | Link observation point | File bytes | SHA-256 | Limitation |
|---|---|---|---|---:|---|---|
| F08-D01-INVALID-01 | F08-D01-INVALID-01.pcapng | DENIED/Exceptions/ | EDGE-R1 eth1 — SERVER-SW1 Ethernet0 | 10488 | `9886c5b15da0088d88fcde6ed71faee15a460f111374bc38ff2569d05034930f` | Rule absent; original execution invalid; two control sets, first raw controls log unavailable |
| F08-D02-EXCEPTION-01 | F08-D02-EXCEPTION-01.pcapng | DENIED/Exceptions/ | EDGE-R1 eth1 — SERVER-SW1 Ethernet0 | 10380 | `febd439c8532db01843229ad5ed29fc3ac8240deaac1bbec8d4d0cd738936268` | Incomplete controls; external loss then recheck; original controls overwritten; no HTTP test observed |
| F08-PREFLIGHT-WAN-Restoration | F08-PREFLIGHT-WAN-Restoration.pcapng | Preflight/ | EDGE-R1 eth3 — NAT2 nat0 | 19136 | `dc7008fe2557c0ca3f2937f05ed130b33f5e26259220af294e66873164f6ebd8` | Restored WAN observations; no DHCP acquisition exchange observed |
| F08-PREFLIGHT-Operational-Checks | F08-PREFLIGHT-Operational-Checks.pcapng | Preflight/ | EDGE-R1 eth1 — SERVER-SW1 Ethernet0 | 8388 | `6550d02c421145b22f96188fe72fd6785bd3009ef9a888d16dbb1400752eeeef` | Readiness only; timestamp discrepancies |

**Unavailable:** original F08-P04-EXCEPTION-01 packet capture was not located. No file size, fingerprint, capture statistics, or packet observations are assigned. Source timeout log, empty controls log and original firewall precheck are retained in separate raw-log archive directories. No original P04 collector log or final firewall checkpoint was recorded.

Total unique retained PCAPNG originals: **19** (15 primary, 2 additional DENIED deviations, 2 preflight). The missing original P04 capture is not included. Preflight/deviation captures are not primary replacements. Use the complete archived directory context for interpreting failures.

Existing capture manifests:
- [NORMAL](../../../datasets/M6-WP01-F08/F08-NORMAL-Capture-Manifest.csv)
- [DENIED](../../../datasets/M6-WP01-F08/F08-DENIED-Capture-Manifest.csv)
- [DENIED exceptions](../../../datasets/M6-WP01-F08/F08-DENIED-Exception-Capture-Manifest.csv)
- [RECOVERY](../../../datasets/M6-WP01-F08/F08-RECOVERY-Capture-Manifest.csv)
- [Preflight capture hashes and context](F08-Preflight-Readiness.md)

## 4. Raw device evidence archives (9)

All archives below are retained in their respective local dataset condition folders and committed as reported by the operator. Each contains original evidence files plus an internal SHA-256 manifest (not included in the original-file count). Archive SHA-256 hashes establish transfer integrity relative to the source archive recorded by the operator; they do not independently establish that every possible log was collected.

| Condition | Archive (relative to datasets/M6-WP01-F08/) | Original files | Archive bytes | SHA-256 |
|---|---|---:|---:|---|
| NORMAL | [NORMAL/F08-NORMAL-EDGER1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/NORMAL/F08-NORMAL-EDGER1-Raw-Logs.tar.gz) | 5 | 697 | `881089847199f1a43fad0c87a7f7beaa109a78351e887f6dd9da88cfa13de469` |
| NORMAL | [NORMAL/F08-NORMAL-SERVER1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/NORMAL/F08-NORMAL-SERVER1-Raw-Logs.tar.gz) | 11 | 1793 | `f81f3c891e58384d7d5f50b4e27225f865cbd6f21bf806efe303bdbb9f559a8a` |
| NORMAL | [NORMAL/F08-NORMAL-TELEMETRY1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/NORMAL/F08-NORMAL-TELEMETRY1-Raw-Logs.tar.gz) | 5 | 1021 | `3a32502e4954ff856db7ae495ab580ad204a39bb23c3e276c4bd1a45142c6075` |
| DENIED | [DENIED/F08-DENIED-EDGER1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/DENIED/F08-DENIED-EDGER1-Raw-Logs.tar.gz) | 9 | 1969 | `3658be7386c0bb66f15c296faf69db97c3930d340680288341b6c353c73ff2cc` |
| DENIED | [DENIED/F08-DENIED-SERVER1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/DENIED/F08-DENIED-SERVER1-Raw-Logs.tar.gz) | 16 | 2536 | `8adc7dd2fa8bca8083b500dad6a3557fafaf41f8ab18b2d0f422a42c6adf8b12` |
| DENIED | [DENIED/F08-DENIED-TELEMETRY1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/DENIED/F08-DENIED-TELEMETRY1-Raw-Logs.tar.gz) | 7 | 1327 | `5d57107f84f89a6e9a25497bd2b499b31dcee4ccc754a78350ddf89ba86ca83d` |
| RECOVERY | [RECOVERY/F08-RECOVERY-EDGER1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/RECOVERY/F08-RECOVERY-EDGER1-Raw-Logs.tar.gz) | 7 | 1534 | `421650730eb223cff4df961e67cb3d774f6d8cacbeb4cf25db555221b8a320d1` |
| RECOVERY | [RECOVERY/F08-RECOVERY-SERVER1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/RECOVERY/F08-RECOVERY-SERVER1-Raw-Logs.tar.gz) | 13 | 2079 | `e24ca70461d95ed80aae86b9a1eb6d0546bd56d1b2185e49d2be6e83f8b87876` |
| RECOVERY | [RECOVERY/F08-RECOVERY-TELEMETRY1-Raw-Logs.tar.gz](../../../datasets/M6-WP01-F08/RECOVERY/F08-RECOVERY-TELEMETRY1-Raw-Logs.tar.gz) | 6 | 1194 | `c6fd55fca1d83dadeeabae85a3bc12a2e3d5c068e01382c47c43df8a34910019` |

**Total:** 79 original files (21 NORMAL, 32 DENIED, 26 RECOVERY); nine additional internal checksum manifests. The 79 include valid primary source/controls, collector and firewall logs, documented deviation/readiness evidence and pre-DENIED rules backup. They include one intentionally retained zero-byte P04 controls log, not a successful checkpoint record.

- NORMAL SERVER-1 archive holds N01 separate external ICMP recheck.
- DENIED archives retain original D01 invalid and D02 exception records, pre-D02 readiness, pre-DENIED rule backup and post-DENIED firewall restoration/source readiness where applicable. The overwritten D02 original controls file is not reconstructed as original; original console and packet observations are described separately.
- RECOVERY SERVER-1/EDGE-R1 archives preserve original P04 incomplete execution; three host archives retain independent pre-repeat readiness records. No original P04 collector data is claimed.

## 5. Historical comparator and documentary evidence

- [A03-Trial-Summary.csv](../../../datasets/M5-Controlled-Abnormal-Behavior/A03-Controlled-Denied-Access/A03-Trial-Summary.csv) — supplied historical summary (five rows), 2148 bytes, SHA-256 `fe9377346f7f7230fc681a4eef1a7605b8f436754b4d8eef00b2c2a24b50a25b`. This hash covers supplied bytes; confirm against repository version if line-ending conversion occurs. Historical original captures and screenshots were not independently re-audited here and remain unchanged.
- [Protocol](../RC002-WP01-F08-A03-Comparator-Protocol.md) — approval/freeze commit `474eeec`.
- [Preflight](F08-Preflight-Readiness.md) — restoration and operational checks.
- [NORMAL](F08-NORMAL-Baseline-Results.md) — commit `a6fbcb2`.
- [DENIED](F08-DENIED-Results.md) — commit `76e24ea`.
- [RECOVERY](F08-RECOVERY-Results.md) — commit `4d9032f`.
- [F08-Trial-Summary.csv](../../../datasets/M6-WP01-F08/F08-Trial-Summary.csv) — 15 primary records, as provided by operator; not a substitute for original bytes. Supplementary service-availability experiment remains separate.

The current evidence-audit document and requirements-traceability matrix are still to be reconciled. This manifest records the inventory and available integrity evidence; it is not a signed custody attestation or formal closure decision.

## 6. Verification procedure and limitations

For a local PCAPNG or archive, calculate SHA-256 with Windows `certutil -hashfile "<path>" SHA256` or PowerShell `Get-FileHash -Algorithm SHA256 -LiteralPath "<path>"`; compare exact file length and hash against the corresponding row. Within each unpacked raw archive, use its original checksum manifest from the archive root with `sha256sum -c <manifest>` on a compatible Linux shell. Do not overwrite originals when unpacking. Preserve the historical source unchanged.

Limitations are recorded explicitly: operator-designated link context, sampled states rather than continuous monitoring, no independently established dropped-capture count, cross-source clock differences, variable capture windows, missing original P04 capture/collector/final checkpoint and overwritten D02 initial controls. Preflight, readiness, deviation and historical evidence are not counted among the 15 primary trials. Retain the available data even if not favorable.
