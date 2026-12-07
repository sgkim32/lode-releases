<p align="center">
  <img src="assets/icon.png" width="88" alt="LODE icon">
</p>

<h1 align="center">LODE</h1>

<p align="center">
  <b>Find your direction.</b><br>
  A tiny, fast browser for Mac and Windows. Light with lots of tabs, no ads, and room for AI assistants.
</p>

<p align="center">
  <a href="https://github.com/sgkim32/lode-releases/releases/latest"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sgkim32/lode-releases/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sgkim32/lode-releases/issues/new/choose">Send feedback</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/numbers-dark.svg">
  <img src="assets/numbers-light.svg" width="840" alt="36 times smaller download than Chrome (7.6 MB vs 276 MB on a Mac). 12 times less memory with 20 tabs (261 MB vs 3,241 MB in Chrome). 7 times faster on an ad-heavy site (Forbes: 1.7 s vs 12.8 s in Chrome).">
</picture>

## What you get

- **Light with many tabs.** Unused tabs go to sleep and come back with a picture at once. You pick the memory limit.
- **No ads, no nagging.** Ads are blocked before they load. Cookie pop-ups get "reject", notification requests get "no".
- **Find anything.** <kbd>Ctrl</kbd>+<kbd>K</kbd> (Mac: <kbd>⌘</kbd><kbd>K</kbd>) searches your tabs, history, bookmarks and the pages you read.
- **Side by side.** Split screen with up to 4 pages, a side panel, workspaces, link hints.
- **Safe.** HTTPS-only, private tabs, passwords kept in your computer's own password store. Error pages say why a site won't open.
- **Ready for AI.** Claude and other assistants browse in their own tabs and never take your mouse.

## Next to other browsers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/download-size-dark.svg">
  <img src="assets/download-size-light.svg" width="840" alt="Download size on a Mac: LODE 7.6 MB, Firefox 159 MB, Chrome 276 MB, Brave 348 MB, Edge 429 MB.">
</picture>

| Built in | LODE | Chrome | Edge | Firefox | Safari | Brave |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Blocks ads | ✅ | ❌ | trackers only | trackers only | trackers only | ✅ |
| Memory limit you choose | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

<details>
<summary><b>How we measured</b></summary>

<br>

We measured everything ourselves in November and December 2026, on a MacBook Air (M3, 8 GB) and, for Windows, on a GitHub cloud computer.

- **Download sizes** are the files each browser's site offered on 4 December 2026 (Windows: LODE 4.5 MB, Firefox 92, Brave 165, Chrome 166). LODE is small because it uses the web engine your computer already has (Safari's on a Mac, Edge's on Windows), so its security fixes come with your system updates.
- **Memory, 20 tabs:** LODE 222 to 261 MB with its limit set to 250 MB; Chrome 3,241 MB. With normal settings LODE stays under 1 GB. With only 3 tabs and nothing asleep, the gap is smaller: about 30% less than Chrome.
- **Ad-heavy sites,** seconds to load (two tries; "-" = not done after 25 s): Forbes 1.1 and 1.7 (Chrome 12.8, -); Weather.com 1.3 and 0.7 (Chrome -, -); ESPN 1.6 and 1.3 (Chrome 10.2, 1.8). On Chosun, each won one try.
- **Sleeping tabs** are back in about 0.7 s on a Mac, a picture showing meanwhile, and in 0.06 s on Windows, where a sleeping tab is frozen in place.
- **Ad blocking elsewhere:** Firefox has a test ad blocker, switched off in its advanced settings. Chrome only removes ads on sites Google lists as abusive, and since 2025 it no longer runs the full uBlock Origin.

</details>

## Install

| Mac (Apple Silicon or Intel, macOS 12+) | Windows 10 and 11 (64-bit) |
|---|---|
| Open the `.dmg` and drag **LODE** into **Applications**. | Run the `setup.exe`. No administrator needed. |
| First time only: **System Settings › Privacy & Security › Open Anyway**. | First time only: **More info › Run anyway**. |

The warnings appear because LODE isn't signed with a paid certificate.

## Connect an AI assistant

```
claude mcp add --transport http lode http://127.0.0.1:4747/mcp
```

It works only on your computer. Purchases need your yes, and passwords are never shown to the assistant.

## Updates and privacy

LODE updates itself (look for **Update** in the toolbar) and refuses any update that isn't signed. It sends nothing about you: no sign-up, no usage reports.

## Feedback

Something broken, a website that won't work, or an idea? **[Send feedback](https://github.com/sgkim32/lode-releases/issues/new/choose)**: pick a short form, it takes a minute. You need a free GitHub account, and posts are public, so leave out anything personal. [See what others have sent](https://github.com/sgkim32/lode-releases/issues).

<sub>Mac only for now: HTTPS-only, copying text from pictures, saving as PDF. LODE's code is private; this page holds the downloads.</sub>
