<!-- Hero Banner -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/2c485a678138c6a5b785d5e3.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1fdc5b64d445bdf4386f9c09.png" />
    <img alt="GTA 6 CyberLeek Launcher hero banner" src="https://designreadme.top/assets/1fdc5b64d445bdf4386f9c09.png" width="100%" />
  </picture>
</p>

<div align="center">

# GTA 6 CyberLeek Launcher

**Ready PC Port - November 2026 Xbox Build**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/99315052fbd4b6795768dbf9.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/848d0167a26ed7972f26c32a.png" />
      <img alt="Download the package" src="https://designreadme.top/assets/848d0167a26ed7972f26c32a.png" width="640" height="200" />
    </picture>
  </a>
</p>

</div>

<!-- Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/dbbf4e37abcd197dfb9c9ca0.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/3895b6231fddc8eeda0e36d6.png" />
    <img alt="" src="https://designreadme.top/assets/3895b6231fddc8eeda0e36d6.png" width="100%" />
  </picture>
</p>

## `$ what-it-does`

`launcher/GTA6Launcher.exe` is the single file a player runs. It reads the tree beside it, chooses a profile, and hands control to the port runtime. Every other file in the package exists because this one points at it.

It refuses work as readily as it does it. An unlinked tree stops the start, a missing port runtime stops the start, and a build ID that disagrees with the tree stops the start. Each refusal prints a named line and exits with a code, so a broken install is diagnosed before anything loads rather than after.

