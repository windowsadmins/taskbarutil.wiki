# Troubleshooting

## First moves

Three commands answer most questions before you start guessing.

```powershell
taskbarutil show
```

```powershell
taskbarutil list
```

```powershell
Get-Content "C:\ProgramData\ManagedUtilities\logs\$(Get-Date -Format 'yyyy-MM-dd')\taskbarutil.log" -Tail 40
```

`show` tells you what the config contains. `list` tells you what is actually on the
taskbar and whether a policy is active. The log tells you what the last runs did and
whether they failed.

## Raising verbosity

`--verbose` on any command prints its decisions to **stderr**: which resolver step matched,
each registry value written, each cache cleared, each process killed, each shortcut
created. Redirect stderr if you want to capture it.

```powershell
taskbarutil apply --verbose 2>&1 | Tee-Object apply.log
```

The file log always records at full detail — it starts at `DEBUG` and there is no verbosity
switch for it. `--verbose` does not change what it writes.

## Log locations

Logs live in a directory per day. Each entry lands in both files in that directory.

| Path | When |
|---|---|
| `C:\ProgramData\ManagedUtilities\logs\<yyyy-MM-dd>\` | Normal case |
| `%LOCALAPPDATA%\TaskbarUtil\logs\<yyyy-MM-dd>\` | When the shared directory was not writable |

| File | Contents |
|---|---|
| `taskbarutil.log` | `[yyyy-MM-dd HH:mm:ss] LEVEL message`, local time |
| `taskbarutil.log.1` … `.5` | Rolled generations of the above, `.1` newest; the active file rolls at 5 MB |
| `events.jsonl` | One JSON object per entry, shared with any sibling utility using the same root |

Day directories older than 30 days are deleted the first time a run logs. `list`, `find`
and `show` do not log at all, so an absent log file does not mean the tool never ran.

To read a specific day's text log across both possible roots:

```powershell
Get-ChildItem "C:\ProgramData\ManagedUtilities\logs", "$env:LOCALAPPDATA\TaskbarUtil\logs" -Filter taskbarutil.log -Recurse -ErrorAction SilentlyContinue
```

`events.jsonl` holds every tool that wrote into that day directory, so filter it by `tool`.
`ConvertFrom-Json` handles one line at a time.

```powershell
Get-Content "C:\ProgramData\ManagedUtilities\logs\$(Get-Date -Format 'yyyy-MM-dd')\events.jsonl" |
  ForEach-Object { $_ | ConvertFrom-Json } |
  Where-Object { $_.tool -eq 'taskbarutil' -and $_.level -in 'WARN','ERROR' } |
  Select-Object timestamp, level, invocation_id, message
```

`invocation_id` is a GUID per process, so it is what separates one `apply` run from another
in a file several runs and several tools have appended to.

---

## The taskbar did not change after `apply`

**Symptom.** `apply` reported success, Explorer restarted, taskbar came back unchanged or
with the stock pins.

| Cause | Check | Fix |
|---|---|---|
| `Version="1"` missing from a hand-edited XML | `taskbarutil show` and look at the root element | Restore the attribute; without it Windows ignores the whole file silently |
| The policy went to the GPO fallback path | `apply --verbose` prints "Policy set via DirectFileCopy" | Expected on GPO-managed machines; the layout is at `%LOCALAPPDATA%\Microsoft\Windows\Shell\LayoutModification.xml` and takes effect at sign-in |
| Group Policy is enforcing a different layout | `Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Explorer'` | Machine policy wins; change it at the source |
| `--no-restart` was used | Check the command | Sign out and back in, or run `apply` again without the flag |
| Pin identifiers do not resolve on this machine | `taskbarutil show` and check each `DesktopApplicationLinkPath` exists | Re-add the app on this machine, or use `--app-id`/`--uwp` |

