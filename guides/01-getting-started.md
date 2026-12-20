# Guide 1: Getting Started with HypaVault

[Back to the README](../README.md) · Official guide: [Set Up HypaVault and Find Your Way Around](https://hypavault.com/guides/set-up-hypavault)

HypaVault asks for very little to get started: a 6-digit passcode, and a moment to write down 12 words. This guide walks through setup, then shows you around the vault, so you know where everything lives before you add your first file.

## Before you start

You'll need:

- An iPhone (iOS 16 or later), an iPad, or an Android phone or tablet (Android 10 or later)
- A pen and paper for your recovery phrase

There's no account to create. HypaVault never asks for an email, phone number or sign-in.

## 1. Install the app

Download HypaVault from the App Store on iPhone or iPad, or from Google Play on Android. The download links are on [hypavault.com](https://hypavault.com). Once it's installed, look for "Hypa" on your home screen: that's the short name under the icon.

## 2. Choose your passcode

1. Open HypaVault.
2. Choose a 6-digit passcode. That's the whole sign-up.
3. Write down the 12-word recovery phrase HypaVault shows you next.

Weak codes, such as runs like 123456 or repeats like 111111, are refused. Choose something you can remember but that isn't an obvious pattern, and don't reuse your phone's own unlock code.

Your passcode is the lock on the vault. It isn't stored as-is. It's stretched with Argon2id and combined with a device key kept in your phone's secure storage, so a copy of the vault's files from a backup isn't enough for anyone to start guessing it. [Guide 2](02-how-hypavault-protects-your-files.md) explains this in more detail.

## 3. Keep your recovery phrase on paper

The 12 words are your recovery phrase. They're generated with BIP39, the same standard crypto wallets use. They're shown once, can't be copied, and are never stored, so write them on paper and keep the paper somewhere safe, away from the phone. Don't take a screenshot of them: a picture would sit in your gallery and possibly a cloud photo backup.

Your recovery phrase does three things:

- It resets your passcode if you forget it.
- It opens your vault's backups.
- It brings your vault to a new phone.

If you lose both your passcode and your recovery phrase, nobody can open the vault, including Cyberdunes. The paper copy is your way back in.

Your recovery phrase is not a crypto wallet seed. It uses the same BIP39 word standard, but it belongs to one HypaVault vault and works only for that vault and its backups. If you want to store your crypto wallet's words in HypaVault, they go in a seed phrase note (see [Guide 5](05-storing-photos-files-and-seed-phrases.md)).

Support will never ask for your recovery phrase.

## 4. Find your way around

Your vault has five tabs. You switch between them from the floating capsule at the bottom of the screen, called the island. The + button beside it adds things.

| Tab | What it shows |
|---|---|
| Photos | Every photo in the vault, wherever it's filed, newest first and grouped by month |
| Videos | Every video in the vault, wherever it's filed, newest first and grouped by month |
| Audio | Every recording and audio file, with a built-in player |
| Notes | Text notes and seed phrases |
| Files | A full file manager, with folders inside folders |

A photo can show in both Photos and Files. Photos and Videos gather every photo and video wherever it's filed, while Files shows each one inside its folder. It's the same item in two views.

Tap any item to open it full screen. Swipe between items, pinch to zoom up to 10×, play videos, and read PDFs and text. On the Photos or Videos grid, pinch to change the size of the thumbnails.

Search finds anything in the open vault by name, with Browse tiles for folders, photos and videos, documents and notes, plus your recent items.

## 5. Add your first files

Tap + to see everything you can add:

- **Take Photo**: use the in-app camera. Photos and videos taken this way go straight into the vault and never reach your gallery.
- **Photo Library**: import photos and videos you already have.
- **Import Documents**: bring in PDFs, documents, spreadsheets, archives or any other file.
- **Record Audio**: record a voice note straight into the vault.
- **New Note**: write a text note or a seed phrase note.
- **New Folder**: create a folder to organise your files.

Each import is decrypted again and compared with the original before it counts, and every change saves completely or not at all, so nothing is ever half saved.

### What happens to originals in your gallery

Imported photos and videos stay in your gallery until you delete them there. After an import, HypaVault offers to remove the originals and explains how, because Recently Deleted and any cloud photo backup may still hold copies. On iPhone, remember to empty Recently Deleted. If your gallery backs up to iCloud or Google Photos, check there too.

## 6. Make your first backup

Your files live only on your phone, so a backup is your safety net.

1. Tap Back Up Now.
2. HypaVault builds one encrypted .hypa file of the vault and checks that it opens.
3. Save the file wherever you like: Files, a drive, a computer or a cloud drive of your choice.

Backups are free on every plan, and they open only with the vault's recovery phrase. HypaVault reminds you when your last backup is more than 14 days old. See [Guide 3](03-backups-recovery-and-new-phones.md) for the full picture.

## 7. Make it yours

- **Appearance.** Choose Light, Dark or Automatic. The choice applies to every screen.
- **Language.** Pick English, Simplified Chinese, Hindi, Spanish or French. Automatic follows your phone.
- **Auto-Lock.** By default the vault locks the moment you leave the app. If you'd rather have a moment, choose 30 seconds instead. A cover hides the app in the app switcher.

On iPad, layouts are designed for the larger screen, with more columns, a split-view Settings, all orientations, Split View and Stage Manager.

## 8. Know your limits, and what comes next

The Free plan includes the full encrypted vault with the camera, recorder, file manager, notes, seed phrase notes, search, backups and restore. It holds 50 photos, 5 videos, 5 notes, 5 audio clips and 5 other files, and one vault. The limits are counted across the whole phone.

If you reach a limit, nothing is locked or deleted. Everything you've stored stays viewable and exportable. You just can't add more of that kind until you upgrade or make room.

Pro removes the limits and adds up to three vaults, a duress passcode, Stealth Mode, phone-to-phone sync and Share Vault. See [Guide 6](06-plans-platforms-and-faq.md).

## Setup checklist

- [ ] Installed HypaVault
- [ ] Chose a 6-digit passcode I can remember
- [ ] Wrote the 12-word recovery phrase on paper and stored it away from the phone
- [ ] Added my first files
- [ ] Deleted imported originals from the gallery and Recently Deleted, if I wanted them gone
- [ ] Made my first backup and saved the .hypa file somewhere I can find it

## Next guides

- [Guide 2: How HypaVault protects your files](02-how-hypavault-protects-your-files.md)
- [Guide 3: Backups, recovery and new phones](03-backups-recovery-and-new-phones.md)
