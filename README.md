# Project Akira — Johan Recovery Case

This repository is a **sanitized case record prepared for controlled disclosure** for a Windows 11 recovery investigation internally codenamed **Johan** (persistent installed-Windows failure state) and **Roberto** (the resulting Automatic Repair / failed-boot recovery loop).

The case reached functional closure on 2026-12-04 PHT after a bounded offline configuration repair restored normal boot and a subsequent supported Winsock reset restored live socket/WLAN functionality. The repaired state persisted across an additional normal reboot.

This repository intentionally does **not** contain raw registry hives, forensic disk images, credentials, proprietary binaries, machine identifiers, or the complete private recovery implementation.

Start with the [expanded forensic case study](docs/case-study.md), including separate Johan and Roberto mechanism diagrams, binary examination results, diagnostic limitations, failed repair approaches and verified recovery outcomes. See also [root-cause assessment](docs/root-cause.md), [recovery](docs/recovery.md), [validation](docs/validation.md), [provenance](PROVENANCE.md) and [copyright](COPYRIGHT.md).

The December 4 SHA256SUMS.txt is the historical baseline manifest, not a checksum list for later documentation revisions. The official public repository was initialized on December 9, 2026 from the reviewed staging snapshot; earlier staging commits are not part of this public history. Subsequent public revisions are recorded in this repository's Git commit history. No proprietary implementation or raw evidence is released by the expanded narrative.

## Important scope note

The investigation did not prove malware, a zero-day, or a single definitive historical writer. The exact original write transaction remains unresolved. Public claims are intentionally limited to behavior supported by preserved evidence and recovery validation.
