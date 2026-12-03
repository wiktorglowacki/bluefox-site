---
title: "Frequent Questions"
description: "Choosing the right build, upgrading safely, keyboard shortcuts, network printing, streaming support, and reporting bugs."
outputs: ["HTML"]
---

## Which MorphOS version and build do I need?

BlueFox requires **MorphOS 3.20 or newer** (**MorphOS 3.21** recommended) and **1 GB of RAM** (**768 MB minimum**). It comes in two builds so each MorphOS machine gets the best speed:

- **G4 / AltiVec** for PowerMac G4 and G5, PowerBook, Mac mini, iBook, and Pegasos II.
- **X5000 / e5500** for AmigaOne X5000/20 and X5000/40 only. Do not run this build on G4 or G5 machines.

## Why do HTTPS websites show certificate errors or login issues?

Secure websites check your system's UTC clock to verify certificates and login tokens. Make sure your date, time, and timezone are set properly in **System Preferences → Time** (and enable automatic NTP time sync, especially on older Macs with a dead clock battery).

## How do I upgrade without losing bookmarks or logins?

Close BlueFox and replace the application files in your drawer while leaving `PROGDIR:Profiles` untouched. Your bookmarks, logins, and settings stay right where they are.

## What keyboard shortcuts does BlueFox use?

Standard MorphOS `R-Amiga` shortcuts (`R-Amiga+T`, `W`, `L`, `F`, `C`, `V`, `X`, `Z`, `P`, `Q`), matching Ambient and Wayfarer. `L-Amiga` also works for browser shortcuts on laptops with a single Command/Amiga key, while `Alt` keeps dead keys working normally.

## How do I add a network printer?

Open `about:preferences#powerfox` and add your printer under **Printing** as `Name=ipp://host:631/ipp/print` (or `ipps://`), separated by semicolons if you have more than one. Your printers appear directly in the Print dialog without needing CUPS.

## Do Netflix, Spotify Web, or browser video calls work?

No. Copy-protected streaming services (like Netflix, Disney+, and Spotify Web) require Widevine DRM, which isn't available on MorphOS. Browser voice and video calls (WebRTC, such as Google Meet or Discord voice) aren't included either. Regular HTML5 video sites like YouTube work normally.

## Why do some 3D WebGL demos look incomplete on Radeon R500?

Older Radeon R500 cards have tighter 3D hardware limits than modern PCs. When a page asks for effects the card can't run, BlueFox skips them safely, so the browser stays responsive instead of freezing.

## Where should I report bugs?

Open an [issue on GitHub](https://github.com/wiktorglowacki/bluefox/issues) with your MorphOS version, machine and graphics card, the output of `Version FULL bluefox`, and how to reproduce the problem.
