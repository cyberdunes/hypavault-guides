# Guide 2: How HypaVault Protects Your Files

[Back to the README](../README.md) · Official details: [HypaVault Security](https://hypavault.com/security)

HypaVault encrypts everything you store with AES-256-GCM on your phone before it's saved, and nothing you store ever reaches Cyberdunes. This guide explains how, in plain words, then lists the technical details and the standards behind them.

## The short version

- Every file is encrypted on your phone before it's saved.
- Each vault has its own random 256-bit key, and every file has its own key too.
- Names, folders, notes and thumbnails are encrypted as well as file contents.
- Your passcode is stretched and tied to a key that stays in your phone's secure storage.
- There's no account, and no HypaVault server holding your files.

## A key for every file

Each file is encrypted with AES-256-GCM, with its own random 256-bit key, in 4 MB pieces. Large videos can therefore stream piece by piece as they play, instead of being decrypted whole.

Giving every file its own key limits how much any single key protects. And because each vault has its own random 32-byte vault key, separate vaults on the same phone are protected separately.

## Everything around the file is encrypted too

It's easy to focus on the files themselves and forget the supporting data. A file name like "passport-scan.pdf", a folder called "Medical", or an unencrypted thumbnail can reveal a lot without anyone opening the file.

In HypaVault, the following are all encrypted:

- File contents
- Thumbnails
- Every name: files, folders, notes and vaults
- Notes and seed words
- The folder structure
- Settings, the plan and counts

Thumbnails are decrypted only as they scroll into view.

## Your passcode is the lock

A 6-digit passcode is short, so it needs help to resist guessing. HypaVault gives it two kinds of help.

First, the passcode is stretched with Argon2id, a memory-hard function designed to make each guess cost time and memory. Then it's bound to a device key kept in your phone's secure storage.

Second, that device key stays on the device:

- **iPhone and iPad:** a Keychain item for this device only, not in iCloud or computer backups.
- **Android:** a key wrapped by a non-exportable Android Keystore key, in StrongBox when the phone has it, and not in Google cloud backup.

Because the device key isn't in those backups, a copy of the vault's files taken from somewhere else isn't enough to start guessing the passcode.

## Guessing is slowed down

After 5 wrong tries, the lock screen waits 30 seconds. The wait doubles after each miss, up to an hour. Recovery phrase tries are limited the same way.

## Nothing to find

On a phone with HypaVault, the storage always holds four identical-looking key slots, used or not. They're indistinguishable from random. An unlock tries all four at once, and a miss gives the same answer whatever the reason.

That means that without a passcode there's no list, count or name of vaults anywhere. Nobody examining the phone's storage can tell whether you have one vault or three. See [Guide 4](04-stealth-separate-vaults-and-duress.md) for how separate vaults work.

## Your recovery phrase

Each vault gets 12 words when it's created. They use the BIP39 standard, with 128 bits of entropy. They're shown once and never stored.

The recovery phrase opens your backups and resets a forgotten passcode. If you lose both your passcode and your recovery phrase, nobody, including Cyberdunes, can get the data back.

## Safe under pressure

With Pro, a duress passcode looks like a normal unlock, silently erases every other vault's key and opens an empty vault. One write overwrites every other vault's key slot with random bytes, and their files are then deleted in the background. A backup and its recovery phrase bring an erased vault back.

## Covered when you leave

The vault locks when you leave the app, or 30 seconds later if you choose, and a cover hides it in the app switcher.

- **Android:** screenshots and screen recordings of the app show black.
- **iPhone:** apps can't block screenshots, so HypaVault covers itself in the app switcher and while the screen is recorded or mirrored.

Seed phrase words show only while held, and copied secrets clear from the clipboard after 60 seconds.

## Kept safe, and checked

- Every file is verified after import: it's compared against the original before it counts.
- Changes are written with journaled, all-or-nothing writes, so nothing is half saved.
- A weekly spot check looks at 24 random pieces for damage.
- Backups, shared copies and sync are encrypted on the phone, padded to a standard size, and carry no device, name or identity data.

## Technical details

| What | How |
|---|---|
| Encryption at rest | AES-256-GCM, a random 12-byte IV per piece and a 16-byte tag. Each file is split into 4 MB pieces, and each file has its own random 256-bit key. |
| What's encrypted | File contents, thumbnails, every name (files, folders, notes, vaults), notes and seed words, folder structure, settings, the plan and counts. |
| Vault key | 32 random bytes per vault. Sub-keys are derived with HKDF-SHA-256. |
| Passcode | 6 digits, stretched with Argon2id (19 MiB memory, 2 iterations), then bound to the device key with HMAC-SHA-256. |
| Device key | iOS: a Keychain item for this device only, not in iCloud or computer backups. Android: a key wrapped by a non-exportable Android Keystore key (StrongBox when the phone has it), not in Google cloud backup. |
| Recovery phrase | 12 words, BIP39 standard, 128 bits of entropy. Stretched with Argon2id (64 MiB, 3 iterations). Never stored. |
| Key slots | Four fixed slots on every phone, used or not, indistinguishable from random. An unlock tries all four at once, and a miss gives the same answer whatever the reason. |
| Lockout | 5 wrong tries: 30 seconds. Then doubling with each try, capped at 1 hour. |
| Duress | One write overwrites every other vault's key slot with random bytes. Their files are then deleted in the background. |
| Backups (.hypa) | 1 MiB segments, each AES-256-GCM, protected against truncation and reordering. Padded to standard sizes, with no device or identity data. Opened by the recovery phrase. |
| Shared copies | Wrapped by a one-time 25-character share code (125 bits) through Argon2id, and re-encrypted with new keys when the recipient imports them. |
| Sync | WebRTC directly between the two phones, with no STUN, TURN or signalling server, so it only works on the local network. Paired by QR codes carrying a one-time 32-byte pairing key, which seals every piece on top of WebRTC's own encryption. |
| Network | The app's interface makes no network calls of its own. The only outside service is RevenueCat, for purchases. |
| Integrity | Verified imports, journaled all-or-nothing writes, and a weekly check of 24 random pieces. |

## Standards

The cryptography comes from published standards, not methods invented for the app.

| Standard | Where HypaVault uses it |
|---|---|
| NIST FIPS 197, Advanced Encryption Standard (AES) | AES with a 256-bit key, the cipher that encrypts every file, name, note and thumbnail |
| NIST SP 800-38D, Galois/Counter Mode (GCM) and GMAC | GCM, the authenticated encryption mode applied to every piece, with a random 12-byte IV and a 16-byte tag |
| RFC 9106, Argon2 Memory-Hard Function | Argon2id stretches the passcode (19 MiB, 2 iterations), the recovery phrase (64 MiB, 3 iterations) and share codes |
| RFC 5869, HMAC-Based Key Derivation Function (HKDF) | HKDF-SHA-256 derives each vault's sub-keys from its 32-byte vault key |
| RFC 2104, HMAC | HMAC-SHA-256 binds the stretched passcode to the device key |
| BIP39, Mnemonic Code for Generating Deterministic Keys | The word list behind the 12-word recovery phrase |
| Apple Platform Security, Keychain Data Protection | How iOS protects the device key |
| Android Developers, Android Keystore System | How Android keeps the device key non-exportable |

The [security page](https://hypavault.com/security) links to each primary source.

## What HypaVault knows about you

What HypaVault knows about you is short: what you bought, and nothing you stored.

- **Setup is just a passcode.** You never give HypaVault an email, a phone number or a sign-in.
- **Your files stay on your phone.** Nothing you store reaches Cyberdunes. Backups go only where you save them.
- **Purchases, and only purchases.** The App Store or Google Play takes the payment. RevenueCat receives the store's record of the purchase and an anonymous ID, never vault content, names or personal details.
- **No ads.** HypaVault carries no advertising and has no ad or analytics software inside.

Your vault doesn't need the internet. The app goes online only to check Pro purchases with RevenueCat, when you buy or restore Pro and from time to time when it opens. Support emails and diagnostic reports reach Cyberdunes only if you send them.

## What HypaVault can't protect

HypaVault protects what's inside a locked vault. It can't protect:

- **Copies you take out.** Sharing a file out of the vault hands over a decrypted copy. Photos you import stay in your gallery, and any cloud photo backup, until you delete them there.
- **A compromised phone.** Malware, or someone watching while the vault is open, can see what you see. Anyone with your recovery phrase can open your backups. On iPhone, apps can't block screenshots.
- **Losing both keys.** Lose both your passcode and your recovery phrase, and the data is gone for good. Nobody can recover it, including Cyberdunes.

Being clear about these limits is part of using any vault well.

## Next guides

- [Guide 3: Backups, recovery and new phones](03-backups-recovery-and-new-phones.md)
- [Guide 1: Getting started](01-getting-started.md)
