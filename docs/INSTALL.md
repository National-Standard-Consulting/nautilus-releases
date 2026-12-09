# Install guide

## Requirements

| | |
|---|---|
| Operating system | Windows 10 or 11, 64-bit |
| Disk | 5 GB free to install; your data folder grows with use |
| Memory | 8 GB RAM or more recommended |
| Privileges | None. Nautilus installs per-user under `%LOCALAPPDATA%\Nautilus` |
| Network | Required to download the installer and optional starter content. AI features run locally and work offline |

The disk and memory figures are working numbers for the beta, not measured minimums. Report a machine where install or first run fails and we will treat it as a defect.

## Install

1. Download `Nautilus_v0.3.0-beta.2_setup.exe` from the [release page](https://github.com/National-Standard-Consulting/nautilus-releases/releases/tag/v0.3.0-beta.2).
2. Verify the checksum:
   ```
   certutil -hashfile Nautilus_v0.3.0-beta.2_setup.exe SHA256
   ```
   The output must match `SHA256SUMS` in the same release. If it does not, delete the file and report it.
3. Run the installer. Beta builds are not code-signed, so Windows SmartScreen will warn. Select **More info**, then **Run anyway**. Signed builds are planned before general release.
4. When setup shows the consent prompt, it lists the required runtime components and their sizes (~46 MB total, each SHA-256 verified; model weights are already inside the installer). Select **Yes** to proceed; selecting No or Cancel aborts the install. Unattended installs can pre-grant this with `/CONSENT=yes`.

## Your data

All Nautilus data lives at `%LOCALAPPDATA%\Nautilus\`. The memory vault is under `local_workspace\vault\`. Before upgrading over a 0.2.x install, copy that folder somewhere safe.

## Updating

Run the newer installer over the existing install. Your data folder is preserved.

Machines upgrading from a 0.2.x build: read [Known issues](KNOWN_ISSUES.md), item 2, before first launch.

## Uninstall

Windows Settings → Apps → Nautilus → Uninstall.

Your data folder is not removed. To remove everything, delete `%LOCALAPPDATA%\Nautilus\` after uninstalling.
