# Installation

## Supported platforms

| Item | Value | Source of the requirement |
|---|---|---|
| Operating system | Windows 11 | The `LayoutModification.xml` taskbar pin mechanism this tool uses |
| Minimum build checked | 22000 | `build/pkg/preinstall.ps1` warns below this |
| Target framework | `net10.0-windows10.0.22621.0` | `src/TaskbarUtil.csproj` |
| Architectures | `x64`, `arm64` | Release workflow publishes `win-x64` and `win-arm64` |
| Runtime dependency | none for released builds | Released binaries are self-contained, single-file, partially trimmed |

The MSI's preinstall script **warns** rather than fails when the build number is below
22000, so the package will install on Windows 10. That is not the same as working there.
Windows 10 builds its taskbar from a different pin store, and the `TaskbarPinList` policy
behaves differently — most notably, on Windows 10 the layout is not enforced the same way
and the `start2.bin` cache this tool deletes does not exist. Treat Windows 10 as
unsupported; nothing in the code special-cases it.

The tool exposes build detection internally (`IsWindows11` at build 22000, `Is24H2OrLater`
at build 26100) but no command currently branches on it. There is no per-build behaviour
to document.

## Install methods

### MSI (recommended for managed fleets)

Each release publishes `TaskbarUtil-x64-<version>.msi` and
`TaskbarUtil-arm64-<version>.msi`, built with
[cimipkg](https://github.com/windowsadmins/cimian-pkg).

```powershell
msiexec /i TaskbarUtil-x64-<version>.msi /qn
```

The package:

- installs `taskbarutil.exe` into `C:\Program Files\sbin` (the `install_location` in
  `build/pkg/build-info.yaml`)
- runs a preinstall script that checks the Windows build and reports any
  `StartLayoutFile` policy value already present under
  `HKCU\Software\Policies\Microsoft\Windows\Explorer`
- runs a postinstall script that appends `C:\Program Files\sbin` to the **machine** `PATH`
  if it is not already there

Because `PATH` is set at machine scope in postinstall, existing shells will not see it.
Open a new shell, or call the full path, before assuming the install failed.

### NuGet package

The same release also publishes `TaskbarUtil-x64-<version>.nupkg` and
`TaskbarUtil-arm64-<version>.nupkg`, produced by `cimipkg --nupkg` from the same staging
directory as the MSI. These carry the identical payload and metadata and exist for
package managers that consume nupkg rather than MSI.

### Standalone zip

`taskbarutil-x64.zip` and `taskbarutil-arm64.zip` contain just `taskbarutil.exe`. Extract
it anywhere and run it. Nothing is added to `PATH` and no scripts run.

```powershell
Expand-Archive taskbarutil-x64.zip -DestinationPath "C:\Program Files\sbin"
```

### winget

Not published. There is no winget manifest in the repository.

### Build from source

See [Development](Development) for the full build. The short version:

```powershell
git clone https://github.com/windowsadmins/taskbarutil
```

```powershell
.\build.ps1
```

`build.ps1` with no switches publishes both architectures, builds MSI and nupkg via
cimipkg, and zips the binaries into `release\`.

## Code signing

**Released artifacts are unsigned.** The GitHub Actions release workflow builds on a
hosted runner with no certificate and says so in the release notes. If your environment
requires signed binaries — and for anything writing policy registry keys it should — sign
the extracted `taskbarutil.exe` and then the MSI with your own certificate before
distribution.

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /n "Your Certificate Name" taskbarutil.exe
```

The local `build.ps1` can sign during the build. It auto-detects a certificate unless you
pass `-NoSign`, resolving in this order: an explicit `-Thumbprint` or `CERT_THUMBPRINT`;
a CN from `-CertificateName`, `TASKBARUTIL_CERT_CN` or `ENTERPRISE_CERT_CN`; a subject
from `TASKBARUTIL_CERT_SUBJECT` or `ENTERPRISE_CERT_SUBJECT`; a subject containing
Enterprise / Intune / Corporate / Organization; then any valid code-signing certificate.
It locates `signtool.exe` on `PATH`, via `SIGNTOOL_PATH` or `SIGNTOOL`, or under the
Windows Kits 10 `bin` directory.

## Verification

Confirm the binary is on `PATH` and runnable:

```powershell
taskbarutil --version
```

Confirm it can read the shell state — `list` touches no policy and needs no elevation:

```powershell
taskbarutil list
```

A fresh install with no config yet reports no layout:

```powershell
taskbarutil show
```

## Elevation

| Operation | Elevation |
|---|---|
| `list`, `find`, `show` | none |
| `add`, `remove`, `move`, `replace` | none — writes only into `%LOCALAPPDATA%` |
| `settings <name> <value>` | none — writes `HKCU` Explorer\Advanced |
| `apply` | none for the plain `HKCU` path; **required** for `--allhomes` |
| `reset` | none for the current user |

`apply` without `--allhomes` writes to the current user's own `HKCU` policy key, which an
unprivileged user can normally do. The one case where it cannot is a machine where Group
Policy owns `HKCU\Software\Policies\Microsoft\Windows\Explorer`; the tool detects the
`UnauthorizedAccessException` and falls back to writing the XML directly into
`%LOCALAPPDATA%\Microsoft\Windows\Shell\LayoutModification.xml`. See
[Configuration](Configuration).

`apply --allhomes` writes into other users' hives under `HKEY_USERS` and copies files into
`C:\ProgramData` and `C:\Users\Default`, so it must run elevated (as an administrator or
as SYSTEM).

## Uninstall

Remove the policy first, from a session belonging to each affected user, so the taskbar
returns to its default:

```powershell
taskbarutil reset
```

Then remove the package:

```powershell
msiexec /x TaskbarUtil-x64-<version>.msi /qn
```

Uninstalling the MSI does not clean up per-user state. If you skipped `reset`, these are
left behind and must be removed by hand:

| Leftover | Path |
|---|---|
| Layout config | `%LOCALAPPDATA%\TaskbarUtil\LayoutModification.xml` |
| Pin backup | `%LOCALAPPDATA%\TaskbarUtil\backup\` |
| Fallback layout | `%LOCALAPPDATA%\Microsoft\Windows\Shell\LayoutModification.xml` |
| Policy values | `HKCU\Software\Policies\Microsoft\Windows\Explorer` → `StartLayoutFile`, `LockedStartLayout` |
| Shared layout (`--allhomes`) | `C:\ProgramData\TaskbarUtil\LayoutModification.xml` |
| Default-profile layout (`--allhomes`) | `C:\Users\Default\AppData\Local\Microsoft\Windows\Shell\LayoutModification.xml` |
| Logs | `C:\ProgramData\ManagedUtilities\logs\<yyyy-MM-dd>\` day directories (or `%LOCALAPPDATA%\TaskbarUtil\logs\`); they age out on their own after 30 days |

The postinstall `PATH` entry is also not removed on uninstall.
