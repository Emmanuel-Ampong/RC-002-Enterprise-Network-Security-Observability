# RC-002 — WP01-F09 A04 Evidence Reconciliation

**Project:** Project Aegis — RC-002 Enterprise Network Security Observability

**Milestone:** M6 — Research Execution; WP01 — Evidence Audit and Integrity

**Finding:** WP01-F09 — A04 trial exceptions and incomplete supporting documentation (MEDIUM)

**Original experiment:** M5-A04 — Controlled Infrastructure-Event Burst, 9–11 October 2026 (UTC)

**Review and historical record extraction:** 2 January 2027 (UTC)

**Disposition:** Proposed CLOSED WITH LIMITATIONS — subject to operator approval, reconciliation of the active audit and requirements traceability records, and repository commit.

## 1. Purpose and scope

WP01-F09 requires reconciliation of A04 trial records, identification of missing evidence, and preservation of explicit limitations. This review assesses the original five A04 trials and the historical collector records recovered from TELEMETRY-1 on 2 January 2027. No new A04 trial was executed. The original trial identities, classifications, experimental protocol, trial summaries and results remain unchanged.

The review addresses evidence of collection completeness, source attribution as represented in the collector log, and documented operational checkpoints. It does not establish precise end-to-end delivery latency, automated abnormal-behavior classification, throughput at scale, or a quantitative change relative to a comparable normal event-frequency baseline.

## 2. Evidence inventory and integrity

| Evidence | Repository reference or provenance | Review |
|---|---|---|
| Historical A04 screenshots | `Images/M5-Evidence/A04-Controlled-Infrastructure-Event-Burst/` | 31 supplied images inspected: T01 (2), T02 (4), T03 (4), T04 (10), T05 (11) |
| Trial summary | `datasets/M5-Controlled-Abnormal-Behavior/A04-Infrastructure-Events/A04-Trial-Summary.csv` | Five historical records reconciled |
| Original results | `results/M5-Controlled-Abnormal-Behavior/A04-Results.md` | Conclusions, exceptions and caveats reviewed |
| Frozen A04 protocol | `Experiments/M5-A04-Controlled-Infrastructure-Event-Burst.md` | Incomplete after opening of Section 3; preserved unchanged |
| Master M5 protocol | `Docs/05-Experimental-Methodology/RC002-M5-Controlled-Abnormal-Behavior-Protocol.md` | Section 7 A04 and broader experimental methodology reviewed |
| Recovered collector evidence | `datasets/M6-WP01-F09/F09-A04-Collector-Evidence.tar.gz` | Reconstructed and independently validated from operator-supplied Base64; destination directory listing confirms filename, local destination checksum to be confirmed before closure |

The supplied evidence-review ZIP (35 members: 31 screenshots and four documents) passed its ZIP integrity check. The duplicate supplied ZIP matched the earlier ZIP byte-for-byte. The following hashes describe the supplied files inspected, not a separate live Git working-tree verification.

| File | SHA-256 |
|---|---|
| RC002-WP01-F09-Evidence-Review.zip | `21f62ef7791a23c0cd00aba0d76a63ab4c13110684ed8fa7c278a042358d272c` |
| A04-Trial-Summary.csv | `1d1398b3caac1b9a18f1252158060cbcff2bb15f3db7215ff8e51db43a771594` |
| A04-Results.md | `1abfd472f87c659b889d74809d2181e332da366d3ec303c4054b4521f7ff8b72` |
| M5-A04-Controlled-Infrastructure-Event-Burst.md | `0d752a041cf50c082255576c88a38af49aae6cbac56e2e238958cc5b8c5c75e0` |
| RC002-M5-Controlled-Abnormal-Behavior-Protocol.md | `0e229a70134b101fe12b962ae524c7f49f17e4c6f3eab855883132c957a2cc11` |
| F09-A04-Collector-Evidence.tar.gz | `29e6e22cdc6fe69ba86aa18b5ec6a5b87d2976dea1d775996a72ca19a73d8e7b` |

## 3. Recovery and independent validation of historical collector records

On TELEMETRY-1, the operator located the original source-specific log at `/var/log/remote/192.168.20.10/syslog.log` and extracted the historical A04 trial-marker lines with the read-only command below. The resulting file is a filtered historical extract, not a full original syslog file or a newly generated event burst.

```bash
sudo grep -aE 'RC002-A04-T0[1-5]-E' \
  /var/log/remote/192.168.20.10/syslog.log \
  > ~/rc002-wp01-f09/F09-A04-Recovered-Collector.log
```

The verification performed at 15:41:17 UTC on 2 January 2027 established 100 lines, 100 unique identifiers, 20 records in every trial and an exact match to the expected marker set (comparison exit 0). The operator generated and checked the internal SHA-256 manifest and packaged all three files.

