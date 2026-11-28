# DeepSeek Harness — Linux Edition

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Version: 0.1.0](https://img.shields.io/badge/version-0.1.0-blue.svg)
![Platform: Linux x86_64](https://img.shields.io/badge/platform-Linux%20x86_64-lightgrey.svg)

A Linux build of DeepSeek Harness that just works — one command to install, opens from your app menu, no account, no sign-in wall.

## Why this exists

The original app was painful to install on Linux, shipped with branding we couldn't redistribute, and pushed sign-in and corporate feedback forms in front of people who only wanted to *try* it.

So we rebuilt it around one idea: **make it effortless for a real person to use.**

- **Install in one command.** A single `.deb` that registers its own launcher, icons, and app-menu entry.
- **Looks like it belongs on your desktop.** Fresh dolphin artwork, five icon color themes — pick one and it follows you everywhere.
- **Tells you when it's done.** System notification the moment a background task finishes.
- **Runs natively.** No web browser needed — your RAM goes to your models, not browser tabs.
- **Stays out of your way.** No account. Your models, your keys, your data — on your device.

## Runs natively — no web browser needed

Most AI tools are a tab in your browser, and a browser is a memory monster — the browser itself, your extensions, your other tabs, all sitting in RAM *next to* the tool. On a local AI setup that's exactly the RAM you can't spare, because every free megabyte is memory your model uses for its KV cache.

| | Browser-based tools | This build |
|---|---|---|
| Needs a web browser | Yes | **No** — self-contained |
| RAM tied up by browser + tabs | Yes, on top of the tool | **None** |
| Free RAM for your model / KV cache | Less | **More** |
| Launch | Open browser → find the tab | **App menu → done** |

Measured on a plain Linux box: the whole app runs in about **1.1 GB across 7 processes** — no browser behind it.

## What we changed

| | |
|---|---|
| **Install** | One `.deb`, full desktop integration — launcher, icons, app menu |
| **Branding** | New dolphin mark; every original image removed |
| **Appearance** | Five icon color themes plus a custom color of your own |
| **Sync** | Your color flows to the desktop icon, window, favicon and welcome page |
| **Persistence** | Your choice survives reboots |
| **Notifications** | System notification when a task finishes in the background |
| **Feedback** | Straight to my X — [x.com/AFrankDev](https://x.com/AFrankDev) |
| **Accounts** | Official sign-in removed; version set to 0.1.0 |
| **Local-first** | Your models, your keys, your data stay on your device |

## Install

Grab `deepseek-harness_0.1.0_amd64.deb` from the [Releases page](https://github.com/AFrankDev/deepseek-harness-linux/releases), then:

```bash
sudo dpkg -i deepseek-harness_0.1.0_amd64.deb
```

That's it. The app appears in your app menu, icons and all.

- **Needs:** Ubuntu/Debian-based distro, x86_64

## Feedback

Tried it? Something broke? Something should be better?

**[Tell me on X →](https://x.com/AFrankDev)**

The About dialog in the app links straight to the same place.

## License

[MIT](LICENSE) © 2026 Arthur Frank (AFrankDev).

Third-party components keep their own licenses (Electron, Chromium, bundled dependencies). Dolphin artwork based on [Twemoji](https://github.com/jdecked/twemoji) (CC BY 4.0). Community build — not affiliated with or endorsed by DeepSeek.

## Maintainer

**[@AFrankDev on X](https://x.com/AFrankDev)** — feedback and feature requests go there.
