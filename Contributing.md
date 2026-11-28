# Contributing

Sloth OS is made by one person in spare time, so every bit of help counts, and none of it needs programming.

## Tell us what doesn't work

- **From the computer:** Sloth Center → Help and feedback → **Feedback**. Describe it in your own words; the computer's
  information can go along with your personal details hidden (*Show what is sent* shows exactly what goes).
- **On GitHub:** a [bug report](https://github.com/Sloth-OS-Linux/sloth-os/issues). Say which computer, what you did and
  what happened. Screenshots help a lot.
- **Not sure if it's a bug?** Ask in [Discussions → Q&A](https://github.com/Sloth-OS-Linux/sloth-os/discussions).

## Ideas

A feature you miss, something that could be easier, an app that should be in Sloth Welcome:
[Discussions → Ideas](https://github.com/Sloth-OS-Linux/sloth-os/discussions/categories/ideas).

## Share your setup and your games

[Discussions → Show and tell](https://github.com/Sloth-OS-Linux/sloth-os/discussions): your desktop, a game that runs
great, a computer Sloth OS works well on. And turning on sharing in Sloth Center (Windows programs, Steam games) helps
programs start on the first try for everyone; see [Windows programs](Windows-programs#sharing-and-privacy).

## Translations

Every text of Sloth OS is in 50 languages, and native speakers are very welcome to review them. The translations are
JSON files with the English text and its translation, for example
[Sloth Center's](https://github.com/Sloth-OS-Linux/sloth-os/tree/main/files/system/usr/lib/sloth-os/sloth-center/sloth_center/translations).
Open an issue or a pull request with your corrections, or just write the better wording in Discussions.

## Test the next version

The `test/chunked-oci` branch is where new things land first. Its image is built after every change, installed by
clicking through the installer in a virtual machine, and then tried on real computers before a release. If you'd like
to help test it, ask in Discussions.

## Build your own Sloth OS

Sloth OS is built with [BlueBuild](https://blue-build.org) on Universal Blue's Fedora Kinoite images. Fork the
repository, and the GitHub Actions in it build your own signed image. The **Developer panel** in Sloth Center (under
More settings) does the rest without a terminal: connecting your fork, starting builds, creating the signing key,
switching your computer to your build. The [README](https://github.com/Sloth-OS-Linux/sloth-os#first-time-setup-once)
describes the layout of the repository.

## Support the project

Sloth OS is free. If you like it, you can buy the developer a beer: [ko-fi.com/slothos](https://ko-fi.com/slothos).
Recommending it on [DistroWatch](https://distrowatch.com/dwres.php?resource=links#new) helps too.
