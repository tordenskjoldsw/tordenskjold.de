---
title: The bug only KeePass 2 noticed
summary: How SailVault saved files that KeePassXC opened and KeePass 2 refused, and what I test differently now.
date: 2026-12-29
project: sailvault
---

[SailVault](/projects/sailvault) promises that your passwords stay in a
standard KeePass file which other programs can open. Then someone reported
in the forum that KeePass 2 refused a database after SailVault had saved
it: "Unknown key derivation function".

## Finding it

I went straight into the code and tried to understand what was happening.
It took some testing until I had it.

A KeePass file says which method turns the master password into the
encryption key. One of these methods, AES-KDF, has two identifiers, an
older and a newer one. SailVault wrote the newer one, which KeePass 2 does
not know. KeePassXC reads both, but always writes the older one itself.
Now SailVault does the same.

## Who was affected

Only databases that use AES-KDF and are also opened in KeePass 2. Databases
created in SailVault use Argon2 and never had the problem. No data was
lost: saving the file once with the fixed version makes it readable for
KeePass 2 again.

## Why my tests missed it

I had tests that open the saved files in another program and compare the
content. But that program was always KeePassXC, and it accepts more than
KeePass 2 does. My tests showed that the files work in KeePassXC, not that
they work everywhere.

Now every change I push is also checked against KeePass 2. The
[test](https://github.com/tordenskjoldsw/harbour-sailvault/blob/main/tools/check-keepass2.sh)
saves a set of databases with SailVault's code, opens them in KeePass 2
and compares what it reads. With the old code, it fails.

## Getting the fix out

Once the fix worked, I put
[SailVault 0.8.3](https://github.com/tordenskjoldsw/harbour-sailvault/releases/tag/0.8.3)
on GitHub right away. The review queue of the Jolla Store is long at the
moment, and I can't let people wait that long for a fix. The store gets
the same version, just later.

[SailToken](/projects/sailtoken) had the same bug, because it uses a copy
of SailVault's KeePass code. I fixed the code there on the same day, but
only released it today, as
[version 0.6.1](https://github.com/tordenskjoldsw/harbour-sailtoken/releases/tag/0.6.1).
That should have been faster.

Thank you to the person who reported it. If one of my apps does something
odd with your files, please tell me, in the forum or on GitHub.
