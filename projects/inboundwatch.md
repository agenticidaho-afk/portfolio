# InboundWatch | Engineering log

[Agentic Idaho portfolio](../README.md) · Windows firewall monitoring · Preview v0.6.1

InboundWatch reads new Windows Firewall records locally and flags activity for human review. Desktop review and optional unattended containment run separately. The monitor reads metadata without inspecting packet contents. External notifications and availability checks are optional and off by default.

```mermaid
flowchart TD
    A["Windows Firewall log"] --> B["Parse new records"]
    B --> C["Local event history"]
    B --> D["Evaluate activity patterns"]
    D --> E["Local review alerts"]
```

## 2026-12-17 | v0.6.1 package verification

The launcher now resolves the checksum manifest from its own folder and distinguishes incomplete extraction from Python setup errors. PowerShell 7 tests on Linux accepted an intact extraction from an unrelated working directory and rejected modified files, missing files and a missing manifest. Windows launch validation remains pending.

## 2026-12-17 | v0.6 integrated preview

The desktop dashboard brings together firewall history, connection snapshots, system changes and file integrity checks. A local statistical model highlights unusual activity for review. The model has no authority to disconnect a device. Separate operator controls support rehearsal and local recovery.

**Privacy and reliability.** An optional encrypted notification carries a generic alert. An independent missed-check service can signal loss of contact when the endpoint cannot report. Neither channel accepts remote commands. A missed check can also indicate ordinary downtime.

**Validation.** All 68 tests passed on Linux from an extracted package using Python and PowerShell 7. Simulated providers covered alert failures, dashboard data flow, guard decisions and recovery. An independent implementation decrypted and authenticated four synthetic message types. Windows integration, native desktop rendering, live mobile delivery, isolation effectiveness and recovery on hardware remain unverified. This is an unsigned preview.

## 2026-12-17 | v0.3 unattended response prototype

The local console adds antivirus health checks, scan controls and a snapshot of established TCP connections by process. A separate background component supports a rehearsal before an operator can opt into network containment. Traffic volume alone cannot trigger isolation.

**Design decision.** Keep traffic review separate from enforcement. An operator can stop the background check without undoing isolation. Local recovery instructions remain available offline.

**Validation.** All 38 automated checks passed from the extracted package on Linux, including Python replay tests and PowerShell 7 tests with simulated Windows providers. Coverage includes partial failure, task configuration and recovery that preserves unrelated rules. No live Windows containment result is claimed.

**Next validation.** Verify task execution across lock and reboot, test the network effect in a disposable Windows environment, and verify local recovery.

## 2026-12-17 | v0.2 event classification and review

The monitor now compares receive records with local interface addresses and flags records that list a local source. It keeps those records available for review. Drop alerts use firewall timestamps and show counts by destination, protocol and port. A read-only tool reconstructs earlier alerts from retained local records.

**Offline validation.** All 25 tests passed from the extracted package. New cases covered delayed batches, mixed services, address changes in representation, missing address context and reconstruction across rotated files.

**Open questions.** Live Windows verification of v0.2 is pending. Earlier logs lack processing timestamps, so a reconstruction may differ from the original count. The cause of the initial drops remains unresolved.

## 2026-12-17 | First live validation

**Question.** Can a local monitor capture allowed and dropped traffic and give an operator enough context to interpret an alert?

| Check | Result |
| --- | --- |
| Offline replay and file handling | All 12 automated tests passed. Coverage included IPv6, partial records, log rotation, time windows and alert suppression. |
| Live Windows session | The monitor read both allowed and dropped records and raised a review alert. |
| Alert interpretation | The triggering record listed the monitored host as the source and a configured DNS resolver as the destination. The cause of the drops remains unresolved. |

### What the alert taught us

The prototype groups drops by source and measures time as records are processed. A batch of delayed records can look like a burst. The last record in a group does not establish that every drop involved the same service. The live test demonstrated alert generation. It did not establish an intrusion or validate detection accuracy.

### Next validation steps

- Compare the firewall direction field with local interface addresses. Flag disagreements for review.
- Replay delayed batches using event timestamps and compare results with real-time delivery.
- Test mixed destinations and services. Show a breakdown of the records behind each alert.

## Documentation practice

Add dated entries for meaningful changes, evidence, limitations and open questions. Keep raw logs, screenshots, device identifiers, network addresses, local paths, operational settings and implementation files out of this public log.
