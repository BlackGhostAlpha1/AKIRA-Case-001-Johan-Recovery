# AKIRA Case Study 001 — Johan & Roberto

**Author:** Angel / Project AKIRA (Business Saints)  
**Documentation revision:** 2026-12-07 PHT  
**Functional recovery:** 2026-12-04 PHT  
**Status:** Recovery verified; historical causal attribution open.

Copyright (c) 2026 Project AKIRA / Angel. All rights reserved. See [Copyright and Use Notice](../COPYRIGHT.md) and [Provenance](../PROVENANCE.md). This is an intentionally limited reviewer-facing narrative, not a release of the original research archive, repair implementation, or forensic evidence.

## 1. Why this case mattered

A Windows 11 development workstation became unable to boot normally following an October 2026 network reconfiguration episode. Repeated Automatic Repair attempts did not restore it. Reinstallation was not the preferred outcome: the objective was to preserve the existing operating system, user profile, installed applications and established development environment, rather than merely return the hardware to a bootable state.

With the primary workstation unavailable, much of the investigation was coordinated through an Android smartphone, Termux, remote agents, a Kali environment and independently bootable recovery media. The smartphone acted as an operations terminal; it did not independently execute every forensic or Windows repair operation. The investigation lasted several weeks and its internal record contains at least 157 numbered case logs as of December 4. No claim of a world first is made.

## 2. Two different problems, not two proven independent root causes

Johan denotes the persistent installed-Windows failure state. Roberto denotes the failed-startup recovery loop and its diagnostic/remediation pathway. These labels distinguish layers of the investigation; they are not names for identified malware.

### Johan — installed operating system

```mermaid
flowchart TD
    A[Historical network reset and reconfiguration] -. Temporal association .-> B[Persistent configuration defects observed]
    B --> C[Winsock Catalog9 inconsistency]
    B --> D[Incomplete network device identities]
    C -. Historical boot-impact bridge unresolved .-> E[Failed startup]
    D -. Historical boot-impact bridge unresolved .-> E
    E --> F[Roberto recovery pathway]
    C --> G[Bounded offline reconstruction]
    G --> H[Normal Windows boot observed]
    H --> I[Residual live IPv4 socket failure]
    I --> J[Supported native Winsock reset]
    J --> K[Socket and WLAN recovery verified]
```

Multiple preserved SYSTEM-hive captures from the same machine showed that the 64-bit protocol catalog declared seven entries while its entry tree had no enumerable children. The 32-bit catalog declared zero and contained zero entries. A historical reference contained fourteen entries for each architecture. Separate network-identity defects were also observed. These are repeated captures of one case, not independent external replications.

The network reset sequence occurred close to the catalog state change. Temporal proximity is not proof of which historical operation wrote or removed the entries. A roughly 97-second historical interval remains unresolved. Neither the exact original writer nor a complete causal route from the defect to the initial failed startup has been established. The controlled recovery outcome is stronger evidence of repair efficacy than of historical attribution.

### Roberto — recovery and diagnostic pathway

```mermaid
flowchart TD
    A[Failed startup detected] --> B[Automatic Repair]
    B --> C[Installed cumulative update diagnostic]
    C --> D{Package and boot-history comparison}
    D -->|Diagnostic conditions satisfied| E[FaultyLCUInstalled classification]
    E --> F[Generic recently serviced boot binary corruption message]
    F --> G[Remediation attempted]
    G --> H{Normal boot restored?}
    H -->|No| A
    H -->|Yes| I[Exit recovery]
    D -->|Other outcome| J[Other diagnostic paths not modeled]
```

This is a conceptual model of the examined diagnostic branch, not a complete implementation graph or a claim that every Automatic Repair run followed this branch. The original archived SRT binary log contained the internal classification FaultyLCUInstalled. Investigators correlated it with the displayed corruption message and examined a comparison build of the recovery executable and its message resources.

The examined branch was based on installed-update and recorded boot-history information, with additional conditions; it did not directly perform named-binary content verification to establish that particular verdict. A separate named-file corruption classification existed. The generic message therefore did not, by itself, establish that a specific boot executable was corrupt. The exact original recovery-build equivalence and first-session decision operands remain unverified. Later servicing history can explain the observed warning in the comparison model without demonstrating byte-level damage.

Roberto also had a separately investigated recovery-network provisioning problem. Its mitigation did not restore the installed operating system, demonstrating why the recovery environment and the target Windows installation must be evaluated separately.

## 3. What conventional troubleshooting did and did not establish

Automatic Repair, attempted update rollback and component servicing approaches (including SFC and DISM) did not restore normal boot during the investigation. Individual tools had different outcomes; some servicing operations completed while others failed or could not proceed with an applicable source. A successful tool exit code was not treated as proof that Windows could boot.

Rather than suppress recovery routing, indiscriminately replace binaries, or reinstall Windows, the investigation shifted toward evidence preservation, cross-checking diagnostic assumptions, and narrowly scoped repair. No blanket kernel or System32 transplant is claimed as the successful intervention.

