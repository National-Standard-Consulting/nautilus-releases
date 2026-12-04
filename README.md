# Nautilus releases

Nautilus gives AI systems something they normally don't have: real memory. Your documents, books, and notes get organized into layered memory that persists across sessions, every answer carries provenance back to its source, and claims get checked against stored evidence instead of guessed.

This repository holds release artifacts only: installers and checksums. Source code is not published here.

## Current release

**[Nautilus v0.3.0-beta.1 (Windows)](https://github.com/National-Standard-Consulting/nautilus-releases/releases/tag/v0.3.0-beta.1)**
Private beta, free during the program. Installer is about 1.4 GB.

- [Install guide](docs/INSTALL.md): requirements, download, verify, first run
- [Known issues](docs/KNOWN_ISSUES.md): what's rough in this build, with workarounds
- [Privacy](docs/PRIVACY.md): what leaves your machine during the beta

Before installing, confirm your download matches what we published:

```
certutil -hashfile Nautilus_v0.3.0-beta.1_setup.exe SHA256
```

Compare the result against `SHA256SUMS` in the same release.

## Something broke? Tell us

Broken is useful. A beta exists to find what breaks, and we read every report: **[Report an issue](https://nautilus-beta-feedback.chrisyoung8456.workers.dev)**.

- Tell us what happened, what you expected, and where in the app you were.
- An email is optional: include one if you want us to come back to you.
- If we ask for logs, they live at `%LOCALAPPDATA%\Nautilus\local_workspace\vault\memory\`.
- Nothing is collected automatically. Reporting is always your call.

## Release rhythm

New beta builds land on a weekly Tuesday cadence. Each release page carries its own notes and checksums; [Known issues](docs/KNOWN_ISSUES.md) always describes the newest build. If a Tuesday produces no build, that's a decision or a snag, not silence by design.

National Standard Consulting
https://nationalstandardconsulting.com
