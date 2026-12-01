# UT Launcher — Project Memory

Persistent notes for the UT Launcher project. Read at the start of every session.
See `CLAUDE.md` for the full launch sequence and implementation notes.

## CONFIRMED ROOT CAUSES

- **Tray apps survive `WinClose`/`WinKill`.** PhraseExpress and Dropbox are
  `WS_EX_TOOLWINDOW` windows, which `CloseAllApps()` filters out. They must be
  killed explicitly via `cmd.exe /c` (`net stop DbxSvc`, then `taskkill /F /IM`).
  DbxSvc must be stopped first or it respawns `Dropbox.exe`.
- **`WinWaitClose` returns immediately for fullscreen DirectX UT.** AHK cannot
  find a trackable window; use `Process, WaitClose, %ut_pid%` instead.
- **AHK v1 misparses `<` as less-than.** The PowerShell stdin redirect in
  `RunProfileScript()` must be built with `.=` string concatenation, not a
  single expression.
- **`WinClose` silently failed to close the One-Click Dodge / Walk-and-
  Move-Forward scripts.** Both run with no Gui, so their AHK main window is
  hidden, and `DetectHiddenWindows` defaults to `Off` — `WinClose`/`WinExist`
  ignore hidden windows entirely without it. Fixed by adding
  `DetectHiddenWindows, On` near the top of `UT_Launcher.ahk`. Confirmed via
  live `EnumWindows`/`WinExist` testing against orphaned processes before
  and after the fix.
- **"No matching MSFT_NetAdapterAdvancedPropertySettingData objects" warnings
  from `Set-I226VProfile.ps1`.** The Windows 26H2 feature upgrade (2026-11-04,
  Kernel-PnP event 440 "migrated from previous OS installation") left the
  I226-V on Intel's Windows 11 `e2fn.inf` 2.1.5.10, which exposes only 21
  advanced properties. 10 profile entries don't exist in it: DMA Coalescing,
  Enable PME, Log Link State Event, Receive Buffers, Transmit Buffers,
  Selective Suspend, Selective Suspend Idle Timeout, Wait for Link, Wake from
  S0ix on Magic Packet, Wake on Link Settings. Confirmed from the INF's
  `Ndi\Params` and by string-searching `e2fn.sys` (no `*ReceiveBuffers` /
  `*TransmitBuffers`; known keywords like `*FlowControl` do appear), so the
  leftover `*ReceiveBuffers`/`*TransmitBuffers = 1024` registry values are
  ignored and buffer sizes are fixed internally. Intel's `e2f.inf` (NDIS68 /
  Windows 10 package) is reported to still expose buffers — not verified here.

## RULED-OUT THEORIES

- **`ahk_class AutoHotkey` was the wrong class name.** Briefly suspected
  AHK v1's main window class was `AutoHotkeyGUI`; live `EnumWindows` +
  `GetClassName` against running instances confirmed it is actually
  `AutoHotkey`. The real bug was `DetectHiddenWindows` (see above), not the
  class name — don't re-chase this one.

- **"Game Mode not disabled on exit" was a stale Settings page.**
  `AutoGameModeEnabled` does drive the Settings → Gaming → Game Mode toggle and
  `DisableGameMode()` does write `0`; the Settings window had simply been left
  open. Close/reopen the page before concluding the toggle is broken.

- **Clicking the Favorites tab via `ImageSearch` is abandoned, not broken.**
  `favorites_tab.png` was a screenshot used to locate and click UT's Favorites
  tab. That approach stopped working (engine-rendered menus shift with
  resolution/menu skin) and was replaced by keystroke navigation
  (`{Escape}` → `!m` → `f`). The png was removed on 2026-10-31; don't
  reintroduce image-based menu clicking without discussing it first.

## PROJECT CONVENTIONS

- **AHK v1 only** — no v2 syntax (fat-arrow, `{}` function bodies, object clipboard).
- **Correct paths / GUIDs** live in the `Paths & GUIDs` table in `CLAUDE.md`
  (`UT_EXE`, `PS_SCRIPT`, `SVV_EXE`, power-plan GUIDs).
- **`SoundVolumeView.exe` is NOT committed** — it's an external NirSoft download,
  documented in `CLAUDE.md`/`README.md`; `.gitignore`'s `*.exe` rule has no
  exception for it. Audio targets are Command-Line Friendly IDs, not plain
  names (duplicate Headphones/Speakers entries exist).
- **Pre-commit doc-update rule** (from global + project `CLAUDE.md`): update
  `Readme.md` and `CLAUDE.md` only *after* the user has tested and approved a
  change; never commit before that doc step is confirmed. Code is branched first,
  merged with `--no-ff`.

## CHANGE LOG

- 2026-11-30 — Balanced profile: `ARP Offload` / `NS Offload` set to
  `Enabled` in `Get-BalancedProfile`. The table said `Disabled` but
  `Set-NicPowerProfileBalanced` re-enabled both, so the effective state was
  already `Enabled`; no behaviour change. Branch `fix/balanced-arp-ns-offload`.
- 2026-11-30 — `Set-I226VProfile.ps1`: `Set-NicAdvancedProfile` now skips
  advanced properties the installed NIC driver doesn't expose instead of
  warning on each (10 missing after the 26H2 driver change). Tested working.
  Branch `fix/skip-unsupported-nic-properties`.
- 2026-10-31 — Removed orphaned `favorites_tab.png` (leftover from the
  abandoned Favorites-tab `ImageSearch` navigation) and corrected the stale
  step 4 in `UT_Launcher.ahk`'s header comment, which still described
  "Alt+Enter (fullscreen), ESC" instead of the ESC → Alt+M → F keystrokes
  actually sent at STEP 10. Tested working. Branch
  `remove-orphaned-favorites-png`.

- 2026-09-30 — Restored the Windows Game Mode toggle removed in `483612a`
  (`EnableGameMode()`/`DisableGameMode()` and their calls); tested working.
  Branch `restore-game-mode`.
- 2026-08-13 — Added Restart/Shutdown prompt after UT exits (loop around
  launch/wait steps); fixed `WinClose` never closing the helper scripts by
  adding `DetectHiddenWindows, On`. Branch `add-restart-option`.
- 2026-08-02 — Removed the Windows Game Mode toggle feature
  (`EnableGameMode()`/`DisableGameMode()` and their calls). Merged to `main`.
