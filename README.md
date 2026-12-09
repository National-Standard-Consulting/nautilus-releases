<div align="center">

![Nautilus](assets/hero_infographic.png)

# Nautilus

**A system of record for your work.**

Package your knowledge once: documents, notes, decisions, reference material.
Get credible output back: answers that carry their source, their date, and the
evidence check behind them, every session, on your own machine.

[![release](https://img.shields.io/github/v/release/National-Standard-Consulting/nautilus-releases?include_prereleases&label=release&color=2E3A52)](https://github.com/National-Standard-Consulting/nautilus-releases/releases/latest)
![platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(64--bit)-blue)
![status](https://img.shields.io/badge/status-beta-orange)
![AI](https://img.shields.io/badge/AI-100%25%20local-brightgreen)
![telemetry](https://img.shields.io/badge/telemetry-none-lightgrey)

**[Install](#quick-start)** · **[Current release](#current-release)** · **[Requirements](#requirements)** · **[Privacy](docs/PRIVACY.md)** · **[Known issues](docs/KNOWN_ISSUES.md)** · **[Report a problem](#reporting-an-issue)**

*Published by [National Standard Consulting](https://nationalstandardconsulting.com). Private beta, free during the program.*

</div>

## What this repository is

This repository holds **release artifacts only**. Installers and checksums live on the [Releases page](https://github.com/National-Standard-Consulting/nautilus-releases/releases). Source code is not published here. Everything a beta tester needs is reachable from this page.

## Why this is different from an AI memory add-on

Memory plugins make a model recall more. Nautilus makes what it recalls **accountable**:

- Every stored fact keeps its provenance: source file, location, ingest date
- Claims are checked against stored evidence before they are presented
- The record is a tamper-evident hash chain, so the system of record stays trustworthy

That is what makes packaged knowledge something you can stake work on, instead of something you re-verify by hand. All AI processing runs on your machine; see [Privacy](docs/PRIVACY.md).

## Quick start

**1. Download** the installer for the current release from the [Releases page](https://github.com/National-Standard-Consulting/nautilus-releases/releases/latest). No admin rights required.

**2. Verify** the download before running it:

```
certutil -hashfile Nautilus_v0.3.0-beta.2_setup.exe SHA256
```

The output must match `SHA256SUMS` in the same release. If it does not, do not run the file and [report it](#reporting-an-issue).

**3. Install and launch.** Beta builds are not code-signed, so Windows SmartScreen will warn: select **More info**, then **Run anyway**. During setup, a consent prompt lists the required runtime downloads (~46 MB total, each SHA-256 verified; model weights ship inside the installer); declining aborts setup. For unattended installs, pass `/CONSENT=yes` to pre-grant that prompt.

Full walkthrough, including where your data lives and how to update: [Install guide](docs/INSTALL.md).

## Current release

| | |
|---|---|
| Version | [v0.3.0-beta.2](https://github.com/National-Standard-Consulting/nautilus-releases/releases/tag/v0.3.0-beta.2) |
| Platform | Windows 10 / 11, 64-bit |
| Installer | ~1 GB, per-user install, no admin rights required |
| Status | Private beta, free during the program |

**Before reporting a problem:** [Known issues](docs/KNOWN_ISSUES.md) always describes the most recent build.

## Requirements

| | |
|---|---|
| Operating system | Windows 10 or 11, 64-bit |
| Memory | 8 GB RAM or more recommended |
| Disk | 5 GB free to install; your data folder grows with use |
| Privileges | None. Installs per-user under `%LOCALAPPDATA%\Nautilus` |
| Network | Download only. AI features run locally and work offline |

The disk and memory figures are working numbers for the beta, not measured minimums. Report a machine where install or first run fails and we will treat it as a defect.

## Your machine, your data

- No telemetry agent. The program makes no cloud connections for inference, crash reporting, or license checks.
- Your documents and memory vault stay in `%LOCALAPPDATA%\Nautilus\` on your disk.
- Problems reach us only when you submit the report form or contact us directly.
- Cloud-assisted mode is planned for a later beta. It will be opt-in, per session, and its data handling will be documented here before it ships.
- Signed installers will replace the unsigned beta builds.

Full statement: [Privacy](docs/PRIVACY.md).

## Reporting an issue

Use the [report form](https://nautilus-beta-feedback.chrisyoung8456.workers.dev). Include:

1. What happened
2. What you expected to happen
3. Where you were in the app

An email address is optional; include one if you want a reply. If we need logs, they are at `%LOCALAPPDATA%\Nautilus\local_workspace\vault\memory\`, and you choose what to send. No diagnostic data leaves your machine on its own.

## How the beta runs

- New builds are published on Tuesdays, or we state why there is no build
- Every release page carries its own notes and checksums
- [Known issues](docs/KNOWN_ISSUES.md) is rewritten for each new build; fixed entries are removed

## Resources

| Document | What it covers |
|---|---|
| [Install guide](docs/INSTALL.md) | Requirements, install, updating, uninstall |
| [Known issues](docs/KNOWN_ISSUES.md) | Open defects and workarounds in the newest build |
| [Privacy](docs/PRIVACY.md) | What data handling looks like during the beta |
| [Releases](https://github.com/National-Standard-Consulting/nautilus-releases/releases) | Installers, checksums, per-build notes |

**National Standard Consulting · Nautilus**
