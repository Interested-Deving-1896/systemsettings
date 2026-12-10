# Kapsule migration and guest management integration

This fork tracks KDE System Settings. The proposed OpenOS integration is an optional KCM entry point for the same migration and guest-management service used by Calamares and Kapsule Incus Manager (KIM).

## Shared contract

Use the [IES Desktop Migration Contract v1](https://github.com/Interested-Deving-1896/Incus-Engine-Subsystem/blob/feat/ultraswitch-ies-migration-contract/docs/desktop-migration-contract-v1.md) and [JSON Schema](https://github.com/Interested-Deving-1896/Incus-Engine-Subsystem/blob/feat/ultraswitch-ies-migration-contract/schemas/desktop-migration/v1/contract.schema.json). System Settings is a client, not an owner of migration, backup or guest provisioning.

## Proposed KCM responsibilities

- Show migration capability and operation status.
- Launch a reviewable migration plan and display portability/warnings.
- Link to KIM for guest lifecycle, resource and backend management.
- Expose recovery/report history without duplicating KIM's state machine.
- Respect user/session authorization and clearly identify privileged operations.

The KCM must not directly access Incus, mount or scan arbitrary source filesystems, execute UltraSwitch, or implement backup/restore. Those functions belong to BDFS/IES services.

## UX consistency with Calamares

Both surfaces use identical contract versions, capability names, plan IDs, approval action sets, portability classifications and status states. Calamares is installation-time and may hand off a report reference; System Settings is the post-install entry point. KIM remains the persistent owner of guest lifecycle.

## Implementation constraints

- Keep this as an optional module; upstream KDE System Settings remains buildable without OpenOS services.
- Add a KCM only after a stable public API, D-Bus interface, authorization policy and conformance fixtures exist.
- Use Qt/KCM conventions and KDE accessibility/localization requirements.
- Missing service or unsupported contract must produce a clear unavailable state, not a broken System Settings launch.
- Never silently mutate guests or remove source/backup data.

## Status

This is an integration contract/documentation change only. No KCM plugin or runtime API integration is implemented by this document.
