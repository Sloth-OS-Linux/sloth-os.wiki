# Games and TV mode

Sloth OS is ready for games out of the box: Proton, GameMode, gamescope and MangoHud are in the system, the
graphics driver (NVIDIA too) is set up by itself, and controllers work. Steam itself is not preinstalled: pick it in
Sloth Welcome (or install it later from Discover).

## Game stores

Pick them in Sloth Welcome → Games:

- **Steam**, with Proton turned on for every game by default.
- **Heroic** for Epic Games, GOG and Amazon games (made for Linux, more reliable than the Windows launchers).
- **Lutris**, **itch**, **Prism Launcher** (Minecraft), **Sober** (Roblox), **RetroArch** (classic consoles).
- Windows launchers: **Battle.net**, **EA app**, **Ubisoft Connect**, **Rockstar Games Launcher**. They install like
  on Windows, and run as [Windows programs](Windows-programs).

## Games on another drive

Since 2.3, Steam, Heroic, Lutris and Bottles see every drive in the computer and USB drives too, so a game library
can be on any of them. Sloth Center → Games → **Drives for games** gives Steam a library on another drive in a click,
and **Move all games here** moves every installed Steam game there with one progress bar. Other apps reach your
drives only through the Open and Save windows, which keeps your files safe from them.

## Game clips

Since 2.4, like the Game Bar on Windows. Turn it on in Sloth Center → Games → **Game clips** (it installs GPU Screen
Recorder once). While a game runs, **Meta+Alt+G** saves its last moments (15 seconds to 2 minutes, you choose) and
**Meta+Alt+V** starts and stops a recording. The videos go to Videos, named after the game. The graphics card does
the encoding, so the game stays fast.

## Mods

Sloth Center → Games → **Mods** installs Limo (a mod manager) from Discover, opens Nexus Mods' "Mod Manager
Download" button in it, and lists the steps in Limo's own words: import the game from Steam, add a mod, Deploy.

## One library: Sloth Center → Games

Every game in one place, with its cover and a **Play** button: Steam, Heroic, Flatpak games and Windows games. For
each game you can choose:

- **FPS display** (frame rate and temperatures on top of the game),
- **more power** (the best performance mode while it runs),
- **upscaling** (sharper picture at a lower resolution).

The change takes effect the next time the game starts.

## Game mode

While a game runs, Sloth OS gets the computer ready for it by itself: notifications wait (Do Not Disturb), the
computer uses its best performance mode when plugged in, and updates and backups wait until you stop playing.
Afterwards everything goes back. A switch on the Games page turns it off.

## TV mode

Steam's big-screen interface on the whole screen, made for a controller and a TV, like a game console, with Sloth
OS's own start-up video.

- **Start it** from the Start menu (*TV mode*), from Sloth Center → Games, or with the button next to the power
  buttons in the Mac-like and ChromeOS-like layouts.
- **All your games are there:** the ones that are not from Steam (Heroic's Epic, GOG and Amazon games, Flatpak games,
  Windows games) show up in TV mode's library with their pictures and start from there.
- **Switch to Desktop** in Steam's power menu brings back the desktop as you left it, with your open programs.
  **Sleep**, **Restart** and **Shut Down** do what they say.
- TV mode needs Steam to have been opened once on the desktop (to sign in).

## Will it run?

Sloth Center → Games → **Will it run?**: type a game's name to see how well it runs on Sloth OS, from thousands of
players' reports (ProtonDB and AreWeAntiCheatYet). When a game is blocked by its makers (anti-cheat that doesn't allow
Linux), it says so plainly, and whom to ask.

## When a Steam game doesn't start

If a Steam game closes right after it starts, a notification says so, with **Look into it**. Sloth Center then
explains in plain words what may be wrong, and can try known fixes one by one (each with an Undo). Since 2.1 it also
offers the setting that worked for other Sloth OS players, with how many players it helped and when.

## Game saves

Many games keep their saves only on the computer. Sloth Center → Games → **Game saves** backs them up every hour
(Steam, Heroic and Windows games, with Ludusavi) and can put an earlier save back if a game breaks it.
