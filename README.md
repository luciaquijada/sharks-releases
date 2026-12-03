# Sharks · downloads

This repository hosts the releases of **Sharks**, a desktop app that starts your projects in one click, shows every terminal, tracks your hours on its own and gets you into focus.

It only holds the downloads and their release notes. The app's source code is not here.

- **Download:** [latest release](https://github.com/luciaquijada/sharks-releases/releases/latest)
- **Website:** [sharks-app.es/en](https://sharks-app.es/en/)
- **Privacy:** [sharks-app.es/en/privacy](https://sharks-app.es/en/privacy/)
- **Contact:** luciaquijada@quijadadev.es

## Which file do I need?

| Your computer | File |
| --- | --- |
| Mac · Apple silicon (M1 or later) | `Sharks-arm64.dmg` |
| Mac · Intel | `Sharks-x64.dmg` |
| Windows 10 / 11 (64-bit) | `Sharks-Setup.exe` |

Requires macOS 13 Ventura or later, or Windows 10 / 11 (64-bit).

Not sure which chip your Mac has? Open the Apple menu → About This Mac: it shows either *Chip: Apple M…* or *Processor: … Intel …*.

## Install

### macOS

1. Open the `.dmg` and drag Sharks to Applications.
2. The first time you open it, macOS asks whether you want to open an app downloaded from the internet. Click **Open**.

Sharks is signed with an Apple Developer ID certificate and notarized by Apple.

### Windows

1. Run `Sharks-Setup.exe`. It is not signed yet, so SmartScreen says «Windows protected your PC»: click **More info** → **Run anyway**.
2. Choose where to install it. No administrator rights needed, and Sharks installs for your user only.

Your data lives in `%APPDATA%\Sharks`, and uninstalling does not remove it.

## Verify your download

Each release lists the SHA-256 of its files. Compare it in Terminal:

```bash
shasum -a 256 ~/Downloads/Sharks-arm64.dmg
```

On Windows, in PowerShell:

```powershell
Get-FileHash $HOME\Downloads\Sharks-Setup.exe -Algorithm SHA256
```

To confirm that macOS recognises the app as notarized, after installing it:

```bash
spctl --assess -vv /Applications/Sharks.app
```

The output should end with `source=Notarized Developer ID`.

## Updates

Shortly after it opens, and then once a day, Sharks checks this repository for a newer version and shows a notice when there is one. It sends nothing about you or your computer: it only reads the public list of releases, and it only mentions a version that has an installer for your system. You can turn this off, or check by hand, in Settings → About.

## Reporting a problem

Write to luciaquijada@quijadadev.es. For security issues, see [SECURITY.md](SECURITY.md).
