# ADB Deploy

> Android device staging, provisioning and bulk deployment automation using ADB.

**Repository status:** Public project showcase · Documentation only

## Overview

ADB Deploy is a utility designed to industrialize Android device preparation through Android Debug Bridge. It centralizes repetitive provisioning tasks and supports batch-oriented deployment workflows for enterprise and industrial mobile devices.

## Key Features

- Android device staging through ADB.
- USB-based device connectivity.
- Application package deployment and repeatable configuration tasks.
- Batch-oriented preparation of Android devices.
- Designed to reduce manual intervention during authorized provisioning.
- Reusable staging packages for recurring deployment operations.
- Execution of ADB commands as part of repeatable provisioning workflows.
- Management of multiple connected Android devices.

## Use Cases

- Preparing enterprise Android terminals.
- Deploying application packages across device batches.
- Standardizing recurring staging operations.

## Technical Architecture

ADB Deploy is a Windows x64 desktop application built on .NET 8. Its main interface uses WPF; some established configuration dialogs still use Windows Forms. A portable build bundles Android Platform-Tools and scrcpy, extracting runtime tools beside the application when needed.

The host discovers devices through `adb devices -l`, enriches authorized devices with Android properties and battery information, and can observe likely Android USB devices before ADB authorization. Selection, preflight checks, action execution and per-device results remain separate stages. A non-authorized USB device is visible for diagnosis, but cannot receive ADB actions until Android authorizes the host key.

```mermaid
flowchart LR
    P[Local JSON staging profile] --> E[Profile and action engine]
    C[Action catalog] --> E
    E --> H[Windows ADB host]
    H --> A[Authorized Android device A]
    H --> B[Authorized Android device B]
    H --> S[scrcpy screen session]
    A --> R[Per-device result and inventory]
    B --> R
```

Profiles, macros, scenarios, catalogs, logs and settings live in separate folders next to the portable application. These local files are not part of this public repository.

## Technology Stack

- **Desktop:** C# / .NET 8, WPF, and Windows Forms compatibility dialogs on Windows x64.
- **Device transport:** Android Platform-Tools (`adb`), primarily over authorized USB; an optional Wi-Fi TCP mode uses `adb tcpip` and `adb connect` after device and network preparation.
- **Screen control:** scrcpy video/control sessions, including an adaptive WPF mosaic for multiple devices.
- **Workflow data:** local JSON profiles, macros and inventories; no hosted database is required for the core staging workflow.
- **OEM integration:** selected Zebra, Honeywell and Datalogic actions are routed through capability checks or vendor-specific methods where supported.

The application uses ADB shell commands, package installation, file push/pull, screenshots and, where appropriate, reboot or recovery/sideload commands. These operations still depend on Android permissions, device state and firmware behavior.

## Engineering Focus

Multi-device coordination, repeatable configuration, APK deployment and reducing manual setup. Android Open Accessory bootstrap research is separate from the confirmed functional scope.

### Implementation details

ADB Deploy organizes Android staging around reusable profiles and authorized ADB operations.

- **Staging profiles:** ordered steps can combine APK installation, file transfer, network and device settings, OEM operations, verification and reporting. Preflight checks detect known blockers before execution. No customer-specific profile is published here.
- **Action engine:** a searchable catalog describes parameters, risk and supported backends. Generic ADB actions and selected OEM methods can be combined in reusable profiles. Read-back evidence is available for some actions, but a successful command alone does not prove every resulting setting.
- **Multi-device coordination:** the host executes selected operations across devices with configurable parallelism and keeps individual outcomes, rather than treating a batch as one undifferentiated success.
- **Screen and diagnostics:** scrcpy provides individual control and an adaptive mosaic. Diagnostics, screenshots, installed-package queries and saved inventories help compare the observed state after deployment.
- **Wi-Fi ADB:** a confirmed TCP endpoint can be remembered for reconnection, with device identity checks when the address changes. USB remains necessary to enable or restore TCP on devices that do not already expose an authorized listener.

### Research and validation

Earlier development investigated USB transport libraries (libusb, UsbDk and WinUSB), USB device identity correlation and AOAv2/HID-assisted setup. These are research paths, not a production-ready way to bypass Android's ADB authorization. OEM actions, Wi-Fi provisioning, recovery transitions and synchronized screen input vary by model and firmware; support must be checked on representative devices. No fixed batch throughput or universal device compatibility is claimed.

### Operational boundaries

- ADB debugging and host authorization are prerequisites for ADB commands. The application cannot universally enable them on an unprepared device.
- Wi-Fi ADB requires a reachable device IP and an active Android ADB TCP listener. A remembered address alone does not prove that the device is online, especially after a restart or DHCP change.
- An Android OEM may reject, hide or only partly report a settings change. The interface distinguishes an observed result from a command that merely returned without an error.
- Firmware sideload can require manual selection in recovery; it is not presented as a fully automatic operation for every model.
- scrcpy control and input replication depend on device security settings and firmware. Video visibility does not by itself prove that input was accepted.

## Operational Value

Enterprise Android staging often involves deploying the same APKs and running the same configuration commands on multiple terminals. Reusable staging packages make these operations easier to reproduce.

- Reduces repeated manual application installation and command entry.
- Standardizes recurring provisioning tasks.
- Supports batch preparation of authorized compatible Android devices.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative workflow, process diagrams, limitations and evaluation criteria.

## Screenshots & Demonstrations

Visual demonstrations and screenshots will be added as the public documentation evolves.

## Project Status

**Functional application.**

This repository is a public documentation showcase, not a software distribution. Source code, installers and downloadable builds are not included. Functional status does not imply universal hardware compatibility or independent certification.

## Roadmap

Document deployment profiles, compatibility requirements, error handling and representative staging workflows.

## Availability & Licensing

The application source code and binaries are not distributed through this repository. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
