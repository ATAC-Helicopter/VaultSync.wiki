# VaultSync Wiki

Welcome to the VaultSync documentation.

VaultSync is an open-source backup and recovery application for Windows, macOS, and Linux. This wiki explains how to configure protection, inspect backup history, verify stored data, and recover files safely.

![VaultSync dashboard showing protection, activity, storage, and recovery status](https://raw.githubusercontent.com/ATAC-Helicopter/VaultSync/Stable/docs/images/Dashboard.png)

## Getting Started

- [Installation](https://github.com/ATAC-Helicopter/VaultSync/wiki/Installation) — Download and install VaultSync on your platform.
- [Quick Start](https://github.com/ATAC-Helicopter/VaultSync/wiki/Quick-Start) — Create and verify your first backup.
- [Guided Tour](https://github.com/ATAC-Helicopter/VaultSync/wiki/Guided-Tour) — Explore the desktop application.
- [Recovery Lab](https://github.com/ATAC-Helicopter/VaultSync/wiki/Recovery-Lab) — Practice a safe backup and restore with disposable files.
- [Configuration](https://github.com/ATAC-Helicopter/VaultSync/wiki/Configuration) — Configure projects, backup destinations, and protection.
- [Settings Reference](https://github.com/ATAC-Helicopter/VaultSync/wiki/Settings-Reference) — Understand individual settings and controls.

**New to VaultSync?** Start with the Quick Start, then complete the Recovery Lab using disposable data.

## Backups and Storage

- [Backups Overview](https://github.com/ATAC-Helicopter/VaultSync/wiki/Backups)
- [Backup Pipeline](https://github.com/ATAC-Helicopter/VaultSync/wiki/Backup-Pipeline)
- [Encryption](https://github.com/ATAC-Helicopter/VaultSync/wiki/Encryption)
- [Destinations](https://github.com/ATAC-Helicopter/VaultSync/wiki/Destinations)
- [Network Shares and NAS](https://github.com/ATAC-Helicopter/VaultSync/wiki/Network-Shares)
- [Snapshots](https://github.com/ATAC-Helicopter/VaultSync/wiki/Snapshots)
- [Metadata Synchronization](https://github.com/ATAC-Helicopter/VaultSync/wiki/Metadata-Sync)
- [Tray Menu](https://github.com/ATAC-Helicopter/VaultSync/wiki/Tray)

A snapshot, a stored backup, and a verified restore are different things. See the [Backup Pipeline](https://github.com/ATAC-Helicopter/VaultSync/wiki/Backup-Pipeline) for an explanation of how the pieces fit together.

## Verification and Recovery

- [Recovery Guide](https://github.com/ATAC-Helicopter/VaultSync/wiki/Recovery) — Run read-only drills and interpret recovery evidence.
- [Recovery Lab](https://github.com/ATAC-Helicopter/VaultSync/wiki/Recovery-Lab) — Restore disposable test data to an independent destination.
- [Snapshots](https://github.com/ATAC-Helicopter/VaultSync/wiki/Snapshots) — Inspect and compare recorded project states.

A completed backup does not guarantee that every file can be restored. A passing recovery drill validates the checks that ran, but important data should also receive periodic real test restores.

### Chronicle (1.8)

The Chronicle release family introduced and expanded workflows for understanding backup history and recovery readiness:

- History, Snapshot Explorer, and comparisons.
- Read-only recovery drills and bounded stored-data verification.
- Recovery readiness and the 3-2-1 protection advisor.
- Protected recovery points and retention safeguards.

## Installation and Updates

- [Installation Guide](https://github.com/ATAC-Helicopter/VaultSync/wiki/Installation)
- [Updates and Release Channels](https://github.com/ATAC-Helicopter/VaultSync/wiki/Updates)
- [Official Releases](https://github.com/ATAC-Helicopter/VaultSync/releases/latest)

Use official release assets and verify published checksums. Development branches and unpublished release plans are not substitutes for a qualified release.

## Community and Support

- [Community and Support Guide](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/docs/COMMUNITY.md)
- [Troubleshooting](https://github.com/ATAC-Helicopter/VaultSync/wiki/Troubleshooting)
- [Frequently Asked Questions](https://github.com/ATAC-Helicopter/VaultSync/wiki/FAQ)
- [Reporting Bugs](https://github.com/ATAC-Helicopter/VaultSync/wiki/Reporting-Bugs)

Join the community through [Discord](https://discord.gg/sgP8UzeAQt), [r/VaultSync](https://www.reddit.com/r/VaultSync/), or [GitHub Discussions](https://github.com/ATAC-Helicopter/VaultSync/discussions).

Discord offers public discussion, optional private support tickets, ideas, and development participation. You do not need Discord to use VaultSync.

Reproducible software bugs belong on [GitHub Issues](https://github.com/ATAC-Helicopter/VaultSync/issues/new/choose). Suspected security vulnerabilities must follow the [private security reporting policy](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/SECURITY.md).

## Development and Roadmap

VaultSync continues to develop additional recovery capabilities, including planned offline system-disk recovery.

**Bootable system recovery is not a capability to assume is available in the latest stable release.** Platform and disk-profile support must be explicitly qualified and published.

- [Roadmap](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/ROADMAP.md)
- [Changelog](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/CHANGELOG.md)
- [Contributing](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/CONTRIBUTING.md)
- [Security Policy](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/SECURITY.md)
- [Documentation Hub](https://github.com/ATAC-Helicopter/VaultSync/blob/Stable/DOCUMENTATION.md)

---

[VaultSync Repository](https://github.com/ATAC-Helicopter/VaultSync) · [Download](https://github.com/ATAC-Helicopter/VaultSync/releases/latest) · [Website](https://fglabs.dev/vaultsync) · [Discord](https://discord.gg/sgP8UzeAQt) · [Reddit](https://www.reddit.com/r/VaultSync/)
