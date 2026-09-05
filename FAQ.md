# FAQ

### Why do I have to run `apply`? dockutil doesn't need a second step.

Because macOS lets dockutil write the Dock's actual state and Windows 11 does not.
Microsoft removed the shell verbs for pinning and unpinning taskbar items, and the live pin
state lives in two undocumented binary caches. The one supported route left is the layout
policy: write a `LayoutModification.xml`, point `StartLayoutFile` at it, set
`LockedStartLayout`, and make Explorer rebuild. `add` and friends author the file; `apply`
performs that deployment.

The upside is that batching costs nothing. Ten `add` calls followed by one `apply` means
one shell restart, where dockutil needs `--no-restart` on all but the last.

### Can I add one pin without disturbing the user's existing pins?

No. The layout is written with `PinListPlacement="Replace"`, so the file becomes the whole
taskbar, and `apply` deletes the `Taskband` registry subtree and `start2.bin` to force the
rebuild. Anything the user pinned themselves is gone afterwards.

This is a Windows 11 constraint, not a design choice in the tool. If preserving user pins
matters, apply once as a starting point and never again.

### Why did the taskbar vanish for ten seconds?

`apply` kills `StartMenuExperienceHost`, `ShellExperienceHost` and `explorer.exe` to force
a rebuild against the new policy. Five to fifteen seconds of no taskbar is normal. Use
`--no-restart` and let it land at the next sign-in if that is unacceptable in your context.

### Does `--allhomes` work the same as dockutil's?

No, and this is the difference most likely to cost you a rollout. dockutil edits each
user's plist on disk whether or not they are logged in. `taskbarutil apply --allhomes` can
only write into hives loaded under `HKEY_USERS`, which in practice means users with a
current session. It skips everyone else and reports the count it actually reached.

It compensates by always copying the layout into the Default profile, so profiles created
*after* that point inherit it. Existing, signed-out profiles get nothing. See
[Deployment At Scale](Deployment-At-Scale).

### How do I set the taskbar for users who don't exist yet?

Put the layout in `C:\Users\Default\AppData\Local\Microsoft\Windows\Shell\LayoutModification.xml`.
`apply --allhomes` does this for you, or copy the file there yourself at image time. No
policy key, no login script, no shell restart.

### Does this work on Windows 10?

Not supported. The MSI's preinstall warns below build 22000 rather than blocking, so it
will install, but Windows 10 builds its taskbar from a different pin store and the
`start2.bin` cache this tool clears does not exist there. Nothing in the code special-cases
Windows 10.

### Do I need to be an administrator?

Only for `apply --allhomes`. Everything else writes to the user's own `%LOCALAPPDATA%` and
`HKCU`. The exception is a GPO-managed machine where `HKCU\Software\Policies\...\Explorer`
is not writable — the tool detects that and falls back to writing the XML into
`%LOCALAPPDATA%\Microsoft\Windows\Shell\`, which lands at sign-in rather than live.

### What's the difference between `find` and `list`?

`find` searches **installed apps** — the built-in table, the Start Menu, and Appx packages
— and prints identifiers you could pin. `list` shows what is **currently on the taskbar**.
dockutil's `--find` searches the Dock, so the name is a false friend; the closest
equivalent to `dockutil --find` here is reading `taskbarutil show`.

### Why did it pin the uninstaller / the documentation / last year's version?

Older behaviour, now fixed, and the fix is worth knowing about. Start Menu shortcuts are
scored rather than taken in enumeration order: word-boundary matching (so `Code` no longer
matches inside `Encoder`), a penalty for names containing uninstall / documentation /
demo / trial and similar markers, a penalty for shortcuts targeting a document or URL
rather than an executable, and a version-aware tie-break so `2026` beats `2024` and
`17.1v1` beats `17.0v3`.

If it still picks wrong, run `find` to see the candidates and then pin the exact identifier
with a full `.lnk` path, `--uwp`, or `--app-id`.

### How do I pin a Store app whose name the resolver doesn't know?

Get the package family name, combine it with the application id from the manifest, and pass
it with `--uwp`:

```powershell
Get-AppxPackage *terminal* | Select-Object Name, PackageFamilyName
```

```powershell
taskbarutil add "Microsoft.WindowsTerminal_8wekyb3d8bbwe!App" --uwp
```

### Can the user unpin what I deployed?

By default, no — the layout replaces the pin list and nothing marks it as user-modifiable.
Adding `PinGeneration="1"` to `CustomTaskbarLayoutCollection` in the XML changes that. There
is no CLI flag for it; hand-edit the file. The parser preserves it across subsequent
`add`/`remove`/`move`/`replace` rewrites, and `show` reports it as `AllowUserUnpin`.

### Is there an equivalent of dockutil's spacers, stacks, or the "others" section?

No. The Windows 11 taskbar has no spacer tile, no folder stacks and no second section under
a divider. Nor is there a per-pin custom label — the layout schema has nowhere to store
one, so names are derived from the identifier.

### Why does `show` display a different name than the one I typed?

Display names are not stored in the XML; the schema has no field for them. On read they are
reconstructed from the identifier — matched against the built-in app table, or derived from
the shortcut filename, or parsed out of an AUMID
(`Microsoft.WindowsTerminal_8wekyb3d8bbwe!App` becomes `WindowsTerminal`). The identifier,
which is what actually matters, is unchanged.

### `reset` didn't bring back the pins the user had before. Why?

`reset` removes the policy, deletes the config, restores anything in
`%LOCALAPPDATA%\TaskbarUtil\backup`, and restarts Explorer. On a machine that only ever ran
`apply`, that backup is empty — the code that writes it belongs to a direct shortcut-writing
path that no command currently invokes. So Explorer rebuilds from its own defaults, not
from the pre-apply state. Copy `User Pinned\TaskBar` yourself first if that state matters.

### Where are the logs?

In a directory per day: `C:\ProgramData\ManagedUtilities\logs\<yyyy-MM-dd>\`, falling back
to `%LOCALAPPDATA%\TaskbarUtil\logs\<yyyy-MM-dd>\` when the shared directory is not
writable — typically for an unelevated user. Each day directory holds `taskbarutil.log`,
whose lines are `[yyyy-MM-dd HH:mm:ss] LEVEL message` in local time and which rolls at
5 MB through five generations (newest as `.1`), plus `events.jsonl` carrying the same
entries as one JSON object per line. Day directories older than 30 days are deleted
automatically. `list`, `find` and `show` log nothing.

### Are the released binaries signed?

No. They are built on a GitHub-hosted runner with no certificate, and the release notes say
so. Sign them with your own certificate before fleet distribution — the notes carry the
`signtool` commands, and `build.ps1` can sign during a local build.

### Can I run this over SSH or from a remote session?

Not reliably. `apply` restarts Explorer in the session it runs in and waits for the
`Shell_TrayWnd` window, which does not exist in a session without a desktop. App resolution
also spawns `powershell.exe` and calls COM to read shortcuts. Build the config wherever you
like, but let an `apply` run in the target user's own interactive session.

### Is the layout enforced continuously?

No. There is no service, agent or scheduled task. The policy is read when Explorer builds
the taskbar; between rebuilds the user can pin and unpin freely. Enforcement means
re-applying at logon, which costs a shell restart each time and wipes their customisations.
