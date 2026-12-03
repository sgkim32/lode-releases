# LODE

*Find your direction.*

LODE is a light, fast web browser for **Mac and Windows**. It is built to stay small while you keep lots of tabs open, to keep pop-ups and trackers out of your way, and to let AI assistants (like Claude) use the web for you, safely, in tabs of their own.

This page holds the downloads. LODE's code is kept private.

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
- A memory limit keeps LODE under the size you choose. In our tests on a Mac, 20 open tabs used about 250 MB in LODE and over 3 GB in Chrome.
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
