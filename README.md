# LODE

*Find your direction.*

LODE is a light, fast web browser for **Mac and Windows**. It is built to stay small while you keep lots of tabs open, to keep pop-ups and trackers out of your way, and to let AI assistants (like Claude) use the web for you, safely, in tabs of their own.

This page holds the downloads. LODE's code is kept private.

## LODE in numbers

### A tiny download, ads blocked, a memory limit you set

| Browser | Mac download | Windows download | Blocks ads by itself | Memory limit you choose |
|---|---|---|---|---|
| **LODE** | **7.6 MB** | **4.5 MB** | **Yes** | **Yes** |
| Firefox | 159 MB | 92 MB | Trackers only ¹ | No |
| Chrome | 276 MB | 166 MB | No ² | No |
| Brave | 348 MB | 165 MB | Yes | No |
| Edge | 429 MB | comes with Windows | Trackers only | No |
| Safari | comes with macOS | not on Windows | Trackers only | No |

- LODE's download is about **36 times smaller than Chrome's**. Installed on a Mac, LODE takes 15 MB and Chrome 753 MB.
- It is this small because LODE uses the web engine your computer already has (the one inside Safari on a Mac, the one inside Edge on Windows) instead of carrying its own copy. Security fixes for that engine arrive with your normal system updates.
- Chrome, Edge and Brave put tabs to sleep after a while, and Firefox when memory runs out; only LODE lets you set a size it stays under.
- Since 2025 Chrome no longer runs the full uBlock Origin, the best-known ad-blocking add-on. LODE's blocker is part of the browser, so no add-on rule change can switch it off.

¹ Firefox has a test ad blocker, switched off and hidden in its advanced settings.
² Chrome only removes ads on sites Google lists as abusive.

### Light on memory

20 tabs of news, shopping, video and documents on a MacBook Air (M3, 8 GB):

| Browser | Memory used |
|---|---|
| Chrome | 3,241 MB |
| LODE, memory limit set to 250 MB | **222 to 261 MB** (12 to 15 times less) |

- With its normal settings, LODE aims for 700 MB and never goes above 1 GB, less than a third of what Chrome used. Twelve YouTube videos opened at once peaked at 782 MB.
- How: tabs you haven't looked at in a while go to sleep and wake when you click them (in about 0.2 seconds, with a picture of the page shown at once), and blocked ads never take up memory.
- With only a few tabs the gap is smaller: 3 pages with nothing asleep yet used 552 MB in LODE and 796 MB in Chrome on Windows (31% less).

### Faster on pages full of ads

Seconds until the page finished loading, two tries each, on the same MacBook Air (Chrome without an ad blocker; "-" means not finished after 25 seconds):

| Site | Chrome | LODE |
|---|---|---|
| Forbes | 12.8, - | **1.1, 1.7** |
| Weather.com | -, - | **1.3, 0.7** |
| ESPN | 10.2, 1.8 | **1.6, 1.3** |
| CNN | -, - | **15.2**, - |
| Chosun | -, 2.7 | 3.9, 3.7 |

LODE was faster on Forbes, Weather.com, ESPN and CNN; on Chosun each browser won one try. On Forbes, ad blocking cuts the page from about 190 downloads to about 35.

### Quick everywhere

- After the first start, LODE opens in about a quarter of a second on a Mac and has its toolbar ready in half a second on Windows.
- **Ctrl+K** search answers in under 6 ms (thousandths of a second) per key press, across 20,000 history entries.
- The **Files** panel indexes 100,000 files in about a second and finds one in about 10 ms.
- Downloads on a Mac use up to 8 connections at once: a 40 MB file took 2.5 seconds instead of 19.1 on a server that slows down each connection (7.5 times faster).
- An AI assistant reads a whole page in about 15 ms.

*We measured all of this ourselves in November and December 2026, on a MacBook Air (M3, 8 GB) and, for Windows, on a GitHub cloud computer. Download sizes are the files each browser's website offered on 4 December 2026. The internet was unsteady during the page-load test, so those times jump around; the pattern held in both tries.*

## Download

Open the newest release under **Releases** on this page.

### Mac (Apple Silicon or Intel, macOS 12 or newer)

1. Download `LODE_<version>_universal.dmg`, open it and drag **LODE** onto **Applications**.
2. The first time you open LODE, macOS warns that it can't check the developer, because LODE is not signed with a paid Apple developer account. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.

### Windows (10 and 11, 64-bit)

1. Download `LODE_<version>_x64-setup.exe` and open it. It installs LODE for your user only (no administrator needed).
2. Windows may show a blue box, "Windows protected your PC", because the installer is not signed with a paid certificate. Click **More info**, then **Run anyway**. You only do this once.

## What LODE does

**Stays light with many tabs**
- Tabs you haven't looked at in a while go to sleep and wake up when you click them (a picture of the page shows at once).
- A memory limit keeps LODE under the size you choose (1 GB unless you change it in Settings).
- Ads and trackers are blocked before they load.

**Keeps annoyances away**
- Cookie pop-ups: LODE clicks "reject" for you (never "accept").
- Notification requests are turned down.
- Hide any part of a page you never want to see again (it stays hidden on that site).
- Copied links lose their tracking parts.
- Long text you type into a form is saved, so a crash or a closed tab doesn't lose it.

**Finds things fast**
- **Ctrl+K** (Mac: **⌘K**) searches your open tabs, history, bookmarks, LODE's commands and the text of pages you visited, and does sums and unit conversions.
- Search goes to Google, shown in LODE's colours, or to LODE Search.
- The **Files** panel finds files on your computer as you type, and is also the upload picker.

**Helps you work**
- Split screen: two to four pages side by side.
- A side panel for a second page or your notes.
- Workspaces, saved tab sets, and snoozing a tab until later.
- Highlights with notes, dark mode for bright pages, save a page as Markdown.
- Link hints: press **Alt+F** (Mac: **⌥F**) and type the letters to click a link without the mouse.

**Safe by default**
- HTTPS-only (Mac for now): LODE uses secure connections first and asks before opening an insecure one.
- Private tabs that leave nothing behind.
- Passwords are kept in your computer's own password store (the Mac Keychain or the Windows Credential Manager), never shown to AI assistants.
- When a page can't open, LODE says why (no internet, no such site, or a school or work network blocking it).

**AI assistants**

LODE has a built-in connection for AI assistants (MCP), on your computer only. An assistant like Claude can open pages, read them and click or type, always in its own background tabs, marked so you can see them. It never takes your mouse or keyboard, purchase buttons need your yes, and it can ask you to step in for a login or a CAPTCHA.

To connect Claude Code:

```
claude mcp add --transport http lode http://127.0.0.1:4747/mcp
```

## Updates

LODE updates itself. When a new version has downloaded, an **Update** button appears in its toolbar; click it to restart into the new version, or it goes in the next time you quit. Every update is signed, and LODE refuses any update that is not.

## Privacy

LODE sends nothing about you anywhere: no accounts, no usage reports. It only goes online for the pages you open (and their site icons), your searches (to the search you picked), the ad-block lists, currency rates for conversions, and checking this page for updates.

## Not everything is on Windows yet

HTTPS-only, copying text out of pictures and saving a page as PDF work on the Mac only for now.
