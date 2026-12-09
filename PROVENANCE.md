# Public Provenance Record — Project Akira / Johan Recovery

**Baseline date:** 2026-12-04 PHT  
**Status:** Functional recovery closed; public disclosure intentionally limited.

A sealed private documentation baseline was created before public release. The private baseline contains the master dossier, private redaction manifest, and sanitized reviewer packet. Raw forensic evidence and proprietary recovery implementation are retained outside the public package.

## Cryptographic commitments

- Private documentation baseline ZIP SHA-256: `69422902425f3d0f709b05bc5ab8378865511b5a31213c7ec17aa496136f73e7`
- Private master dossier SHA-256: `3597b094f69b6679ddf788bfdd34650eec38fb05b9027569cda37e066c9417f5`
- Sanitized reviewer packet SHA-256: `9d9f38ff5ae418b2a6627c948119b8fdea40d635f2394dc0f334d933368d77bf`

These hashes allow later verification that a disclosed private document matches the baseline that existed at this date, without publishing the private content itself.

## Public conclusion

The case recovered a Windows 11 installation from a persistent failed-boot/Automatic Repair state without wipe/reinstall. A bounded persistent-state repair restored normal boot; a residual live Winsock failure was then cleared with a supported Winsock reset. Explicit IPv4 socket creation, WLAN services, wireless operation, DNS, and persistence across an additional reboot were verified before closure.

## Explicit non-claims

This record does not claim proof of malware, a zero-day, or a definitive historical writer. The exact original write transaction remains unresolved.
