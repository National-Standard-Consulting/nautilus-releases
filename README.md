# Nautilus releases

Artifact-only repository. Installer downloads and SHA-256 checksums live on the [Releases page](https://github.com/National-Standard-Consulting/nautilus-releases/releases). Source code is not published here.

## Current release

**[Nautilus v0.3.0-beta.1 (Windows)](https://github.com/National-Standard-Consulting/nautilus-releases/releases/tag/v0.3.0-beta.1)**

Verify what you downloaded before installing:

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

National Standard Consulting
