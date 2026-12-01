---
title: UT99 Launcher — Workspace Map
type: workspace-map
project: UT99 Launcher
path: D:\Dropbox\Computing1\BatchFiles_Scripts\Claude Projects\UT99\UT99 Launcher
repo: vtak007/UT99-Launcher (private)
tags: [workspace-map, ut99-launcher]
---

# 🗺️ UT99 Launcher — Workspace Map

> [!NOTE]
> **What this is** — an AHK v1 launcher that tunes Windows for UT99, launches the game plus two helper scripts, and restores everything on Shutdown. One PowerShell helper tunes the NIC.

Files: see the **Key Files** table in `CLAUDE.md`. Launch sequence, paths and GUIDs: `CLAUDE.md`. Features: `README.md`. Root causes and history: `MEMORY.md`.

## Module map

| Piece | File | Key symbols |
|---|---|---|
| Entry point / top-level sequence | `UT_Launcher.ahk` | config vars (`PS_SCRIPT`, `UT_EXE`, `SVV_EXE`, `AUDIO_GAME`, `AUDIO_RESTORE`, `GUID_*`), main `Loop` (Restart/Shutdown) |
| App shutdown / restore | `UT_Launcher.ahk` | `CloseAllApps()`, `_InList()`, `RestoreApps()` |
| Network (TCP) | `UT_Launcher.ahk` | `DisableNaglesAlgorithm()`, `EnableNaglesAlgorithm()` |
| NIC profile bridge | `UT_Launcher.ahk` | `RunProfileScript(scriptPath, choice)` — feeds the menu choice via a stdin temp file |
| Power plan | `UT_Launcher.ahk` | `SwitchPowerPlanWithPopup()`, `EnsureUltimatePerformanceExists()`, `SetActivePowerPlan()`, `GetActivePowerPlanGuid()` |
| Game Mode / audio | `UT_Launcher.ahk` | `EnableGameMode()`, `DisableGameMode()`, `SwitchAudioDevice()` |
| NIC profiles (data) | `Set-I226VProfile.ps1` | `Get-GamingProfile`, `Get-BalancedProfile`, `Get-EverydayProfile` (DisplayName → DisplayValue tables) |
| NIC profile apply | `Set-I226VProfile.ps1` | `Set-NicAdvancedProfile` (skips unsupported names), `Set-NicPowerProfile*`, `Set-NetworkProfile*` |
| NIC status / menu | `Set-I226VProfile.ps1` | `Get-ActiveNicProfileStatus`, `Get-NicProfileMatchScore`, `Write-ProfileMenu` |

```mermaid
flowchart LR
  AHK[UT_Launcher.ahk] -->|RunProfileScript 1 / 2| PS[Set-I226VProfile.ps1]
  AHK -->|Run| UT[UnrealTournament.exe]
  AHK -->|Run / WinClose| H1[UT99_OneClickDodge.ahk]
  AHK -->|Run / WinClose| H2[UT99_WalkAndMoveForward.ahk]
  AHK -->|/SetDefault| SVV[SoundVolumeView.exe]
  PS -->|NetAdapter cmdlets| NIC[(Ethernet · I226-V)]
```

## Data stores & persistence

| Piece | Where | Note |
|---|---|---|
| Nagle settings | `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\*` | written by temp `.ps1` in `%TEMP%` |
| Game Mode | `HKCU\Software\Microsoft\GameBar\AutoGameModeEnabled` | |
| NIC advanced properties | NIC class key under `HKLM\...\Class\{4d36e972-e325-11ce-bfc1-08002be10318}` | only keywords in the driver's `Ndi\Params` take effect |

## External pieces (outside the repo)

- `C:\UnrealTournament\System\UnrealTournament.exe` — the game.
- Sibling projects: `..\UT99 One-Click Dodge\UT99_OneClickDodge.ahk`, `..\UT99 Walk and Move Forward\UT99_WalkAndMoveForward.ahk`.
- `SoundVolumeView.exe` — NirSoft download placed next to the script; gitignored (`*.exe`).
- Intel I226-V driver (`e2fn.inf`, Windows-Update managed) — determines which NIC properties exist.

## Git

Remote `origin` → `github.com/vtak007/UT99-Launcher`. Feature branch per change, merged to `main` with `--no-ff`.

## Working notes

Run `UT_Launcher.ahk` (self-elevates). No build or tests.

| I want to… | Go to |
|---|---|
| Change NIC values per profile | `Get-GamingProfile` / `Get-BalancedProfile` in `Set-I226VProfile.ps1` |
| See which NIC properties the driver supports | `Get-NetAdapterAdvancedProperty -Name Ethernet` |
| Add an app to close/keep | `CloseAllApps()` SafeList |
| Change audio devices | `AUDIO_GAME` / `AUDIO_RESTORE` |
