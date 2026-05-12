# Gyon Terminal — Beta releases

Public distribution channel for the **Gyon Terminal** macOS beta DMGs. The source code lives in a separate private repo.

## Install

1. Download the latest `.dmg` from the [Releases](../../releases) tab.
2. Open the DMG and drag `Gyon Terminal.app` to `/Applications`.
3. Bypass Gatekeeper (the build is unsigned):
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Gyon Terminal.app"
   open "/Applications/Gyon Terminal.app"
   ```
4. Subsequent updates: the running app shows a toast when a new beta is published; click **Download**, drag the new `.app` over the old one, re-run `xattr`.