That last one is the most common on fleets. A layout built on one machine can carry a
`%APPDATA%`-rooted link path that only exists in the building user's profile, or a
`%ProgramData%` path for an app not installed on the target. Explorer skips a pin it
cannot resolve without complaining.

## The taskbar disappeared and did not come back

**Symptom.** Desktop wallpaper and a cursor, no taskbar, no Start menu.

`apply` kills `explorer.exe` and relies on Windows relaunching the shell. That relaunch
only happens when Winlogon's `AutoRestartShell` watchdog is armed and owns the process
that was killed, which is not guaranteed from a login script. The tool anticipates this: it
polls for the taskbar window for 15 seconds, and if it has not appeared it starts
`explorer.exe` itself and waits another 15.

If you have arrived at a shell-less session anyway, the log will carry either
`explorer: taskbar did not reappear within 15 seconds; starting explorer.exe` or
`explorer: taskbar still missing 15 seconds after starting explorer.exe`.

Recover with Ctrl+Shift+Esc to open Task Manager, then File → Run new task →
`explorer.exe`. If that fails, sign out and back in.

To avoid it entirely in login-script contexts, use `--no-restart` and let the layout land
at the next sign-in.

## `Could not find '<app>'` — exit code 3

**Symptom.** `add` or `replace` cannot resolve the name.

```powershell
taskbarutil find <app>
```

`find` runs the same search `add` does and shows every candidate with its identifiers. If
`find` returns nothing:

| Cause | Fix |
|---|---|
| App has no Start Menu shortcut | Pin by AUMID with `--uwp` or by application ID with `--app-id` |
| The Store app lookup failed or timed out | The `Get-AppxPackage` step is given 15 seconds and fails silently; run `Get-AppxPackage *<name>*` by hand to get the package family name |
| The name does not match at a word boundary | The matcher requires a word boundary — `Code` will not match inside `Encoder`. Try the shortcut's actual name |

To build an AUMID by hand:

```powershell
Get-AppxPackage *terminal* | Select-Object Name, PackageFamilyName
```

Combine the package family name with the application id from its manifest as
`<PackageFamilyName>!<ApplicationId>`, then:

```powershell
taskbarutil add "Microsoft.WindowsTerminal_8wekyb3d8bbwe!App" --uwp
```

## The wrong app got pinned

**Symptom.** You asked for one app and a different one — its uninstaller, its
documentation shortcut, last year's version, or something unrelated — ended up in the
config.

The resolver ranks candidates rather than taking the first match, and demotes uninstallers,
documentation, non-executable targets and secondary editions. It is not infallible. Check
what it chose and pin the exact one:

```powershell
taskbarutil find <app> --verbose
```

Then bypass resolution entirely by giving the identifier directly:

```powershell
taskbarutil add "%ProgramData%\Microsoft\Windows\Start Menu\Programs\Vendor\App.lnk"
```

An **exact** name match is honoured ahead of every penalty, so requesting a marked edition
by its full shortcut name gets you exactly that.

## `remove` removed the wrong pin

The config lookup used by `remove`, `move`, `replace` and the `--before`/`--after` targets
is a substring match on the display name, link path or AUMID, and it takes the first hit.
`remove Code` will match `Visual Studio Code` and would match anything else containing
"code" that appears earlier in the list.

Use the full display name exactly as `show` prints it.

## `No layout config found.` — exit code 1

`apply`, `remove`, `move` and `replace` all require
`%LOCALAPPDATA%\TaskbarUtil\LayoutModification.xml` to exist. It is created by the first
successful `add`.

The path is per-user. A config built in an elevated session belonging to a different
account is a different file. This is the usual cause of "it worked when I tested it" —
check whose `%LOCALAPPDATA%` you are in.

## `Layout config is empty.` — exit code 1

