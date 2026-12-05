# Windows programs

**Double-click an .exe or .msi** (or a disc image) and Sloth OS installs or runs it, without Steam and without any
setup. Many programs work this way; not all do. This page explains how it works and where it falls short. The
website's guide: [Windows apps](https://sloth-os-linux.github.io/windows-apps.html).

## How it works

- Behind the scenes Sloth OS uses **Proton** (through umu-launcher), the same technology Steam uses for games, with
  the system's Wine as a fallback. Since 2.2 it is UMU-Proton 11 with its runtime, both already in the system, so an
  .exe starts at once, even without internet.
- **Each program gets its own space**, so a setting that helps one program can't break another.
- Installed programs appear in the Start menu, and in Sloth Center → **Windows programs**, where you can start,
  repair, reinstall or remove them, and mark one as a game (then it shows on the Games page too).
- You never see the words "Wine", "prefix" or "Proton version": you see the program's name, a progress bar and a plain
  sentence.

## What Sloth OS tries

1. **Recognize the program** from the file itself and from a shared database of games.
2. **Apply known fixes:** launchers such as Battle.net, EA app and Ubisoft Connect have their own recipes.
3. **Diagnose a failed start** from the program's log (a missing component, a graphics problem).
4. **Try another setup** if needed, and **remember the one that worked** for that program.
5. **Recover from a regression:** if an update breaks a program that worked, it stays on its last working version.

When a program has a better Linux version (Discord, Chrome, Teams, Epic and GOG through Heroic), Sloth OS offers that
first.

## Limits

Some programs depend on drivers, anti-cheat systems, copy protection or services that this compatibility layer can't
provide. A game may work today and stop after an update. For important work, prefer a native Linux or web version
where there is one, and keep backups.

## Sharing and privacy

If you say yes (Sloth Welcome, or Sloth Center later), Sloth OS shares anonymously which setting made a program start,
so it starts on the first try on other Sloth OS computers too. Only the setting, the graphics card's maker and a
fingerprint of the program are sent: not your name, not your files, not the program's name, not when or how much you
use it. Since 2.1 Steam games have their own switch. Getting the settings that worked for others needs no sharing.
Details: [Privacy](https://sloth-os-linux.github.io/privacy.html).
