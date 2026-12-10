# Troubleshooting

Sloth Center → **Help and feedback** answers the common problems too, without internet.

## The computer doesn't start from the USB stick

- Use the boot menu key (F12, F9 on HP, F8/Esc on ASUS, F11 on MSI) and pick the stick ("UEFI: …").
- Try **another USB stick** and a **USB 3.0 port**: some sticks don't start reliably on every computer.
- Write the stick again with Fedora Media Writer (it checks the stick), or use Ventoy.

## Sloth OS doesn't start

If a start doesn't reach the sign-in screen, the next start shows a menu by itself (or press **Esc** or **Shift**
while the computer starts). Choose the second entry: the previous version. Your files stay.

## An update caused trouble

Sloth Center → Updates → **Back to the previous version**, or a **restore point** from before a bigger change. Your
files and settings stay. See [Updates and restore points](Updates-and-restore-points).

## No internet or Wi-Fi

Sloth Center → System status → **Check Wi-Fi** goes through it step by step: the adapter, the switch, the network, the
signal and the internet. A Realtek Wi-Fi card that keeps dropping has a one-click fix in Advanced settings → Driver
options.

## A file is missing or was overwritten

Sloth Center → File backup keeps the state of your files every hour: right-click a file or folder → *Previous
versions*, or find deleted files there.

## A Windows program or game doesn't start

Sloth Center → Windows programs can **repair** or **reinstall** it. Games → **Will it run?** tells whether other
players could run it, and why not if it is blocked. See [Windows programs](Windows-programs) and
[Games and TV mode](Games-and-TV-mode).

## The disk is full, or the apps' drive is missing

When the system disk is getting full, a notification offers **Clean up…** (what can go, already measured) and moving
the apps to a bigger drive (Sloth Center → Disks → Where apps are stored). If the drive with the apps is unplugged,
the computer still starts, and a red card on Disks says what happened: plug it back in and restart, or choose
**Forget that drive**. An app that can't start because a part is missing gets a **Repair** button on the Apps page.

## No sound, or the wrong speaker

Sloth Center → Drivers and hardware → Sound: choose the speakers or headphones, play a test sound, test the
microphone.

## The screen looks wrong

Sloth Center → Display: the main screen, the refresh rate and the size. If you don't keep a change, it goes back by
itself after 15 seconds. On a high-resolution laptop screen KDE may pick 125 % scaling; change it there if you like.

## The PIN isn't accepted

Your password always works. The PIN works on the sign-in screen, the lock screen and the administrator dialog since
2.1. If it still doesn't, tell us (below). See [Signing in](Signing-in).

## Start over

- **Reset this PC** (Sloth Center): keep your files and reset the system settings, or remove everything.
- **Reinstall:** Sloth Center → Create installation media shows how to make a USB stick. Before reinstalling, save your
  Sloth OS settings to a file (File backup).

## Ask for help

- **Feedback:** Sloth Center → Help and feedback → **Feedback** sends your description (and, if you allow it, the
  computer's information with your personal details hidden) to the developers. *Show what is sent* shows exactly
  what goes.
- **Remote help from someone you know:** Help and feedback → RustDesk. Only with someone you know: Microsoft, your bank
  or Sloth OS never call you to ask for remote access.
- **Community:** [Discussions](https://github.com/Sloth-OS-Linux/sloth-os/discussions) (Q&A), or a
  [bug report](https://github.com/Sloth-OS-Linux/sloth-os/issues).
