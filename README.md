# Android Security Research

A practical reference library for Android device administration, mobile security research, firmware flashing, and application development.

The repository combines command references, emulator workflows, security threat and vulnerability research, and software flashing guidance. Use the material only on devices and applications you own or are explicitly authorized to test.

## Repository Guide

| Document | Description |
| --- | --- |
| [ADB.md](ADB.md) | ADB architecture, command reference, wireless debugging, package management, diagnostics, app workflows, and troubleshooting |
| [Android-Emulator-Cheatsheet.md](Android-Emulator-Cheatsheet.md) | Emulator setup and commands for dynamic analysis, traffic inspection, Frida, Burp Suite, database extraction, and reverse engineering |
| [Fastboot.md](Fastboot.md) | Fastboot setup, bootloader commands, partition flashing, A/B slot handling, FastbootD, and recovery workflows |
| [Security-Threats.md](Security-Threats.md) | Common mobile security threat categories, including binary protections, certificate pinning, environment checks, exploitation, secrets, and credentials |
| [Security-Vulnerability.md](Security-Vulnerability.md) | Deep-dive root-cause analysis of TEE runtime attacks and mobile remote code execution, with exploit mechanics, CVE examples, impacts, and defenses |
| [Software-Flashing.md](Software-Flashing.md) | Flashing concepts, device-specific tools, firmware requirements, and safety precautions |
| [App Development.md](App%20Development.md) | Comparison of native, cross-platform, hybrid, PWA, game-engine, and low-code Android development approaches |

## Quick Start

- Android Debug Bridge: start with [ADB.md](ADB.md)
- Emulator-based testing: use [Android-Emulator-Cheatsheet.md](Android-Emulator-Cheatsheet.md)
- Bootloader and partition operations: follow [Fastboot.md](Fastboot.md)
- Firmware restoration or upgrading: review [Software-Flashing.md](Software-Flashing.md) and the warnings below
- Application security concepts: begin with [Security-Threats.md](Security-Threats.md), then continue with [Security-Vulnerability.md](Security-Vulnerability.md)

## Safety and Responsible Use

ADB and fastboot operations can expose sensitive device data or modify system partitions. Flashing, unlocking, erasing, or disabling security controls can invalidate warranties, cause data loss, or make a device unusable.

Before running destructive or security-sensitive commands:

- Use an authorized test device and keep it separate from production systems.
- Back up device data and confirm model-specific firmware compatibility.
- Verify bootloader and OEM restrictions.
- Prefer a temporary emulator or temporary boot image during testing.
- Never use these techniques against systems or accounts without explicit permission.

## Contributing

Contributions may include command corrections, clearer workflows, additional vendor-neutral examples, defensive mitigations, and fixes to outdated Android tooling guidance. Keep examples accurate and avoid publishing private keys, credentials, or instructions for unauthorized access.
