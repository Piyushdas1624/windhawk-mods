# Piyush Das (`@Piyushdas1624`) — Windhawk Mods Fork

This repository is my personal fork of [`ramensoftware/windhawk-mods`](https://github.com/ramensoftware/windhawk-mods). Below is a clean index of the mods I authored and maintain:

| Mod | Version | Status / Pull Request | Source File | Preview |
| :--- | :---: | :--- | :--- | :---: |
| **Native Context Menu Uninstaller** (`native-context-uninstaller`) | `3.0.0` | Open PR: [ramensoftware/windhawk-mods#8470](https://github.com/ramensoftware/windhawk-mods/pull/8470) (`add-native-context-uninstaller` branch) | [`mods/native-context-uninstaller.wh.cpp`](https://github.com/Piyushdas1624/windhawk-mods/blob/add-native-context-uninstaller/mods/native-context-uninstaller.wh.cpp) | ![Context Menu Uninstall](https://raw.githubusercontent.com/Piyushdas1624/windhawk-mods/assets/native-context-uninstaller-menu-v1.png) |
| **Desktop Icon Section Auto-Hide & Fluent Hover Reveal** (`desktop-icon-section-autohide`) | `1.3.4` | Merged: [ramensoftware/windhawk-mods#5812](https://github.com/ramensoftware/windhawk-mods/pull/5812) | [`mods/desktop-icon-section-autohide.wh.cpp`](mods/desktop-icon-section-autohide.wh.cpp) | ![Desktop Icon Autohide](https://raw.githubusercontent.com/Piyushdas1624/windhawk-mods/assets/desktop-icon-section-autohide-preview.jpg) |

### What My Mods Do
1. **Native Context Menu Uninstaller (`native-context-uninstaller`)**: Self-contained single-file replacement for hunting through Windows Settings / Control Panel. Adds **Uninstall** and Ctrl/Shift multi-select **Uninstall all (N apps)** with an embedded icon directly to both the **Windows 11 Modern Context Menu** and **Classic Context Menu** across File Explorer and the Desktop, offering a **Recycle Bin Safe Mode** and a Geek-Uninstaller-style **Clean Permanently** leftover checklist (with C++/WinRT MSIX support and strict Windows system protections).
   - Mode Prompt: [mode-prompt](https://raw.githubusercontent.com/Piyushdas1624/windhawk-mods/assets/native-context-uninstaller-prompt-v1.png) · Batch Prompt: [batch-prompt](https://raw.githubusercontent.com/Piyushdas1624/windhawk-mods/assets/native-context-uninstaller-batch-v1.png) · Geek Checklist: [checklist](https://raw.githubusercontent.com/Piyushdas1624/windhawk-mods/assets/native-context-uninstaller-checklist-v1.png) · Summary: [summary](https://raw.githubusercontent.com/Piyushdas1624/windhawk-mods/assets/native-context-uninstaller-summary-v1.png)
2. **Desktop Icon Section Auto-Hide (`desktop-icon-section-autohide`)**: Auto-hides desktop icons cleanly with zero wallpaper dimming, featuring 60 FPS Fluent fade, per-app pinning whitelist, 4-state modes, middle-click toggle, peek mode, and drag/rename shields.

> **Maintainer Branch Workflow (No PR Clashes):**
> - Upstream PR branches (such as [`add-native-context-uninstaller`](https://github.com/Piyushdas1624/windhawk-mods/tree/add-native-context-uninstaller)) are always branched directly from `upstream/main` (`git fetch upstream && git checkout -b <branch> upstream/main`) so this fork README index never leaks into upstream PRs.
> - Screenshots are hosted separately on the [`assets`](https://github.com/Piyushdas1624/windhawk-mods/tree/assets) branch.

---

# Windhawk Mods

The official collection of Windhawk mods. The mods can be viewed on the [online mods catalog](https://windhawk.net/mods), and can be viewed and installed with [Windhawk](https://windhawk.net/).

## Discussing Mods

You're welcome to participate in [GitHub Discussions](https://github.com/ramensoftware/windhawk-mods/discussions) or join [the Discord channel](https://discord.com/servers/windhawk-923944342991818753) for a live discussion.

## Creating a New Mod

Please refer to the corresponding wiki page: [Creating a New Mod](https://github.com/ramensoftware/windhawk/wiki/creating-a-new-mod).

## Submitting a New Mod

Submit a new mod by creating a pull request in this repository. The pull request must consist of a single file, `mods/<mod-id>.wh.cpp`, where `<mod-id>` is the mod id as specified in the mod file.

The mod's `github` metadata value must be specified, and must match the pull request author's GitHub profile.

If the mod's `twitter` metadata value is specified, the mod author must be the owner of the Twitter profile and must be able to verify it.

Mods which don't specify a license are submitted under [the MIT license](https://opensource.org/licenses/MIT). It's the author's responsibility to specify the appropriate license for third-party code.

## Submitting a Mod Update

Submit a mod update by creating a pull request in this repository. The pull request must consist of changes to a single file, `mods/<mod-id>.wh.cpp`, where `<mod-id>` is the mod id.

The mod's `version` metadata value must be changed to a newer version.

The mod's `github` metadata value must match the pull request author's GitHub profile. This means that you can only submit an update for a mod that you originally submitted. If you'd like to update a mod that you didn't submit, you can either submit the changes to the mod author, or submit a new mod instead.

The commit message should include information about the new version. The information will be shown in the mod's changelog.
