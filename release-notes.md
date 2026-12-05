## Cricket Tray v3.0.2

### Privacy-Minimal Usage Counter & Opt-Out Control
- Added an opt-out anonymous install & active-user counter backed by a dedicated Cloudflare Worker and D1 store. Each installation generates one random 32-character hex ID and sends only `(id, os, version)` at startup and every 6 hours — never IP addresses, user-agent strings beyond the app label, accounts, or match viewing history.
- Added a one-click **Share anonymous usage count** toggle (`telemetry_enabled`) in the Windows tray / right-click menu and in both the macOS Floating Score Bar context menu and menu bar dropdown so you can opt out anytime.

### CI & Release Asset Cleanup
- Retired the temporary `PakCricket-Windows.zip` legacy bridge upload now that Windows `v3.0.0+` builds fetch `CricketTray-Windows.zip` directly.
- Removed pre-split legacy tags (`V1.0`–`v2.9.1`) from the public `mabs7/cricket-tray` repository so public tags start cleanly at `v3.0.0`.

### Downloads
- **Windows:** Unzip `CricketTray-Windows.zip` and run `CricketTray.exe`.
- **macOS:** Unzip `CricketTray-Mac.zip` and open `CricketTray.app`.

The app remains unsigned, free, and API-key-free; upstream feed format changes can still interrupt updates while retaining the last reliable score.
