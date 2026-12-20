# This repository has moved

`jarvis-graphify` is now developed and released in a single repository:

### → **https://github.com/drona-jarvis-org/jarvis_graphify**

Source, documentation, issues and releases all live there.

---

## Install

**macOS / Linux**
```bash
curl -fsSL https://raw.githubusercontent.com/drona-jarvis-org/jarvis_graphify/main/install.sh | bash
```

**Windows (PowerShell)**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/drona-jarvis-org/jarvis_graphify/main/install.ps1" -OutFile install.ps1; .\install.ps1
```

---

## Why

This repository existed only to publish public binaries while the code was
private. The code is public now, so there is nothing left for a second
repository to do — and two of them meant two READMEs drifting apart, and
downloads and stars splitting between them.

## What happens to the old releases

Releases `v1.0.0` through `v1.3.0` stay here and stay downloadable; this
repository is archived, not deleted, so nothing that already points at those
URLs breaks.

**Everything from `v1.4.0` onward is published on
[jarvis_graphify](https://github.com/drona-jarvis-org/jarvis_graphify/releases).**

The installers above always fetch the latest release from the new
repository. If you have an old `install.sh` cached locally, re-run the
one-liner to pick up the new download location.