The archive was decoded from the supplied Base64 bytes. The reconstructed archive's SHA-256 matched the operator's archive hash, both embedded checksums were independently recalculated and matched, and every record was independently inspected programmatically. All 100 lines matched the expected source field `192.168.20.10`, tag `RC002-A04` and trial/identifier format. The complete observed identifier set exactly matched the expected 100 distinct trial-specific identifiers (T01–T05, E01–E20). There were no additional, missing or duplicate identifiers within the extract.

| Archive member | Bytes | SHA-256 |
|---|---:|---|
| F09-A04-Recovered-Collector.log | 6900 | `ca3f1df1cabf2ac9ac2f171e351788c89e934adedc91e62da902705f54ecc264` |
| F09-A04-Collector-Verification.log | 391 | `cae75dc73a34a87dab10265375a1a29f5da6cb4cecb54021c4728333d2b74c5f` |
| F09-A04-Collector-Evidence.sha256 | 199 | `6fbcb593fe01e4cd00ac9ee75cb9e13c635541395f1321b31fd2eea643afb513` |

The archive is 1,212 bytes. Its checksums demonstrate integrity of the recovered bytes through the verified reconstruction; they do not prove cryptographic authenticity of the historical UDP syslog sender or completeness of unrelated source records.

## 4. Reconciled trial-level measurements

| Trial | Intended | Records | Unique | Missing | Duplicate | First recorded collector timestamp (UTC) | Last recorded collector timestamp (UTC) | Reported generation duration |
|---|---:|---:|---:|---:|---:|---|---|---:|
| A04-T01 | 20 | 20 | 20 | 0 | 0 | 2026-10-09 03:28:16 | 2026-10-09 03:28:35 | 20 s |
| A04-T02 | 20 | 20 | 20 | 0 | 0 | 2026-10-10 18:26:24 | 2026-10-10 18:26:43 | 20 s |
| A04-T03 | 20 | 20 | 20 | 0 | 0 | 2026-10-10 19:11:47 | 2026-10-10 19:12:06 | 20 s |
| A04-T04 | 20 | 20 | 20 | 0 | 0 | 2026-10-11 15:09:01 | 2026-10-11 15:09:20 | 20 s |
| A04-T05 | 20 | 20 | 20 | 0 | 0 | 2026-10-11 15:45:28 | 2026-10-11 15:45:47 | 22 s |
| **Total** | **100** | **100** | **100** | **0** | **0** | — | — | **102 s (sum)** |

The historical collector extract corroborates all five trial-summary counts and first/last recorded event timestamps. Marker delivery completeness is 100/100 = 100% under the tested conditions. Each recorded timestamp span is 19 seconds for 20 identifiers. These spans are not independently measured network transit or delivery latency. Generation durations are historical source-side measurements; four generation screenshots support the reported durations for T02–T05, while T01's generation screenshot is missing. The aggregate duration sums separate windows, not a continuous experiment.

## 5. Trial exceptions and supporting documentation

Screenshot references below use the historical screenshot directory listed in Section 2.

| Trial | Corroborated historical evidence | Retained exception or gap | Historical operational classification |
|---|---|---|---|
| T01 | Collector listing E01–E20 and numeric count 20; recovered historical records independently confirm the exact identifier set | Original generation and operational-check screenshots are absent from the supplied archive. The CSV and historical results report pretrial external ICMP loss of 33% and post-trial loss of 0%; these checkpoint outcomes are reported rather than independently screenshot-verified here. | PASS_WITH_EXCEPTION |
| T02 | Collector listing E01–E20, generation screenshot (20 s), post-trial internal/external ping and HTTP response; recovered records confirm exactly 20 events with no duplicates | Original event-count-command screenshot does not clearly show a numeric count. The independent recovered extract resolves the count and uniqueness question but does not change the original screenshot or establish all pretrial check values visually. | PASS |
| T03 | Collector listing and count 20; generation screenshot (20 s); post-trial internal/external ping and HTTP response | Reported elevated pretrial WAN RTT (maximum 408.947 ms) is not independently corroborated by a separate pretrial screenshot in the supplied set. Clock synchronization unverified; causality not established. | PASS |
| T04 | Collector listing, numeric count and explicit uniqueness; generation screenshot (20 s); pretrial HTTP 200; degraded external ping and subsequent recovery; post-trial internal/external ping and HTTP response | Earlier internal connectivity failure and accepted pretrial internal check are reported without separate screenshots in the supplied set. Earlier WAN check showed 33% loss and mean RTT 3210.547 ms; recovered WAN precheck showed 0% loss and mean RTT 50.481 ms. Causes remain unknown. | PASS_WITH_EXCEPTION |
| T05 | Collector listing, numeric count and explicit uniqueness; generation screenshot (22 s); pre/post internal/external pings and HTTP responses; pre-marker-absence screenshot | Generation interval differs by 2 s from other reported trials; pretrial WAN mean RTT 418.502 ms and maximum 593.822 ms; no causal interpretation of latency variation. Pre-marker-absence screenshot is terminal-display evidence, not a preserved independent raw precheck log. | PASS |

