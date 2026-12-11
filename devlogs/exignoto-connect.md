# EX.IGNOTO Connect — Development log

**Tap. Scan. Share.**

A native Android experiment in NFC URL sharing, offline QR connectivity and lightweight interface design.

## Public milestone — Preview 1

Published on 11 December 2026.

- [Public source](https://github.com/Anukal-Chutani/exignoto-connect-preview)
- [Download Preview 1](https://github.com/Anukal-Chutani/exignoto-connect-preview/releases/tag/v0.3.1-preview)

The public preview contains a generic demonstration profile, an animated NFC readiness radar, read-only NFC URL emulation, offline QR codes and native link sharing. Editable profiles are not yet available. The earlier development history is retained privately.

## Development milestones

| Stage | Milestone |
| --- | --- |
| Foundation | Native Android APK and read-only NFC URL emulation |
| Interface | Animated NFC indicator, QR and native sharing controls |
| Refinement | Branded QR interface and UTF-8 source encoding fix |
| Minimal Edition | Minimalist identity card and dedicated QR screen |
| Radar | Animated NFC readiness indicator tied to activation state |
| Public Preview 1 | Generic demo identity, clean public source and signed APK |

## Engineering approach

- Java 17 and Android API 36 command-line tools on Windows ARM64.
- Native Android Views and Canvas animation, without external application libraries.
- AAPT2, javac, D8 and APK signing through a PowerShell build script.
- Physical-device installation through ADB and testing through Android Device Hub.
- Read-only NFC Host Card Emulation with QR and native sharing as fallbacks.
- Local release automation with source hash checks, NFC protocol tests, signature verification and SHA-256 checksum generation.

## Validation and limitations

The preview was built, signed and installed on physical Android hardware. The generic identity and active radar were confirmed visually. NFC protocol unit tests and APK signature verification passed. Broad end-to-end NFC and QR interoperability remains unverified. Android 11 is the minimum intended OS; Android 16 was used for physical-device testing.

The readiness radar does not discover nearby devices. Preview 1 is a demonstration, not an app-store release.

## Lessons learned

- Install Android SDK platform-tools in the SDK directory for Device Hub integration.
- Use UTF-8 without BOM when editing Java source through Windows PowerShell 5.1.
- Preserve scanner-friendly QR contrast and quiet zones.
- Keep signing keys outside public repositories and review source snapshots before distribution.
- Separate private development history from public releases.

## Next milestones

- Editable local profiles and dynamic QR generation.
- Broader device compatibility testing and community feedback.
- Extend release automation to new reviewed source snapshots.
- Prepare for store distribution when the app is ready.

Additional development expenditure reported for Preview 1: ₹0, excluding existing hardware, electricity and internet.

**EX.IGNOTO — Engineering beyond the known.**

**Build. Ship. Evolve.**
