# Signing in: PIN and passwords

All of this is in **Sloth Center → Account and security**.

## PIN

Set a 4-8 digit PIN, and use it instead of your password:

- on the **sign-in screen**,
- on the **lock screen** (Win+L),
- in the **administrator password dialog** (when Sloth OS asks for permission).

Your password keeps working everywhere too. A PIN is never accepted for a remote login, only the password.

### Kept in the security chip (since 2.1)

On a computer with a **TPM** (most PCs from 2016 or later), the PIN is sealed in the chip, which also counts the wrong
tries and slows down guessing. Nothing on the disk can be used to find it out. Sloth Center says when the TPM keeps
your PIN. Without a TPM, the PIN is kept as a protected hash that only the system can read.

An older PIN (set before 2.1) moves into the TPM by itself the next time you type it correctly.

### The PIN opens your saved passwords (since 2.1)

Sloth OS keeps saved passwords (Wi-Fi, network folders, browsers) in the **password store** (KWallet), which opens
with your account password. To make the PIN open it too, like Windows Hello: type your account password once in the
PIN form (*Your account password*). After that, signing in with the PIN opens the password store, and nothing asks
again. If you set your PIN before 2.1, a notification tells you once how to turn this on.

## Fingerprint and security keys

A fingerprint reader (*Add fingerprint*) or a security key (*Add key*: touch it when it blinks) can be set up on
the same page.

## Automatic sign-in

Sloth Welcome and Account and security can turn on automatic sign-in (straight to the desktop, without a password).
Good to know:

- Anyone who turns the computer on gets to your files. Don't use it on a laptop you carry around.
- The password store can't open without a password, so saved passwords (network folders, Wi-Fi) may ask for it once.
  On an encrypted disk, the disk's password at startup opens it.

## When does the computer ask for your password?

Chosen in Sloth Welcome, changed in Account and security: **for every change** (the most secure), or **only for risky
things** (disks, users, startup), the more convenient one.

## Disk encryption

The installer can encrypt the whole disk. Then a password is asked every time the computer starts, and nobody can
read your files if the computer is lost or stolen. Keep that password safe: without it, the files can't be recovered.