Nothing user-facing is written into `build/`. Profiles, saves and logs live under `%APPDATA%\CyberLeek\GTA6\`, which keeps the archive byte-identical and makes a reinstall cost nothing except time.

## `$ checks-before-start`

A start runs eight stage lines in order: `tree`, `parts`, `runtime`, `profile`, `shader`, `input`, `port`, `ready`. Each stage passes quietly or prints why it stopped.

The full pass takes 9 seconds on a warm shader cache and covers thirteen archive parts, the port files beside them and whichever profile was named on the command line. That is cheap insurance against a download that truncated quietly.

`BUILD READY` appears only after the eighth line. When it never appears, the last line printed names the stage that refused, and that name is the first thing worth reading.

## `$ setup`

1. Download the archive with the Download button at the top of this page.
2. Extract it into `GTA6-CyberLeek` on a volume with 224 GB free. Avoid `Program Files`; the launcher writes next to the tree and elevation only gets in the way.
3. Run `install.exe` from the package root, then start `launcher/GTA6Launcher.exe`.

The installer links the thirteen parts where the port expects them and drops a default profile. It does not touch the archive itself, and rerunning it over an existing tree is safe.

## `$ first-run`

The first start compiles shaders and takes 2.4 minutes. Later starts reuse the cache and settle near 9 seconds, so do not judge boot time by the first one.

Leave the terminal window visible during that first run. The stage lines scroll there, and if something is missing it is named at once instead of after a black screen.

The default profile lands at 1080p with high textures. Change one setting per start during the first hour, never several, or you lose track of which change moved the frame time.

## `$ panel`

`INSERT` opens the config panel over the game. It holds three tabs: `Modules` for port and overlay state, `Profiles` for saving and loading, `Status` for the build ID, port ID and launcher version.

The panel does not pause the build. Open it standing still, or in a menu, unless you enjoy walking into a wall.

`END` closes it. Closing the panel writes any profile change to disk immediately, so there is no save button to forget.

## `$ profiles`

A profile is a small JSON file, 4 KB at defaults, holding resolution, texture quality, frame cap, input mode and language. One file per profile, one profile per start.

Profiles are copied by hand between machines. Nothing is synced, nothing is uploaded, and two installs never share a folder.

`F2` cycles the profiles in the folder. The name shows in the terminal header for as long as the profile is active, which is the fastest way to notice you loaded the wrong one.

## `$ status-lines`

The terminal header carries four values: build ID, port ID, launcher version and active profile. Check them before reporting anything.

A build ID of `1.0.2.1` and a port ID starting with `0.9` belong together. A mismatch means files from different downloads were mixed in one folder, and no amount of setting changes will fix that.

The header is also the cheapest proof that the right profile loaded. If the name is not the one you picked, stop and pick again.

## `$ storage`

The archive is 209 GB across thirteen uneven parts, and extraction needs 224 GB free before the installer runs. Keep 20 GB of headroom after that for the shader cache, which grows to 3.1 GB once the first boot finishes.

Saves are 6 MB and logs 34 KB, both outside the tree. A part that fails verification is re-fetched alone, so a flaky line costs one part rather than the whole download.

Free space on the target volume matters more than raw speed. A full disk turns linking into a mid-run failure with a stage name you will not enjoy reading.

## `$ hardware`

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| Storage | 224 GB free | 260 GB on NVMe |
| Runtime | .NET Desktop Runtime 8 | .NET Desktop Runtime 8 |
| DirectX | Feature level 12_0 | Feature level 12_1 |
| RAM | 16 GB | 32 GB |
| GPU | GTX 1660 / RX 5500 XT | RTX 3060 / RX 6600 XT |
| VRAM | 8 GB | 10 GB |
| CPU | Core i5-10400 / Ryzen 5 3600 | Core i7-12700 / Ryzen 7 5800X |
| Display | 1920 x 1080 | 2560 x 1440 |

Eight gigabytes of VRAM is the floor, not a suggestion. Under it the launcher still starts, but high textures push the frame time past 22 ms on the first drive down Ocean Drive.

## `$ input`

| Action | Key |
| :--- | :--- |
| Open config panel | `INSERT` |
| Performance overlay | `F1` |
| Cycle profile | `F2` |
| Quick save | `F3` |
| Toggle input mode | `F4` |
| Reload tree | `F5` |
| Hide overlay | `F6` |
| Screenshot | `F7` |
| Toggle frame cap | `F8` |
| Exit | `END` |

Hotkeys reach the launcher only while the game window has focus. A key that looks dead is usually a key pressed while the log window was in front.

## `$ port`

The port runtime is 85 MB and translates rather than simulates: Direct3D for drawing, Win32 devices for input. There is no emulated console inside it, which is why it fits in less space than a single texture pack.

Borderless windowed is the default presentation mode. Exclusive fullscreen exists but fights with the overlay, so switch only if the compositor misbehaves on your card.

Shader compilation happens once per driver change. Update the driver and the 2.4 minute first boot returns, unchanged and unavoidable.

## `$ contents`

| Item | Path | Size |
| :--- | :--- | :--- |
| Archive tree | `build/` | 209 GB in 13 uneven parts |
| Port runtime | `port/` | 85 MB |
| Launcher | `launcher/` | 12 MB |
| Default profile | `launcher/profiles/default.json` | 4 KB |
| Diagnostics | `docs/` | 26 KB |
| Installer | `install.exe` | 3 MB |

These six items are the whole package. Nothing else ships, and nothing else is downloaded later.

## `$ tree`

```text
GTA6-CyberLeek/
├── build/
├── port/
├── launcher/
│   ├── GTA6Launcher.exe
│   └── profiles/
├── docs/
└── install.exe
```

`build` is the archive, `port` the runtime, `launcher` the executable and profile templates. Only `build` is large, and only `build` stays untouched by everything you do.

## `$ diagnostics`

`F1` brings up frame time, VRAM use and a graph of the last few seconds. It costs a little performance and is meant for short checks, not for whole sessions.

Logs go to `%APPDATA%\CyberLeek\GTA6\logs`, one file per start, 34 KB typical. Attach the file when reporting stutter; a screenshot of the overlay shows the symptom but not the cause.

## `$ fixes`

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `BUILD READY` never appears | Stage line names a failure | Read the last line, fix that stage |
| Launcher exits instantly | Tree not linked | Run `install.exe` again |
| Header shows the wrong profile | `F2` cycled too far | Cycle back, or pick by name |
| Frame time above 20 ms | Textures above VRAM | Drop to medium, then low |
| Panel opens over the game | Normal | Close with `END` |
| Log file missing | Start aborted before logging | Check the terminal output instead |
| Part fails verification | Truncated download | Re-fetch that part only |
| Two profiles, same name | Duplicate JSON | Delete the older file |

Confirm the three header values before opening a bug. If the build ID and port ID disagree, the install is at fault and the settings are innocent.

## `$ answers`

<details>
<summary><strong>Does the launcher touch the registry?</strong></summary>

No. The tree, the AppData profile folder and nothing else.

</details>

<details>
<summary><strong>Can I run the game without it?</strong></summary>

Not usefully. The port needs the profile and the linked paths the launcher writes.

</details>

<details>
<summary><strong>Why does it refuse to start?</strong></summary>

A stage failed. The refusal names which one, which is the point of it.

</details>

<details>
<summary><strong>Can two installs share a profile folder?</strong></summary>

Yes, if you copy the JSON across. Nothing is locked to a machine.

</details>

<details>
<summary><strong>Does it phone home?</strong></summary>

No. No account, no telemetry, no update check.

</details>

<details>
<summary><strong>Is the executable signed?</strong></summary>

No. An unsigned binary from a leak raises a flag somewhere; that is a signature gap, not an infection.

</details>

## `$ version-notes`

- **0.9.4** — Stage lines split into eight named checks, exit codes per stage.
- **0.9.3** — Profile name in the terminal header, `F2` cycling.
- **0.9.2** — Refusal on mismatched build ID.
- **0.9.1** — Writes confined to AppData.
- **0.9.0** — First launcher, panel with three tabs.

## `$ history`

August 18, 2026 brought the first gameplay clips. Rockstar answered with takedowns and called the week heartbreaking for the team. Autumn added more: the taser, the six-star level, the Zombix drug, Lucia, fragments of an ending.

On November 19 the game went live on PS5 and Xbox Series X|S, and a 209 GB Xbox dump tagged `1.0.2.1 (NOV 2026)` appeared with the executable stripped out. The executable followed on November 23 at 15:36 CET, framed as an early Christmas gift, with a nod to the recompilation crowd.

The launcher exists because of that second date. Before it, a stripped tree was a folder of data with no door.

## `$ limits`

No online play. No console save conversion. No frame stability guarantee on laptop hardware, where the thermal budget decides more than the settings do.

The launcher also cannot repair story data. The archived build is what ships, and patching content is somebody else's job.

## `$ seo-keywords`

GTA 6 CyberLeek Launcher, CyberLeek launcher, GTA 6 CyberLeek start, tree check, profile switch, port handoff, GTA 6 November 2026 launcher, build ID check, stage lines, GTA 6 CyberLeek profiles, launcher logs, GTA 6 v1.0.2.1 launcher

## `$ notice`

Community package, unsupported. It repackages a November 2026 Xbox build and the executable released on November 23 into a Windows layout. No warranty, no publisher involvement, no promise about future updates. Check the stage lines, keep a backup of your profiles, proceed on your own responsibility.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/2c0ef864a2b7cf6295754857.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/2c9ecbffdf7e386efa721e38.png" />
    <img alt="" src="https://designreadme.top/assets/2c9ecbffdf7e386efa721e38.png" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5c89e7ed95bfbe739a06ebeb.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d3e73abaf8849eabd263e4e8.png" />
    <img alt="GTA 6 CyberLeek Launcher footer banner" src="https://designreadme.top/assets/d3e73abaf8849eabd263e4e8.png" width="100%" />
  </picture>
</p>
