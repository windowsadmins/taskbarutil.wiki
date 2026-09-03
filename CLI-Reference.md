# CLI Reference

```text
taskbarutil [command] [options]
```

TaskbarUtil is built on `System.CommandLine`. Unmatched tokens are an error, typo
correction and `--help` on every subcommand are available, and the parse directives
(`[parse]`, `[suggest]`) that library provides are enabled.

## Commands at a glance

| Command | Arguments | Touches the taskbar? | Needs elevation |
|---|---|---|---|
| [`list`](#list) | — | reads only | no |
| [`find`](#find) | `<query>` | no | no |
| [`add`](#add) | `<app>` | no — edits the config | no |
| [`remove`](#remove) | `<app>` | no — edits the config | no |
| [`move`](#move) | `<app>` | no — edits the config | no |
| [`replace`](#replace) | `<old> <new>` | no — edits the config | no |
| [`show`](#show) | — | no | no |
| [`settings`](#settings) | `[setting] [value]` | yes, immediately | no |
| [`apply`](#apply) | — | **yes** | only with `--allhomes` |
| [`reset`](#reset) | — | **yes** | no |

The split matters. `add`, `remove`, `move` and `replace` change
`%LOCALAPPDATA%\TaskbarUtil\LayoutModification.xml` and nothing else — the screen does not
change and each of them says so by printing a reminder to run `apply`. This is unlike
dockutil, where `--add` takes effect as soon as the Dock reloads.

## Global options

| Option | Alias | Effect |
|---|---|---|
| `--verbose` | `-v` | Extra diagnostics on **stderr**: resolution decisions, each registry write, each cache clear, each shortcut created |
| `--dry-run` | — | Print what would happen and exit without writing anything |
| `--version` | — | Print the version and exit |
| `--help` | `-h` | Help for the root command or any subcommand |

`--dry-run` is honoured by `add`, `remove`, `move`, `replace`, `apply` and `reset`. It has
no effect on the read-only commands, and **`settings` does not honour it** — a `settings`
write happens regardless.

## Exit codes

| Code | Meaning | Where it comes from |
|---|---|---|
| `0` | Success, including the no-op cases (adding an app that is already pinned, a dry run) | default |
| `1` | Usage or state error: no config file, empty config, no destination given to `move`, an unknown or invalid `settings` value, a registry key that does not exist, an unhandled exception | set explicitly by each command |
| `2` | Command-line parse failure | `System.CommandLine` |
| `3` | Not found: an app that cannot be resolved, or a `--before`/`--after`/`old` target that is not in the config | set explicitly by each command |

An unhandled exception is logged to the file log with its full text and then printed to
stderr, exiting `1`.

---

## `list`

Lists what is on the taskbar now. Two sections, and understanding why there are two is
the point of the command.

```powershell
taskbarutil list
```

The first section, **Taskbar Items (from shortcuts)**, enumerates the `.lnk` files in
`%APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar`, resolving each
shortcut's target through `WScript.Shell`. This is the legacy pin folder. It is sorted by
display name, **not by taskbar order** — Windows keeps the order in a binary registry
value, not in the folder.

The second section, **Policy layout (active)**, appears only when a policy is in force. It
reads the XML that `StartLayoutFile` points at (falling back to the tool's own config
path) and lists its pins in file order, which *is* the on-screen order.

The trailing count reports the policy pin count when a policy is active and the shortcut
count otherwise.

The closest dockutil equivalent is `dockutil --list`, with the caveat that dockutil reads
one authoritative plist while this reads two partially-overlapping sources.

## `find`

Searches for an installed app and prints every identifier that could be used to pin it.

```powershell
taskbarutil find chrome
```

| Option | Values | Default | Effect |
|---|---|---|---|
| `--type` | `desktop`, `uwp`, `all` | `all` | Filter results by pin type |

Results are ordered by confidence, best first. Each result prints the type, the display
name, and whichever of `Link`, `AppID`, `AUMID` and `Exe` apply. Run this before `add`
whenever a name is ambiguous — it shows you exactly what `add` would choose, because
`add` takes the top result of the same search. See
[Architecture](Architecture#app-name-resolution) for how the ranking works.

```powershell
taskbarutil find terminal --type uwp
```

## `add`

Appends or inserts a pin into the layout config. Does not change the taskbar.

```powershell
taskbarutil add "Google Chrome"
```

| Argument | Meaning |
|---|---|
| `<app>` | App name, `.lnk` path, `.exe` path, or AppUserModelID |

| Option | Alias | Effect |
|---|---|---|
| `--position <n>` | `-p` | Insert at 1-based position `n` |
| `--before <app>` | — | Insert immediately before an app already in the config |
| `--after <app>` | — | Insert immediately after an app already in the config |
| `--uwp` | — | Treat `<app>` verbatim as an AppUserModelID, skipping resolution |
| `--app-id` | — | Treat `<app>` verbatim as a DesktopApplicationID, skipping resolution |

Without `--uwp` or `--app-id`, `<app>` goes through the resolver. If nothing resolves, the
command prints a pointer to `find` and exits `3`.

A position out of range does not error — `AddPin` appends when the index is negative or
past the end. `--position 1` puts an item first.

Duplicates are a no-op: if a pin with the same display name or the same XML identifier is
already present, the command reports it and exits `0` without writing.

```powershell
taskbarutil add "Notepad" --position 2
```

```powershell
taskbarutil add "Windows Terminal" --after "File Explorer"
```

```powershell
taskbarutil add "Microsoft.WindowsTerminal_8wekyb3d8bbwe!App" --uwp
```

```powershell
taskbarutil add "Microsoft.Windows.Explorer" --app-id
```

`--before` and `--after` fail with exit `3` if the named target is not already in the
config. Order your `add` calls accordingly, or use `--position`.

## `remove`

Removes a pin from the layout config. Does not change the taskbar until `apply`.

```powershell
taskbarutil remove "Notepad"
```

The match is deliberately loose — see [matching rules](#how-apps-are-matched-in-the-config)
below. On no match the command prints the current pin list to stderr and exits `3`. With
no config file at all it exits `1`.

## `move`

Reorders an existing pin in the config.

```powershell
taskbarutil move "Microsoft Edge" --position 1
```

| Option | Alias | Effect |
|---|---|---|
| `--position <n>` | `-p` | Move to 1-based position `n` |
| `--before <app>` | — | Move immediately before another pin |
| `--after <app>` | — | Move immediately after another pin |

Exactly one destination is required; with none, the command exits `1`. `--before` and
`--after` compensate for the index shift when the moved item currently sits earlier in the
list than its target, so the result reads the way you would expect from the flag name.
The final index is clamped into range.

```powershell
taskbarutil move "Windows Terminal" --before "Microsoft Edge"
```

## `replace`

Swaps one pin for another while keeping its position. This is the equivalent of dockutil's
`--replacing`, and unlike dockutil's it is its own verb rather than a modifier on `--add`.

```powershell
taskbarutil replace "Notepad" "Visual Studio Code"
```

| Argument | Meaning |
|---|---|
| `<old>` | Pin currently in the config |
| `<new>` | Replacement — resolved the same way `add` resolves |

| Option | Effect |
|---|---|
| `--uwp` | Treat `<new>` as an AppUserModelID |
| `--app-id` | Treat `<new>` as a DesktopApplicationID |

Exits `3` if `<old>` is not in the config or `<new>` cannot be resolved, and `1` if there
is no config at all.

## `show`

Prints the config path, the pin count, the `AllowUserUnpin` state, a numbered summary of
the pins with their XML identifiers, and then the raw XML.

```powershell
taskbarutil show
```

This is the command to run before `apply` and the first thing to paste into a bug report.

## `settings`

Shows or changes the visibility of the built-in taskbar items. This has no dockutil
counterpart at all — it is Windows shell configuration, not pin management — and it is the
only command that takes effect without `apply`.

```powershell
taskbarutil settings
```

With no arguments it prints every setting, its current value, and either the accepted
values or a note that a policy has locked it.

| Setting | Values | Registry value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` |
|---|---|---|
| `search` | `hidden`, `icon`, `icon-label`, `box` | `SearchboxTaskbarMode` |
| `taskview` | `off`, `on` | `ShowTaskViewButton` |
| `widgets` | `off`, `on` | `TaskbarDa` |
| `resume` | `off`, `on` | `ShowResumeButton` |
| `copilot` | `off`, `on` | `ShowCopilotButton` |
| `chat` | `off`, `on` | `TaskbarMn` |

All six are written as `DWORD` to the `Advanced` key above. Four of them can be overridden
by a policy elsewhere; when such a policy value is present the tool reports it rather than
pretending its own write will win:

| Setting | Policy value it checks (in `HKLM` then `HKCU`) |
|---|---|
| `taskview` | `Software\Policies\Microsoft\Windows\Explorer` → `HideTaskViewButton` |
| `widgets` | `SOFTWARE\Policies\Microsoft\Dsh` → `DisableWidgetsBoard` |
| `copilot` | `Software\Policies\Microsoft\Windows\WindowsCopilot` → `TurnOffWindowsCopilot` |
| `chat` | `Software\Microsoft\Windows\CurrentVersion\Policies\Explorer` → `ChatIcon` |

Reading one setting:

```powershell
taskbarutil settings search
```

Writing one:

```powershell
taskbarutil settings widgets off
```

`on`/`true`/`1`/`show`/`yes` all mean 1, and `off`/`false`/`0`/`hide`/`no` all mean 0. For
`search`, the numeric forms `0`–`3` are accepted alongside the names. An invalid value
exits `1`.

Settings changes may not appear until Explorer restarts. `settings` does not restart it.

## `apply`

Deploys the config as local policy and rebuilds the taskbar. This is the only command that
changes what the user sees.

```powershell
taskbarutil apply
```

| Option | Effect |
|---|---|
| `--no-restart` | Set the policy but leave Explorer alone; the layout lands at next sign-in |
| `--allhomes` | Apply to every user profile on the machine, plus the Default profile — **requires elevation** |

What a plain `apply` does, in order:

1. Reads the config; exits `1` if it is missing or has no pins.
2. Writes `StartLayoutFile` (`REG_EXPAND_SZ`, the config path) and `LockedStartLayout`
   (`DWORD` 1) to `HKCU\Software\Policies\Microsoft\Windows\Explorer`. If that key is
   GPO-locked it falls back to copying the XML to
   `%LOCALAPPDATA%\Microsoft\Windows\Shell\LayoutModification.xml` and reports which
   method it used.
3. Unless `--no-restart`, kills `StartMenuExperienceHost` and `ShellExperienceHost`, waits
   two seconds, deletes `start2.bin`, deletes the `Taskband` registry subtree, kills
   `explorer.exe`, and waits up to 15 seconds for the taskbar window to reappear. If it
   does not, it launches `explorer.exe` itself and waits another 15 seconds.

Expect the desktop to be without a taskbar for roughly 5–15 seconds.

`--no-restart` is the counterpart of `dockutil --no-restart`, and the reasons to use it are
the same: you are making several changes in a row, or you are running in a context where
tearing down the shell is unacceptable.

```powershell
taskbarutil apply --no-restart
```

`--allhomes` is modelled on `dockutil --allhomes` but behaves differently in one respect
that will bite you if you assume otherwise: **it skips any profile whose hive is not
loaded in `HKEY_USERS`**, which in practice means it only reaches users who are currently
signed in. It reports how many profiles it applied to. It also always copies the XML into
the Default profile so future first logons pick it up. See
[Deployment At Scale](Deployment-At-Scale).

```powershell
taskbarutil apply --allhomes
```

## `reset`

Removes the policy and restores the stock taskbar.

```powershell
taskbarutil reset
```

| Option | Effect |
|---|---|
| `--no-restart` | Do everything except restart Explorer |

In order: delete `StartLayoutFile` and `LockedStartLayout` (and the policy key itself if it
is then empty); delete the fallback
`%LOCALAPPDATA%\Microsoft\Windows\Shell\LayoutModification.xml` if present; delete the
layout config; restore any backed-up pin shortcuts and the `Favorites` /
`FavoritesResolve` binary values from `%LOCALAPPDATA%\TaskbarUtil\backup` and delete the
backup directory; restart Explorer.

`reset` is per-user and has no `--allhomes`. To undo an `--allhomes` apply you must run
`reset` in each affected user's session, or remove the policy values from each hive by
other means.

---

## How apps are matched in the config

`remove`, `move`, `replace` and the `--before`/`--after` targets all use the same lookup,
which returns the **first** pin satisfying any of:

- display name equals the argument, case-insensitively
- display name contains the argument, case-insensitively
- `DesktopApplicationLinkPath` contains the argument
- `DesktopApplicationID` equals the argument
- `AppUserModelID` contains the argument

The substring rules make short arguments dangerous: `taskbarutil remove Code` will match
`Visual Studio Code`, and would match anything else containing "code" that happened to be
listed first. Use the full display name as printed by `show`. Note that this config lookup
is a plain substring test — it is *not* the word-boundary-aware ranking used when
resolving an app name against the Start Menu.

`add --dry-run` and `remove --dry-run` use a slightly different (contains-only) match for
their preview, so a dry run can report a match that the real command resolves the same way
but through a different code path. Trust `show` over either.
