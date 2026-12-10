# Kapsule guest management and desktop migration integration

This fork tracks KDE System Settings. The OpenOS integration adds a **Virtualization**
category for an optional Kapsule KCM. The KCM is a thin client of the Kapsule Incus
Manager (KIM) session-bus service; it does not embed or fork the KIM daemon.

## Container-management responsibilities

- Discover whether the KIM session-bus service is available.
- List Incus containers and virtual machines through KIM's existing `ListInstances` method.
- Start and stop instances through KIM's `ChangeInstanceState` method.
- Refresh state after KIM operation-completion signals.
- Keep the System Settings UI usable when KIM is absent by showing an unavailable state.

KIM remains the owner of guest lifecycle, backend access, authorization and operation
tracking. System Settings must not access Incus directly or duplicate KIM's state
machine. Destructive actions and privileged configuration are not exposed by this
initial KCM.

## ChromeOS / ChromiumOS feature-parity target

The longer-term UX target is a single KDE settings surface for:

- Linux development containers (Incus containers and their lifecycle).
- Android container management through KIM's Waydroid integration.
- Guest status, resource usage, storage, networking, profiles and recovery.
- Clear separation between Linux and Android guest types, with capability-aware
  controls and explicit confirmation for disruptive operations.

The current KIM D-Bus XML exposes instance listing and lifecycle methods but does
not yet expose Waydroid provisioning/lifecycle methods. The KIM REST backend has
Waydroid provisioning support; Android controls therefore remain a tracked parity
gap until the D-Bus contract and KCM client expose and test those operations. Do
not advertise full ChromeOS parity yet.

## Shared migration contract

The optional Calamares installer integration and post-install System Settings
surface should consume the same versioned [IES Desktop Migration Contract v1](https://github.com/Interested-Deving-1896/Incus-Engine-Subsystem/blob/feat/ultraswitch-ies-migration-contract/docs/desktop-migration-contract-v1.md)
and [JSON Schema](https://github.com/Interested-Deving-1896/Incus-Engine-Subsystem/blob/feat/ultraswitch-ies-migration-contract/schemas/desktop-migration/v1/contract.schema.json).
Migration discovery, backup, verification and restore remain BDFS/IES service
responsibilities; KIM owns guest import and lifecycle.

## Build and availability

- The KCM is built and packaged by KIM with `BUILD_KCM=ON`; it is not a hard
  dependency of upstream KDE System Settings.
- The Virtualization category is installed by this System Settings fork.
- Missing KIM service or unsupported backend capabilities must produce a clear
  unavailable state, not a broken System Settings launch.
- Keep the feature opt-in until packaging, D-Bus authorization, accessibility,
  localization and end-to-end tests pass.
