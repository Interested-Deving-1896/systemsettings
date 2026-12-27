# Kapsule guest management and desktop migration integration

This fork tracks KDE System Settings. The OpenOS integration adds a **Virtualization**
category for an optional Kapsule KCM. The KCM is a thin client of the KIM session-bus
service; it does not embed or fork the KIM daemon.

## Initial container-management surface

The companion [KIM KCM implementation](https://github.com/Interested-Deving-1896/kapsule-incus-manager/pull/16):

- Detects whether the KIM session-bus service is available.
- Lists Incus containers and virtual machines through KIM.
- Starts and stops instances through KIM's lifecycle API.
- Lists Waydroid Android containers through KIM's Waydroid fleet API.
- Creates a Waydroid container using KIM's provisioning backend, with image type,
  architecture and optional GPU selection.

KIM remains the owner of guest lifecycle, backend access, authorization and
operation tracking. System Settings must not access Incus directly or duplicate
KIM's state machine. Destructive deletion and force actions are not exposed by
this initial KCM.

## ChromeOS / ChromiumOS feature-parity target

The longer-term UX target is a single KDE settings surface for:

- Linux development containers (Incus containers and their lifecycle).
- Android container management through KIM's Waydroid integration.
- Guest status, resource usage, storage, networking, profiles and recovery.
- Android extensions (such as GApps/MicroG), backup/restore, GPU/USB tuning and
  cloud synchronization.
- Clear separation between Linux and Android guest types, with capability-aware
  controls and explicit confirmation for disruptive operations.

The initial KCM provides basic Waydroid fleet listing and provisioning, but does
not yet expose Android extensions, backup/restore, USB tuning, GPU
reconfiguration or cloud sync. Do not advertise full ChromeOS parity until those
features, authorization behavior, UI controls and end-to-end tests are complete.

## Shared migration contract

The optional Calamares installer integration and post-install System Settings
surface should consume the same versioned [IES Desktop Migration Contract v1](https://github.com/Interested-Deving-1896/Incus-Engine-Subsystem/blob/feat/ultraswitch-ies-migration-contract/docs/desktop-migration-contract-v1.md)
and [JSON Schema](https://github.com/Interested-Deving-1896/Incus-Engine-Subsystem/blob/feat/ultraswitch-ies-migration-contract/schemas/desktop-migration/v1/contract.schema.json).
Migration discovery, backup, verification and restore remain BDFS/IES service
responsibilities; KIM owns guest import and lifecycle.

## Build and availability

- The KCM is built and packaged by KIM with `BUILD_KCM=ON`; it is not a hard
  dependency of upstream KDE System Settings.
- This fork installs the Virtualization category descriptor.
- Missing KIM service or unsupported backend capabilities must produce a clear
  unavailable state, not a broken System Settings launch.
- Keep the feature opt-in until packaging, D-Bus authorization, accessibility,
  localization and end-to-end tests pass.
