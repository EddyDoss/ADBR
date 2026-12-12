# ADBR

> Wi-Fi-based remote Android administration through an ADB relay, Android agent and Windows management console.

**Repository status:** Public project showcase · Documentation only

## Overview

ADBR is a remote administration solution designed for Android device management and technical support. It brings device connectivity, diagnostic operations and administration together in a centralized Windows interface.

## Key Features

- Centralized Android device administration through a Windows console.
- Android agent for device-side connectivity.
- Relay-based architecture connecting the management console and enrolled devices.
- Wireless ADB connectivity over Wi-Fi for authorized maintenance and diagnostics.
- Designed for industrial and enterprise Android environments.
- Device-side launcher and managed-device interface.
- Connection monitoring and automatic reconnection mechanisms.
- Wi-Fi-only connectivity on Android endpoints, subject to Android and OEM restrictions.

## Use Cases

- Remote technical support for Android devices.
- Maintenance and diagnostics of enterprise mobile equipment.
- Centralized administration of distributed Android endpoints.

## Technical Architecture

ADBR has three components: an Android agent, a Windows management console and a Linux relay designed for LXC hosting. The Android endpoint's documented connectivity scope is Wi-Fi only. ADBR does not require Device Owner deployment, but it does require an authorized ADB session and does not provide Android Enterprise management guarantees.

1. The enrolled agent maintains an outbound, authenticated WebSocket control connection to the relay over TLS. The console uses the relay's authenticated HTTPS management API to discover devices and request a temporary ADB lease.
2. The agent finds its local `adbd` listener. It tries classic ADB over TCP first, using a published port or mDNS discovery rather than assuming port 5555; on Android 11+ it can fall back to the separate TLS wireless-debugging listener.
3. For a leased session, the console presents ADB with a loopback-only TCP endpoint (`127.0.0.1`). Binary WebSocket streams carry the ADB bytes between that bridge, the relay and the agent. The relay forwards the stream without decoding ADB commands; the console confirms authorization with `adb get-state` before marking the device ready.

The control channel and ADB data stream are separate. A lease is exclusive per device, so another console receives a busy response while a session is active. The relay does not need an inbound connection to the Android device.

```mermaid
flowchart LR
    W[Windows console / local ADB bridge] <-->|HTTPS control and WSS ADB stream| R[Linux relay / LXC]
    R <-->|Outbound WSS control and data| A[Android agent]
    A <-->|Local authorized ADB TCP or TLS| D[Android adbd on Wi-Fi endpoint]
```

## Technology Stack

- **Console:** C# and .NET 8 on Windows; WPF main interface with some retained WinForms dialogs and tray integration. It reuses the MultiAdbDeploy ADB, staging, diagnostics, file-transfer and OEM services.
- **Agent:** Java 17 Android application. The reviewed source tree builds version 0.3.63 with minimum API 26, target SDK 35 and compile SDK 36; these build values do not establish device compatibility.
- **Relay:** Node.js 18+ service using the `ws` WebSocket library, hosted on Linux/LXC with TLS termination in the reviewed deployment.
- **Protocols:** ADB over local TCP or Android wireless-debugging TLS, mDNS service discovery, HTTPS management requests and TLS-protected WebSocket control and opaque binary streams.

## Implemented Capabilities

The reviewed sources implement the following paths. Their presence in code is not a claim of production qualification.

- Channel enrollment, per-device credentials, scoped operator access, device revocation and temporary, exclusive ADB leases.
- Fleet status and connection monitoring, automatic reconnection attempts, manual debugging retry, and TCP-to-TLS fallback after an ADB session check.
- Console actions through authorized ADB sessions, including diagnostics, logcat and screenshots, application installation and management, file transfer, inventory, staging profiles and selected OEM-specific operations. Availability depends on device permissions and manufacturer support.
- A configurable Android launcher and managed access to selected apps and settings.
- Channel-scoped console synchronization with client-encrypted records. The relay stores ciphertext and revision metadata rather than interpreting console business data.

## Device Continuity and Local Experience

### Wireless debugging after restart or a Wi-Fi change

With local authorization, the Android agent can request restoration of wireless debugging after a reboot or when the device joins a different Wi-Fi connection. On a network Android already trusts, this can allow the remote session to return without repeating the full setup. When Android requires fresh network approval, its own authorization dialog can reappear on the terminal; the person at the device decides whether to approve it. ADBR does not approve the dialog or pair an ADB host on the user's behalf. The Windows console treats the device as ready only after an authorized ADB session is confirmed.

### Wi-Fi continuity

ADBR Home retains the administrator's list of Wi-Fi networks to present in its local interface. Network saving and reconnection remain Android functions, including any native confirmation. ADBR does not retain Wi-Fi passwords in that list, keep the radio forcibly enabled, or guarantee that a saved network reconnects after every restart. The Android network picker remains available where the device policy permits it.

### Launcher and manufacturer-specific controls

ADBR Home can present selected work applications and settings, act as the Android Home screen, and provide password-protected local administration. It reduces ordinary routes into device settings and application management. Where a supported manufacturer policy is available and explicitly applied, additional restrictions may be possible. Their effective scope varies by model, firmware, permissions and management configuration.

These controls do not make an ordinary Android app impossible to leave, force-stop or uninstall on every device. Android and manufacturer security controls still govern those actions. Authorized local administration retains a way to release the launcher and restore applied restrictions.

## Validation and Experimental Work

Previous device tests covered multiple Wi-Fi networks and debugging recovery after reboot. Wi-Fi recovery after further network changes, cross-manufacturer behavior, offline deferred actions and concurrent-console workflows still need end-to-end qualification on real devices. Host-side tests and simulated WebSocket tests check selected components but do not establish fleet reliability. Ideas described in local research, including broader recovery of a classic TCP listener, are not implemented as a universal Android capability.

Classic ADB TCP does not encrypt the short device-to-agent leg; the WSS relay leg does. An open TCP listener can still be reachable on the local Wi-Fi network and remains subject to ADB key authorization. Android or OEM restrictions can require manual wireless-debugging or network approval, and a reboot may remove a temporary TCP listener. No automatic recovery is guaranteed across all firmware versions. The project is functional under validation and is not deployed to production.

## Operational Value

Remote support over Wi-Fi reduces the need to bring distributed Android equipment back to a workstation for maintenance tasks that can be performed remotely. The relay and console centralize authorized wireless ADB access; connection recovery remains under validation.

- Remote maintenance without a permanent physical connection to the device.
- Centralized access to distributed Android endpoints.
- Reduced physical handling for tasks that can be completed remotely.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative workflow, process diagrams, limitations and evaluation criteria.

## Screenshots & Demonstrations

These are local interface previews with illustrative data, not evidence of a live fleet test. The application UI shown here is in French.

![ADBR console fleet overview with example devices](docs/images/fleet-preview.png)

See the [screenshot gallery](docs/SCREENSHOTS.md) for the device detail, action profile editor and diagnostics window.

## Project Status

**Functional application — currently under validation and not deployed to production.**

This repository is a public documentation showcase, not a software distribution. Source code, installers and downloadable builds are not included. Functional status does not imply universal hardware compatibility or independent certification.

## Roadmap

Continue validating Wi-Fi connection recovery, Android lifecycle behavior and manufacturer compatibility before production deployment.

## Availability & Licensing

The application source code and binaries are not distributed through this repository. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
