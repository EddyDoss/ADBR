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

The solution is organized into three components: an Android agent, a Windows management console and a server-side relay. The relay coordinates connectivity between authorized devices and the management environment. Android endpoints connect over Wi-Fi only; mobile-data connectivity is outside the documented scope.

The Linux relay is designed to operate in an LXC environment. The architecture supports authorized remote maintenance without requiring a Device Owner deployment; this is not equivalent to Android Enterprise security guarantees.

```mermaid
flowchart LR
    W[Windows console] <--> R[Linux relay / LXC]
    R <-->|Wi-Fi endpoint connectivity| A[Android agent / authorized wireless ADB]
```

## Technology Stack

Android (Java in the reviewed agent revision), Android Debug Bridge (ADB), Windows, Linux/LXC, TCP/IP and Wi-Fi.

## Engineering Focus

Wireless connection recovery, Wi-Fi and TCP/IP connectivity, Android lifecycle behavior and compatibility across enterprise device manufacturers. ADB access must be explicitly authorized.

### Implementation details

The Android agent was previously reviewed in version 0.3.62. Its documented build configuration used Java 17, Android 8 (API 26) as the minimum platform, target SDK 35 and compile SDK 36. These values describe that reviewed revision, rather than a guarantee of current device compatibility.

- **Android lifecycle:** background connection supervision, wireless debugging recovery and restart-aware behavior.
- **Network handling:** Wi-Fi state monitoring, service discovery through mDNS and reconnection when connectivity changes.
- **Communication:** TCP/TLS wireless ADB transport and a WebSocket-based relay connection, with control and device communication handled separately.
- **Device interface:** a configurable launcher, authorized application selection and managed access to device settings.
- **Deployment architecture:** an Android agent, Windows administration console and Linux relay designed for LXC hosting.

### Validation boundaries

Previous device tests covered multiple Wi-Fi networks and debugging recovery after reboot. Changes to network identity or debugging authorization can still require manual confirmation. Earlier host-side tests used simulated Android and network components; they are not equivalent to physical-device qualification. Manufacturer-specific behavior and restrictions without Device Owner remain validation topics. The public scope is Wi-Fi only, and ADBR is not deployed to production.

## Operational Value

Remote support over Wi-Fi reduces the need to bring distributed Android equipment back to a workstation for maintenance tasks that can be performed remotely. The relay and console centralize authorized wireless ADB access; connection recovery remains under validation.

- Remote maintenance without a permanent physical connection to the device.
- Centralized access to distributed Android endpoints.
- Reduced physical handling for tasks that can be completed remotely.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative workflow, process diagrams, limitations and evaluation criteria.

## Screenshots & Demonstrations

Visual demonstrations and screenshots will be added as the public documentation evolves.

## Project Status

**Functional application — currently under validation and not deployed to production.**

This repository is a public documentation showcase, not a software distribution. Source code, installers and downloadable builds are not included. Functional status does not imply universal hardware compatibility or independent certification.

## Roadmap

Continue validating Wi-Fi connection recovery, Android lifecycle behavior and manufacturer compatibility before production deployment.

## Availability & Licensing

The application source code and binaries are not distributed through this repository. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
