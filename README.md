# Mat18115's WezTerm Fork

This is a personal WezTerm fork used for a small set of workflow patches while
they are not available in upstream WezTerm releases.

Upstream project: <https://github.com/wezterm/wezterm>

This branch is currently based on upstream commit
[`8afe0ad30`](https://github.com/wezterm/wezterm/commit/8afe0ad30739c5aa106c19e8a75b1dfc83bcfb56).

## Custom Changes

- Exposes a Lua mux API for exact pane swaps:
  `tab:swap_active_with_id(pane_id, keep_focus)`.
- Enables directional pane-swap shortcuts in my dotfiles by combining
  `tab:get_pane_direction(direction)` with `tab:swap_active_with_id(...)`.
- Merges `augment-command-palette` metadata into matching keybinding-derived
  command palette rows, so custom commands can show friendly labels, docs,
  icons, and their shortcut on a single row.

## Branches

- `main` mirrors upstream `wezterm/wezterm`.
- `personal` carries my local patches and is the branch I build from.

## Updating This Fork

The local workflow uses my dotfiles helper:

```powershell
D:\Coding\DOTFILES\Powershell\Scripts\GitSyncFork\GitSyncFork.ps1
```

Run it from this repository while on `personal`. It syncs `main` from
`upstream/main`, pushes `main` to this fork, rebases `personal` onto `main`, and
pushes `personal` with `--force-with-lease`.

Manual equivalent:

```powershell
git switch main
git pull upstream main
git push origin main
git switch personal
git rebase main
git push --force-with-lease origin personal
```

## Building

My local Windows portable build helper is `rebuild-portable.ps1` in the local
clone. It is machine-specific and intentionally not part of this public fork.
