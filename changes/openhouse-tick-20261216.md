# The openhouse tick (2026-12-16)

Astra, 2026-12-16: "put it in Rift Rabbit's Wonderland Launchpad as another launch option". openhouse
([YusufOzmen01/openhouse](https://github.com/YusufOzmen01/openhouse), MIT) is an open-source replacement for SteamVR's
Lighthouse tracking driver. It works under every mode (it changes how the Lighthouse devices are tracked, not how the
head is lined up), so it is a tick on each headset, not a sixth mode.

- **Its install is one file.** openhouse's installer puts its own `driver_lighthouse.dll` in SteamVR's
  `drivers\lighthouse\bin\win64` folder and keeps SteamVR's beside it as `driver_lighthouse.dll.stock` (its
  `apps/openhouse-installer/driver_install.cpp`). Every openhouse driver carries the line `liblh session started`, and
  since 1.0.4 `openhouse-version:X.Y.Z;`.
- **The launcher only reads it.** `LighthouseDriver` reads that file (shared, so SteamVR may have it open) and looks for
  the line. It never changes the file: Install Driver and Uninstall Driver stay in openhouse's own installer, so the
  launcher's writes outside its own folders are the same as before.
- **A launch whose tick does not match stops before anything opens** (`/launch`), and says which installer button to
  press. Ticked, its plan has one more step right after SteamVR's add-ons, `lighthouse-driver`, which checks again and
  names openhouse's version. Unticked with no Lighthouse driver found, a launch starts as before.
- **The request** takes `openhouse` as a tick: only `true` turns it on, so nothing it sends is a name or a path.
- `VrLaunch.Runtimes()`: the SteamVR folders from `openvrpaths.vrpath`, now shared by `DriverFolders()` and the check.
- **Self-test:** four new checks (the tick, the marker and version, the step's place, the four tick/driver cases). The
  server check's launch now sends this PC's openhouse state, so it still starts a launch once openhouse is installed.

Checked here (Linux, Mono `mcs` 6.8 with Log Den's contracts at `726b524`): both programs build; `--self-test` 48 passed,
6 failed, the same six that fail on `main` under Mono (Windows-only: Start menu, shortcuts, COM). **Not verified here:**
the Windows build and its self-test, and a real launch. On Astra's PC, from this folder:
`powershell -File build-rift-rabbit-20261024.ps1`, then `bin\rift-rabbit-check-20261024.exe --self-test`.

Not changed: `AGENTS.md`. Its launcher rule ("Outside its own folders it changes only ...") still holds, since this adds
a read and no write; a line saying the launcher reads `driver_lighthouse.dll` only for the openhouse tick should be added
there by a session that may edit it.

Goes with findastra/astras-pet-os branch `claude/wonderland-openhouse-20261216` (the tick on the page, the Launch button
sending it, openhouse on the System Map). Claude Opus 5.5 (`claude-opus-5-5`), 2026-12-16.
