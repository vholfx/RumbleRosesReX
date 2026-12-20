# RRXX worktrees and local probes

- Keep the workstation responsive during builds, tests, game sessions and other resource-intensive tasks. Check current load before starting. Default to one heavy task at a time, limit build parallelism and use below-normal priority for background jobs. Increase concurrency only when CPU, GPU, RAM and VRAM have sufficient headroom. If responsiveness drops, reduce concurrency or pause your background jobs.
- Give each unattended game instance its own private desktop, writable game folder, saves, config, logs and scripted input. Share only read-only assets. Never close the user's game.
- Never steal focus or flash windows, even briefly. Keep consoles and helpers hidden. Open a visible game only on request. Launcher tests can spawn repeated windows even with a hidden parent or private desktop. Skip those loops during interactive use. If flashes occur, stop the whole test job immediately and verify its children exited.
- Run from `src`. Check remotes. Start upstream PRs from fresh `origin/main` (360recomper), fork work from fjdiazt/main. Keep `AGENTS.md` and `local/` out of upstream PRs.
- Fork main (`fjdiazt/RumbleRosesReX`) keeps a visible **Fork changelog** at the top of `README.md`, before the project introduction. Preserve it across merges and releases. Keep its entries together even when the same features appear in the guide. A link alone is insufficient.
- For every main change (including merges), PR push or follow-up, update the top README changelog and the matching entry in `CHANGELOG.md`. Put new changes under Unreleased, link available PRs and mark pending work clearly. Verify both published entries. Keep the link to the full history since upstream v1.5c (`d43dfce`). Follow [the release instructions](BUILDING.md#future-fork-releases) for version sections and GitHub notes.
- Upstream PRs (`360recomper/RumbleRosesReX`) document changes in the relevant `README.md` section, such as Controls, Setup or Compatibility. Exclude the fork changelog, fork links and fork-only `CHANGELOG.md` edits.
- Use `git worktree add -b feat/rrxx-<name> .worktrees/rrxx-<name> origin/main`. Keep `/.worktrees/` locally excluded. Leave `assets/README.md` in place. Link the installed assets as below. Treat links as read-only, including during cleanup. Unlink junctions without recursion before removing a worktree.

```powershell
$a = "$tree\assets"  # $tree = worktree root
$shared = (Resolve-Path '..\game\assets').Path
foreach ($dir in 'movies','music','pac','tu2') {
    if (Test-Path -LiteralPath "$shared\$dir") { New-Item -ItemType Junction -Path "$a\$dir" -Target "$shared\$dir" }
}
New-Item -ItemType HardLink -Path "$a\default.xex" -Target "$shared\default.xex"
```

## Unattended matches

Disable controller rumble for every unattended run. Use `--input_script=<path>` even for custom private desktop probes. The patched SDK suppresses vibration on all controllers while a script is configured. `local/rrxx-probe.py` already passes this flag. Rebuild and stage `rexruntime.dll` before using older test installs. Muting audio alone leaves vibration enabled.

Use `$run = "$tree\out\cheats"`. Stage the worktree build in `$run\game`, junction its assets to `$a`, and copy the install's game TOML with `fullscreen = false`. Copy `..\saves` excluding cache into `$run\saves` once. Never link saves. No visible consoles or focus stealing.

- `python local/rrxx-probe.py start "$run"` runs windowed, muted on a private desktop. SDK input script loads the copied save and selects Exhibition Singles (~75 s). Other scripts via `--script local/tag.txt`, `local/phm.txt`, or `local/street.txt`. Timings depend on save and build.
- `python local/rrxx-probe.py view "$run"` writes `probe-view.png` (Pillow). Check match clock and latest game log. For fast repeats use Start → Rematch → Yes. `selftest_act` runs after entry.
- `python local/rrxx-probe.py close "$run"`. Confirm process exit before rebuilding.

Cheats scratch build only (`rrxx-cheats/out/cheats`): `opt.txt` = experiment ID then eight decimal slot masks. Bits 1 health, 2 finishers, 4 prevent humiliation, 8 submission timer, 64 instant escape, 256 instant humiliation (attack 11052). To repeat a submission use `selftest_act = 17024` and `selftest_kind = "two"` in the test TOML. Reset to zeros after probes. See `source/src/title_hooks.cpp` (`ProbeMatch`, `ProbeTap`), `stats.txt` and `tap.txt`. Match sides use wrestler +680. Keep scratch code out of PRs.

## Live controller tests

Only for a focused, visible game. SDK scripted inputs miss F4. Run `local/virtual-pad.py` via hidden `Start-Process` in a fresh temp working directory containing `window` (game HWND, decimal). Uses ViGEmBus and cached vgamepad. Redirect stdout to a log and wait for `ready`. Write one ASCII line to `pad.txt` there per command, changing the sequence number. Wait for `done`. Example commands are `1 BACK,START` (shortcut builds), `2 DOWN +0.5 A:0.2`, then `3 quit` to disconnect. Check focus on `lost focus`. Never run alongside unattended probes.
