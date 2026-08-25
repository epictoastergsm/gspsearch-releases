# GSM Search — releases

Distribution point for the **GSM Search** Windows application, an internal tool of
Global Strategic Materials Inc. This repository holds **no source code** — only the
signed-off installers and the update feed that installed copies read.

It is public for one reason: it lets the application check for updates without carrying
any credential inside the installer.

## Downloads

The current version is always on the [latest release](../../releases/latest).

Installed copies update themselves — they check on launch and every few hours, download
in the background, and offer to restart. There is normally no reason to download
anything here by hand.

## What each release contains

| File | Purpose |
| --- | --- |
| `GSMSearch-Setup-<version>.exe` | The installer. Per-user, so no administrator rights are needed. |
| `latest.yml` | The update feed. Installed copies read this file to learn what the current version is. |
| `GSMSearch-Setup-<version>.exe.blockmap` | Lets an update download only the parts that changed rather than the whole installer. |

All three belong to every release. Without `latest.yml`, nothing updates.

## Notes

The installer is unsigned, so Windows SmartScreen warns on first run — *More info → Run
anyway*.

Issues go to the internal repository, not here.
