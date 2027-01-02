---
title: SailVault
summary: KeePass-compatible password manager for Sailfish OS
platform: Sailfish OS
order: 1
tags: [Rust, C++, Qt, QML]
license: MIT
repository: https://github.com/tordenskjoldsw/harbour-sailvault
download: https://github.com/tordenskjoldsw/harbour-sailvault/releases/latest
icon: img/projects/sailvault/icon.svg
cover:
  path: img/projects/sailvault/cover.png
  alt: "SailVault: password manager for Sailfish OS"
  width: 1080
  height: 540
# The screenshots show a demo database with made-up data.
screenshots:
  - path: img/projects/sailvault/screenshot-1-entries.jpg
    alt: Entry list with groups and entries
    width: 480
    height: 1057
  - path: img/projects/sailvault/screenshot-2-entry.jpg
    alt: An entry with its password hidden
    width: 480
    height: 1057
  - path: img/projects/sailvault/screenshot-3-settings.jpg
    alt: Settings with sync, merge and import
    width: 480
    height: 1057
---

SailVault keeps your passwords in a standard KeePass (KDBX 4) file. No
account, no server, no lock-in: the same file opens in KeePassXC on your
computer.

## Why another password manager

I wanted my passwords on my phone, in a format I control, in
an app that runs sandboxed.

## What it does

- Opens KDBX 4.0 and 4.1 databases with a master password, a key file or
  both
- Opens databases that KeePassXC protected with a YubiKey
  (challenge-response), with the key held to the phone over NFC; every save
  needs the key too, as in KeePassXC
- Reopens a locked database with a PIN, if you turn that on: one try, for 1
  to 12 hours after the master password
- Creates, edits, moves and deletes entries and groups, with entry history
  and a recycle bin as in KeePassXC
- Adds older KDBX 3.1 databases by storing them as KDBX 4 with Argon2id;
  the original file stays unchanged
- Syncs with your own Nextcloud and merges changes made on both sides, the
  way KeePassXC does
- Imports Bitwarden and Vaultwarden JSON exports
- Adds databases and key files from a memory card
- Rates passwords with the same estimator as KeePassXC and lists the weak
  ones in a report
- Clears the clipboard after 30 seconds and locks after five minutes
  without use

It deliberately does not generate TOTP codes, unlock with the fingerprint
reader or autofill. The
[README](https://github.com/tordenskjoldsw/harbour-sailvault#what-sailvault-does-not-do)
explains why. Adding a YubiKey to a database or removing it is done in
KeePassXC.

## Security

SailVault connects to nothing but your own Nextcloud, and only once you
set up sync. It never writes decrypted data to disk. The
[threat model](https://github.com/tordenskjoldsw/harbour-sailvault/blob/main/docs/threat-model.md)
describes what it protects against and where its limits are, also those of
the PIN and the YubiKey. Please report
vulnerabilities privately as described in
[SECURITY.md](https://github.com/tordenskjoldsw/harbour-sailvault/blob/main/SECURITY.md).

## Status and install

SailVault is written for Sailfish OS 5.2 and tested on the Jolla Phone. It
is available in the Jolla Store (Harbour). The YubiKey support is tested
with a YubiKey 5C NFC only. New versions appear on
[GitHub](https://github.com/tordenskjoldsw/harbour-sailvault/releases/latest)
first, as the store review takes a while. You can also build the RPM
yourself as described in the
[README](https://github.com/tordenskjoldsw/harbour-sailvault#building).

## Contributing

Bug reports and ideas are welcome as
[issues](https://github.com/tordenskjoldsw/harbour-sailvault/issues). If you
plan a pull request, please open an issue first. Never attach a real
database or export, not even an encrypted one.
