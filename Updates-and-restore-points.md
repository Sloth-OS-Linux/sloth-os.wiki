# Updates and restore points

## How updates work

Sloth OS updates itself in the background as **one complete, signed system image**. Only the parts that changed are
downloaded, so a typical update is a few hundred MB. Sloth OS only accepts images signed by Sloth OS.

- When an update is ready, a notification offers **Restart now**. The new version starts at the next restart; until
  then you can keep working.
- **When:** Sloth Center → Updates → choose the hour updates download. **Quiet hours** (for example 22:00-08:00) keep
  restart reminders away while you play or watch.
- **Apps** (the ones from Sloth Welcome or Discover) update themselves once a day, except on a mobile or other metered
  connection.
- **Windows programs:** since 2.1 their updates are listed on the Updates page too, so every update is in one place.
- **Firmware:** Sloth Center → Updates → Computer firmware checks for BIOS and device firmware updates from their
  makers. They never install by themselves.
- **New Sloth OS versions** (2.0, 2.1, …) come the same way, as a normal update. After one, a notification tells you
  what is new, and the Updates page shows it.

## Going back

- **Back to the previous version:** Sloth Center → Updates → *Back to the previous version* returns to the version
  before the last update. Your files and settings stay.
- **If Sloth OS doesn't start:** the next start shows a menu by itself (you can also press **Esc** or **Shift** while
  it starts). Choose the second entry: the previous version.

## Restore points (since 2.1)

Before a bigger change, Sloth OS keeps the system as it was:

- a new taskbar layout,
- switching the graphics driver (for example AMD/Intel ↔ NVIDIA),
- Advanced settings (driver options, kernel parameters, system packages),
- loading a settings file.

**Sloth Center → Updates → Restore points** lists them and takes one back after a restart, like System Restore on
Windows. You can also delete the ones you don't need.

## Your own files

Your files are protected separately from the system:

- **Previous versions:** Sloth Center → File backup keeps the state of your home folder every hour. Right-click a file
  or folder → *Previous versions*, or find deleted files there.
- **Backups to an external drive:** one click in File backup.
- **Your Sloth OS settings in a file:** File backup → save settings, for a reinstall or another computer.
- **Game saves:** Sloth Center → Games → Game saves backs them up every hour (Steam, Heroic and Windows games).