The file exists but parsed to zero pins. Either every `add` failed, or the XML is
malformed, or the pin elements are not inside a recognised `TaskbarPinList` in the right
namespace. Compare against
[Layout XML Reference](Layout-XML-Reference#document-shape).

## Policy registry key is not writable

**Symptom.** `apply --verbose` prints
`Registry Policies path is locked (GPO-managed). Falling back to direct file copy.` and the
log carries a `WARN`.

This is handled, not broken. The XML is written to
`%LOCALAPPDATA%\Microsoft\Windows\Shell\LayoutModification.xml`, which Explorer reads at
sign-in. Two consequences: the layout does **not** apply live in the same reliable way, and
`reset` will skip the registry cleanup on the same machine for the same reason.

## `--allhomes` applied to fewer users than expected

**Symptom.** "Policy set for 2 user profile(s)" on a machine with dozens of profiles.

Working as designed. `--allhomes` can only write into hives loaded under `HKEY_USERS`,
which in practice means users with a current session. Profiles that exist on disk but are
signed out are skipped, and `--verbose` names each one it skipped.

Cover the rest by seeding the Default profile for future users and running a login script
for existing ones — see [Deployment At Scale](Deployment-At-Scale).

## `--allhomes` did nothing at all

Requires elevation. Writing under `HKEY_USERS\<SID>`, `C:\ProgramData` and
`C:\Users\Default` all need administrator or SYSTEM. Run it from an elevated shell and
check the log for `allhomes: failed for profile <SID>` lines.

## A `settings` change had no visible effect

| Cause | Check | Fix |
|---|---|---|
| A policy has locked the setting | `taskbarutil settings` shows `(locked by policy: ...)` | Change it at the policy source; the tool will not fight a GPO |
| Explorer has not re-read the value | — | `settings` does not restart Explorer; sign out and in, or restart Explorer |
| The setting does not exist on this build | The `Advanced` value is written regardless | `resume` and `copilot` correspond to features not present on every Windows 11 build |

Note that `--dry-run` is **not** honoured by `settings` — the write happens.

## Users keep re-pinning things and the layout reverts

Expected. Nothing enforces the layout continuously. The policy is read when Explorer builds
the taskbar; between rebuilds the user can pin and unpin freely.

For a locked layout, re-apply at logon and do not set `PinGeneration`. For a starting point
users may customise, apply once and never again. The middle ground — apply at every logon
*and* let users keep their pins — is not available, because the layout is `Replace`-only.

## `reset` did not restore the user's original pins

`reset` removes the policy, deletes the config, restores anything under
`%LOCALAPPDATA%\TaskbarUtil\backup`, and restarts Explorer. On a machine that only ever
used `apply`, that backup directory is empty — the code path that writes it is not reachable
from any command. So the taskbar comes back rebuilt from Windows' own defaults plus
whatever `.lnk` files remain in `User Pinned\TaskBar`, not from the state before your first
apply.

If preserving a user's original pins matters, capture them before you start:

```powershell
Copy-Item "$env:APPDATA\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar" "$env:USERPROFILE\taskbar-backup" -Recurse
```

## Running from a remote or non-interactive session

The tool assumes an interactive desktop session. `apply` restarts Explorer in the session
it runs in and waits for the `Shell_TrayWnd` window; there is no such window in a session
without a desktop. App resolution also spawns `powershell.exe` and makes COM calls into
`WScript.Shell` to read shortcuts.

Run it in the target user's own interactive session. If you must stage from elsewhere,
build the config, copy the XML into place, and let a login-time `apply` do the rest.

## Exit code summary

| Code | Meaning |
|---|---|
| `0` | Success, including no-ops such as adding an already-pinned app or any dry run |
| `1` | No config, empty config, no destination for `move`, invalid `settings` value, missing registry key, unhandled exception |
| `2` | Command line failed to parse |
| `3` | App not found, or a `--before` / `--after` / `<old>` target not in the config |

An unhandled exception writes an `ERROR` line plus the full exception text at `DEBUG` to
the log before printing to stderr, so a crash always leaves a trail.