## 4. Examination strategy and selected observations

The forensic workflow combined archived log analysis, registry-structure examination, signature and reference comparisons, service dependency analysis, static inspection of diagnostic code, and controlled recovery rehearsals. Each result was classified according to the scope of the test.

| Examination | Recorded result | Scope and limitation |
| --- | --- | --- |
| Captured portable executable (PE) inventory | 503 binaries structurally examined | Structural validity is not proof of healthy runtime behavior |
| Embedded signature verification | 329 of 330 passed the expanded verification pass | One certificate-chain result remained unresolved; not equivalent to Windows Code Integrity enforcement |
| Additional reference comparison | 60 byte-identical donor matches among the 173 files without embedded signatures | Reference equality is not independent catalog-signature validation; other comparisons remained pending |
| Broader recorded PE comparisons | 5,112 comparisons | Not a count of uniquely verified binaries |
| Live core-file comparison before final surgery | 15 of 15 sampled files matched selected references | Limited sample, not proof that every Windows binary was intact |
| Persistent configuration comparison | Catalog inconsistency corroborated across three distinct captured hives | Same source machine, not three independent incidents |
| Final non-target registry preservation | 62,799 keys included in matching before/after/reopen digest | Scoped preservation test, not proof of every possible OS invariant |

These findings narrowed the investigation and weakened simplistic bad-executable explanations. No specific corrupt boot executable was established by the investigation. Conversely, universal binary integrity was not demonstrated.

Several candidate mechanisms were investigated without being promoted to proven causes. The missing network identities, servicing-state discrepancies and possible startup dependency bridges were classified separately. Controlled private-process socket experiments did not prove the catalog defect alone could prevent all boot-critical service operations. The historical failure boundary remains an open research question.

## 5. Tool development and mitigation

The case prompted the development of internal AKIRA tools and recovery workflows:

- **BootLantern:** independently bootable recovery environment for acquisition, diagnostics and controlled intervention.
- **PHOENIX:** scoped configuration reconstruction and validation research.
- **Heart Donor V42:** final bounded offline reconstruction workflow, including preservation and rollback gates.

These descriptions disclose purpose and engineering approach only. Source code, executable builds, serialized registry payloads, private architecture, detailed recovery algorithms and machine-specific references are not included.

The final intervention was performed only after preserving a recoverable preimage and validating a candidate against selected references. The candidate reconstructed 28 historical catalog records across the two architectures and reconciled relevant counters. Non-target registry content was checked, original files retained for rollback, and installed candidate integrity independently rechecked. Earlier unsuccessful preparation attempts were not counted as applied repairs.

Windows then reached its normal desktop with the original installation intact.

## 6. A second functional barrier after boot

Reaching the desktop did not end the case. Wi-Fi remained unavailable. Service dependency examination identified a chain involving Wireless AutoConfig, Windows Connection Manager and WinHTTP Auto Proxy. The latter returned service-specific error 10022 (WSAEINVAL). Native catalog enumeration showed 28 entries, but explicit IPv4 TCP socket construction still failed.

This demonstrated that structural catalog consistency was not equivalent to working network functionality. After preserving relevant live state, a supported native Winsock reset and reboot restored socket creation, WLAN operation and DNS. The repaired state persisted across another ordinary reboot.

The two successful interventions therefore have different observed outcomes: offline reconstruction was followed by normal boot; native live reset was followed by networking recovery. Neither outcome alone identifies the initiating historical cause.

## 7. External case comparison

Other SrtTrail/Automatic Repair incidents may offer independent evidence, but the shared recovery screen or error string is not sufficient to classify them as Johan. Similar symptoms may arise from unrelated hardware, servicing, firmware, driver or configuration failures.

With the owner's authorization, an external comparison can record the Windows build, hardware family, triggering circumstances, exact diagnostic wording, relevant configuration observations, interventions and before/after validation. Personal identifiers, credentials and sensitive logs should remain private. Contrary findings are as valuable as matching ones. Cases should be assigned their own identifiers and evaluated before claiming common causation.

Current conclusion: **functional recovery verified; original causal attribution unresolved; external replication not established.**

## 8. Evidence and disclosure boundary

This narrative is derived from the internal Johan/Roberto evidence board, including cases 13–15 (diagnostic and binary analysis), 22–24 (catalog examination and reconstruction rehearsal), 86 (classification and mitigation matrix), 142–147 (final repair and live failure investigation), and the later closure and provenance records through case 157. It summarizes recorded observations; the original receipts are retained privately and are not independently accessible through this repository.

See [timeline](timeline.md), [root-cause assessment](root-cause.md), [recovery summary](recovery.md), [validation](validation.md) and [provenance commitments](../PROVENANCE.md). Cite this dated revision and Project AKIRA / Angel when discussing the authored case study. No open-source license or permission to reproduce the authored work is granted by this document. Independently discoverable facts and applicable legal exceptions are not restricted by this notice.
