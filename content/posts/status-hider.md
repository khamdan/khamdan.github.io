---
title: "Status Hider: Tidy Up the macOS Menu Bar"
date: 2026-12-26T21:57:42+07:00
draft: false
description: "A small macOS menu bar app that tucks the icons you rarely need behind a single icon."
tags: ["macos", "swift"]
---

Status Hider is a small macOS app I built that tucks the menu bar icons you rarely need behind a single `⋯` icon. Click it to show them, and click again to hide them. It needs no Accessibility or Screen Recording permission.

<!--more-->

## How to use it

| Action | Result |
| --- | --- |
| Click `⋯` | Show or hide the grouped icons |
| Right-click `⋯` | Open the settings menu |
| Open the app again, for example from Spotlight | Same as clicking `⋯` |

On first launch, third-party icons go into the group. The Apple icons at the right end, such as the clock and Wi-Fi, stay visible.

### Choose which icons are hidden

When the icons are showing, there is a thin divider next to `⋯`. Hold ⌘ and drag icons across it:

- **Left of the divider:** the icon is hidden with the group.
- **Right of the divider:** the icon always stays visible.

Keep `⋯` itself on the right of the divider. If it ends up on the left, the app shows a hint instead of hiding its own icon.

### Settings

Right-click `⋯` to find:

- **Hide Again After:** never, or after 5, 10, 30 or 60 seconds. The default is 10.
- **Launch at Login:** start the app when you log in. Move it to `/Applications` before turning this on.
- **Quit Status Hider:** closes the app and puts every icon back.

Icons don't hide while the pointer is in the menu bar or while an icon's menu is open.

## How it works

The app adds two items to the menu bar: the `⋯` icon and the divider to its left. To hide the group, it makes the divider much wider than the screen:

```swift
dividerItem.length = collapsed ? 10_000 : 10
```

That pushes everything to the left of the divider out of view. Making it narrow again brings the icons back. The other apps keep running and are never modified.

To decide whether it is safe to hide the icons again, the app checks the pointer position and the list of windows on screen. macOS gives out window positions and owners without any privacy permission.

## Build it from source

The source code isn't public yet. These are the steps for a copy of the project, on macOS 13 or later with the Xcode Command Line Tools:

```bash
# install the command line tools
xcode-select --install

# create build/Status Hider.app
./scripts/build-app.sh

# run the unit tests
swift test
```

The build is signed ad hoc, so it is meant for the Mac it was built on.

## Limits

- Shown icons still need room. If the active app has many menus, or the Mac has a notch, macOS may leave out the leftmost icons.
- I have tested version 0.1.0 on macOS 15.5 with one display.