The relevant screenshots include `A04-T01-Collector-Events.png`, `A04-T01-Event-Count.png`, `A04-T02-Event-Count-Command.png`, `A04-T02-Operational-Checks.png`, `A04-T03-Operational-Checks.png`, `A04-T04-Pre-External-ICMP-Degraded.png`, `A04-T04-Pre-External-ICMP-Recovery.png`, `A04-T04-Event-Uniqueness.png`, `A04-T05-Event-Uniqueness.png` and the T04/T05 pre/post operational screenshots.

The recovered extract does not recreate unavailable screenshots, device-generation logs, contemporaneous clock verification or packet captures. The historical PASS/PASS_WITH_EXCEPTION designations are retained to preserve the original record.

## 6. Operational preservation and interpretation

The original results report successful accepted pre/post internal ICMP and HTTP checkpoints, with the documented pretrial T01 and T04 exceptions. The available screenshots corroborate post-trial internal and external ICMP and HTTP checks for T02–T05 and pretrial HTTP for T04–T05. T05 also has internal and external pretrial ICMP screenshots. The T04 degraded and recovered external ICMP prechecks corroborate the reported external exception.

HTTP checks shown used SERVER-1 to request its own HTTP service on 192.168.20.10. They demonstrate local application response at those checkpoints, not cross-zone HTTP reachability. Internal ICMP from SERVER-1 to TELEMETRY-1 provides separate cross-zone reachability evidence. The checkpoints are discrete observations, not continuous availability measurements; HTTP Date headers, console timestamps and screenshot timing are not independently synchronized. Some post-check times appear separated from the generation windows. No conclusion about absence of interruption or performance impact is justified.

## 7. Protocol and hypothesis boundaries

- The dedicated A04 frozen document ends abruptly after the opening of Section 3 (independent variable). It is not a complete reproducible pre-execution procedure. The master M5 protocol describes A04's objective, variables, general method, reference condition and evidence expectations; the detailed procedure in the A04 results is retrospective. No missing frozen text should be reconstructed or backdated, and the date at which all master-protocol text existed was not independently established in this review.
- H2 (Behavioral Differentiation): the recovered records strengthen evidence of repeatable observability of identified, deliberately generated events. The original A04 comparison with M4 N04 remains limited by the lack of a directly comparable normal event-rate measurement in the original A04 analysis. The findings do not validate automated classification or detection thresholds.
- H3 (Operational Preservation): the reported and corroborated checkpoint observations support scoped operational preservation with historical exceptions, not continuous or network-wide availability.
- WP01-F10 (A04 delivery latency) remains OPEN. Collector record timestamps do not establish precise end-to-end latency without verified time semantics, source timestamps and a suitable measurement method.
- WP01-F11 (differentiation thresholds) and WP01-F12 (telemetry security/access protection) remain OPEN. The event identifiers and source field are not proof of secure transport or authenticated attribution.

## 8. Proposed disposition and traceability

| Corrective-action component | Assessment |
|---|---|
| Reconcile original A04 trial records | COMPLETE: reported counts, unique identifier sets and recorded collector timestamp ranges match the recovered extract |
| Identify missing and insufficient supporting documentation | COMPLETE: trial-specific gaps and exceptions documented in Sections 5–7 |
| Preserve explicit limitations and historical evidence | COMPLETE in this review: original A04 records and classifications retained; recovered evidence separated into an M6 dataset |
| Formal administrative closure | PENDING: verify destination archive SHA-256, obtain operator approval, reconcile the active audit and requirements traceability files, and commit the approved records |

Recommendation: **CLOSED WITH LIMITATIONS** for WP01-F09. No additional A04 trials are required solely for this evidence-reconciliation finding on the current evidence. Repetition may be warranted for a separate measurement or stronger operational-preservation claim; it must not replace the original record.

Following approved closure, the WP01 corrective-action register is expected to contain one CLOSED, eight CLOSED WITH LIMITATIONS, and three OPEN findings (F10–F12). This is nine of twelve findings dispositioned (75%), not 75% completion of RC-002. WP01 remains IN PROGRESS.

No related hypothesis, requirement or remaining finding is automatically upgraded or closed by this report. All changes to the active audit and traceability matrix must be scoped to F09 and its evidentiary implications.
