# EX.IGNOTO Connect — Development log

**Tap. Scan. Share.**

An experiment in software-only NFC portfolio sharing using existing Android hardware.

## 11 December 2026 — From idea to V3 design concept

In roughly an hour of development, the project progressed from checking NFC capabilities to a working native Android prototype, a second interface iteration, and a third-generation design concept.

| Iteration | Milestone | Status |
| --- | --- | --- |
| V1 | Native Android APK, read-only NFC URL emulation and link sharing | Built and NFC sharing reported working on physical hardware |
| V2 | Event Horizon styling, animated NFC indicator, QR code, copy and share controls | Built and installed successfully |
| V2.1 | Replaced the default system QR dialog with a branded dark popup | Running on device |
| V2.2 | Purple/cyan QR artwork and a conventional-contrast fallback | Patch prepared; not yet installed or device-tested |
| V3 | Hybrid Event Horizon + Obsidian identity card, circular NFC control, dedicated QR screen | Design concept; implementation pending |

## Engineering approach

- Confirmed Android NFC Host Card Emulation (HCE) support through ADB.
- Set up Java 17 and Android API 36 command-line build tools on Windows ARM64.
- Compiled Java and Android resources with javac and AAPT2, generated DEX bytecode with D8, and signed and verified a local development APK.
- Installed and launched the APK with ADB, without Android Studio or Gradle.
- Used a read-only NFC URL-sharing implementation; physical-device sharing was reported successful. Broader Android and iOS compatibility remains to be tested.
- Added an offline QR image and ordinary link sharing as fallbacks.

## Lessons learned

The original SDK installation syntax failed because the newer Android CLI uses slash-separated package names. Installing the platform and build tools using the new CLI resolved the issue.

A QR styling patch exposed a Windows PowerShell 5.1 UTF-8 byte-order-mark issue: javac rejected the leading character. Writing the Java source as UTF-8 without BOM resolved the build issue.

The next UI iteration should treat QR presentation as part of the design system while maintaining scanner-friendly contrast and quiet zones.

## V3 design refinement — Minimal Edition

The hybrid Event Horizon + Obsidian concept is being refined toward a matte background, restrained lavender accents, a simple identity card, responsive layout, accessible controls, and a dedicated scanner-friendly QR screen. V3 remains a design concept, not an implemented release.

The available V1 and V2 source snapshots, reconstructed V2.1 patch, V2.2 candidate and V3 design documentation have been organized into a separate local Git history for publication. No private signing keys or device identifiers are included. The dedicated repository has not yet been published.

## Next milestones

- Implement the V3 hybrid interface while preserving the working NFC engine.
- Validate QR scanning and NFC sharing across compatible receiving devices.
- Create a mobile-first portfolio sharing page.
- Prepare sanitized source code and reproducible build documentation for publication.

## Project constraints

Additional expenditure reported: **₹0**. Existing hardware, electricity and internet access are not included in this figure.

The project is an experimental prototype, not a published app-store release. This log records development milestones; source code and V3 implementation are not included here yet.

**EX.IGNOTO — Engineering beyond the known.**

*Ex nihilo ad infinitum.*
