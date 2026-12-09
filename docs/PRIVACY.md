# Privacy statement for the beta

**No data leaves your machine on its own.** In v0.3.0-beta.2 all AI models run locally. The program makes no cloud connections for inference, telemetry, crash reporting, or license checks.

Details:

- Your documents and memory vault stay in `%LOCALAPPDATA%\Nautilus\` on your disk.
- There is no telemetry agent. Problems reach us only when you submit the report form or contact us directly.
- The [report form](https://nautilus-beta-feedback.chrisyoung8456.workers.dev) stores what you type into it and, if you choose to provide one, an email address. There are no hidden fields and no automatic file attachments.
- When we need logs to diagnose a report, we ask, and you select what to send.

Two commitments for the remainder of the beta program:

1. **Cloud-assisted mode** is planned. In that mode, prompts and responses in the assisted session will be sent to a cloud provider. This page and the in-app consent flow will state that plainly before you can enable it. Assisted mode will be opt-in, per session.
2. **Signed installers** will replace the unsigned beta builds.

Questions about data handling during the beta can go through the report form with the word "privacy" as the first line.
