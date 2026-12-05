## Cricket Tray v3.0.3

### Security Hardening & Cleaner Portable Builds
- **Client & Self-Updater Hardening:**
  - Enforced hop-by-hop HTTPS domain verification (`allow_redirects=False`) across GitHub updater downloads and Cricbuzz score fetches before following any redirect.
  - Added SHA-256 re-verification before `Save-As` executable copying when the app folder is unwritable, and restricted updater error logs (`update-error.txt`) to validated staging directories.
  - Rejected `..` path segments in Cricbuzz links, sanitized upstream display strings (control characters and length bounds), validated release download URLs on the showcase site, and set owner-only `0o700`/`0o600` POSIX config/log permissions.
- **Smaller, Pinned Builds:** Removed the unused `lxml` dependency, updated pinned dependencies (`requests==2.34.2`, `Pillow==13.0.0`, `pyinstaller==6.22.3`), and locked the GitHub Actions release pipeline to least-privilege `contents: read` permissions with commit-SHA action pins.

### Privacy-First Anonymous Usage Counter (Inherited from v3.0.2)
- Optional anonymous install & active-user counter (random install ID, OS, app version, plus Cloudflare edge-derived country — never storing IP addresses or match viewing history), with a one-click **Share anonymous usage count** opt-out toggle in both macOS and Windows menus.

### Downloads
- **Windows:** Unzip `CricketTray-Windows.zip` and run `CricketTray.exe` (or click **↑ Update** inside `v3.0.0+`).
- **macOS:** Unzip `CricketTray-Mac.zip` and open `CricketTray.app`.

The app remains unsigned, free, and API-key-free; upstream feed format changes can still interrupt updates while retaining the last reliable score.
