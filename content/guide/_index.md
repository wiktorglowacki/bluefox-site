---
title: "MorphOS User Guide"
description: "Installation, build selection, keyboard shortcuts, network printing, ARexx scripting, dark mode, and YouTube Lite."
outputs: ["HTML"]
---

## 1. Requirements and Choosing the Right Build

BlueFox requires **MorphOS 3.20 or newer** (**MorphOS 3.21** recommended) and **1 GB of RAM** (**768 MB minimum**). For reliable HTTPS and website logins, make sure your clock and timezone are set in **System Preferences → Time** (with automatic NTP time sync enabled).

BlueFox ships two dedicated MorphOS builds:

- **G4 / AltiVec:** For PowerMac G4 and G5, PowerBook G4, Mac mini G4, iBook G4, and Pegasos II, with automatic AltiVec acceleration.
- **X5000 / e5500:** Exclusively for AmigaOne X5000/20 and X5000/40. Tuned for the e5500 processor; do not run this binary on G4 or G5 machines.

## 2. Installing and Upgrading

1. Extract the archive into any writable drawer, such as `Work:Apps/BlueFox`.
2. Double-click `bluefox` from Ambient, or run `Work:Apps/BlueFox/bluefox` from Shell.
3. Your bookmarks, logins, and settings live inside `PROGDIR:Profiles`. When upgrading, close BlueFox and replace the application files while keeping your `Profiles` drawer intact.

Everything stays self-contained inside its drawer, and nothing is written to `MOSSYS:`.

## 3. Keyboard Shortcuts {#keyboard-shortcuts}

BlueFox follows standard MorphOS desktop conventions:

| Action | Shortcut |
| --- | --- |
| New tab / Close tab | `R-Amiga + T` / `R-Amiga + W` |
| Focus address bar | `R-Amiga + L` |
| Find on page | `R-Amiga + F` |
| Copy / Paste / Cut / Undo | `R-Amiga + C` / `V` / `X` / `Z` |
| Print | `R-Amiga + P` |
| Full-screen | `F11` |
| Quit BlueFox | `R-Amiga + Q` |

`L-Amiga` also works for browser shortcuts (helpful on PowerBook and iBook keyboards), `Alt` stays free for keymap dead keys, and `Ctrl` text-editing shortcuts work normally. BlueFox also uses MorphOS's top screenbar for menus by default, with an option in Preferences to show an in-window menu bar instead.

## 4. Printing and Direct Network Printers

BlueFox supports **Print Preview**, **Page Setup**, **Save to PDF**, `PS:` and `PRINTER:` output, and direct network **IPP / IPPS** printing without external CUPS wrappers.

To add network printers:

1. Open `about:preferences#powerfox` (the **BlueFox** sidebar category).
2. Under **Printing → IPP network printers**, enter one or more semicolon-separated entries:

```text
Brother=ipp://192.168.1.50:631/ipp/print;Office=ipps://printer.local:443/ipp/print
```

3. Open **File → Print** (`R-Amiga + P`). Your named network printers appear directly in the printer list.

## 5. Shell, Local Paths, and ARexx (`BLUEFOX.1`)

Running `bluefox https://example.com` while BlueFox is already open forwards the address to your active window automatically. You can also type local AmigaDOS paths straight into the address bar, such as `RAM:notes.html` or `Work:Docs/manual.pdf`.

When 68k `rexxsyslib.library` is installed on MorphOS, BlueFox exposes the `BLUEFOX.1` ARexx port:

```rexx
/* Check installed version */
Version FULL bluefox

/* Open a page in a new tab */
RX "ADDRESS 'BLUEFOX.1'; 'OPEN https://morphos-team.net'"

/* Open in a new browser window */
RX "ADDRESS 'BLUEFOX.1'; 'OPENURL https://morphos-team.net NEWWINDOW'"

/* Uniconify and bring BlueFox to front */
RX "ADDRESS 'BLUEFOX.1'; 'SHOW'"

/* Clean shutdown */
RX "ADDRESS 'BLUEFOX.1'; 'QUIT'"
```

## 6. Website Dark Mode and YouTube Lite

- **Website Dark Mode:** Enable **Prefer dark mode on websites** under `about:preferences#powerfox`. Open tabs switch between light and dark themes right away without reloading.
- **YouTube Lite:** Under `about:preferences#advanced` (**YouTube**), you can turn off comments, related videos, Shorts, hover previews, and live chat (skipped by default) to keep YouTube smoother on PowerPC. Heavy ad and tracking data is trimmed automatically before pages render.
