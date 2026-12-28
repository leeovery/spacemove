# spacemove

Send the focused window to a macOS Space by number or by its Spaceman label, from Raycast.

- `helper/main.swift`: the `spacemove` CLI. It reads Spaces from the WindowServer and labels from Spaceman (`com.leeovery.Spaceman`, or else upstream's `dev.ruittenb.Spaceman` → `spaceNames`, keyed by ManagedSpaceID), then moves the window.
- `raycast/`: a local Raycast extension with one command:
  - **Move Window to Space**: a list you filter by number or label. ↵ sends the window and follows it. ⌘↵ sends it and you stay where you are; the footer's left slot shows that key.

## Install

On a new Mac, kit does it: kit-config's `spacemove` step (macbook) clones this repository to `~/Code/spacemove` and runs both targets below. To update, `git pull` here and `make install raycast`.

By hand:

```sh
make install         # builds the helper into ~/.local/bin/spacemove
make raycast         # builds the extension into ~/.config/raycast/extensions/spacemove; the first
                     # time, it also imports it into Raycast, which brings Raycast's window up
make raycast-import  # imports it again, as after changing package.json's commands
```

There's no dev server. `ray develop` imports an extension by opening `raycast://cli/<name>/start`, `build-success` and `stop` links, and `scripts/install-raycast` opens the same three around a single `ray build`.

## CLI

```sh
spacemove list                 # * marks the active Space
spacemove move work            # exact name, then prefix, then substring match
spacemove move 4 --follow
spacemove move 4 --method drag # one route only: assign | carry | bridged | direct | compat | drag
spacemove doctor               # routes, private symbols, Accessibility, shortcut per desktop
```

## How the move works

It tries this macOS's routes in order and asks the WindowServer after each whether the window landed. Every attempt is logged to `~/Library/Logs/spacemove.log`.

From macOS 27.3, both with SIP on:

1. **assign**: `SLSProcessAssignToSpace`, set and then cleared, which is the Dock's Options > Assign To. It's instant and the screen stays put, but it moves every window the app has, so it's only for an app's only window. It's skipped for an app you've assigned to a Desktop yourself, as clearing it would undo that.
2. **carry**: `CoreDockSendDragWindowMessage` has the Dock hold the window, as if by its title bar, while the helper presses "Switch to Desktop N"; the Dock takes the window along. It moves any window to Desktops 1 to 16, but the screen slides there, and slides back without `--follow`. It needs Accessibility. While the Dock holds a window it ignores swipes between Spaces, so the helper lets go however the move ends; if one is ever stuck, the next carry clears it.

Before 27.3:

1. **bridged** (macOS 26.4+): it builds a SkyLight `SLSBridgedMoveWindowsToManagedSpaceOperation` and sends `performWithWMBridgeDelegate`. That hands the operation to SkyLight's window-management bridge (`WMClientWindowManager`), which performs the move. Exported `SLSMoveWindowsToManagedSpace` does the same thing internally, but only when `SLSWindowManagementClientOperationsEnabled()` is true; otherwise it takes the old blocked path. Sending the operation directly skips that check. From 27.3 WindowManager refuses it from every app, and logs "Rejecting bridged window management operation".
2. **direct**: `SLSMoveWindowsToManagedSpace`. Apple blocked this for other apps' windows from macOS 14.5.
3. **compat**: yabai's 14.5 workaround. It tags the target Space with a compat ID and moves the window to that ID.

On any macOS, **drag** runs only with `--method drag`. It holds the title bar with the pointer and presses "Switch to Desktop N", which moves the pointer and flips the screen.

The carry route was worked out in [mikker/Dinky#96](https://github.com/mikker/Dinky/issues/96), and assign in [y3owk1n/mimi#469](https://github.com/y3owk1n/mimi/pull/469).

Without `--follow`, focus goes to the next window on the same display.

`make testwindow` builds `build/testwindow`, which opens a 2×2 transparent window in its own process and prints its window ID. Use it to try routes without touching a real window: `spacemove move id:<space> --window <id> --method bridged`.

## Licence

MIT
