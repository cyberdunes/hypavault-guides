# Guide 5: Storing Photos, Videos, Audio, Files and Seed Phrases

[Back to the README](../README.md) · Official pages: [All features](https://hypavault.com/features)

HypaVault keeps photos, videos, recordings, files and seed phrases in one vault, with five tabs: Photos, Videos, Audio, Notes and Files. Everything is encrypted on your phone before it's saved. This guide explains how to use each part well.

## What happens to everything you add

The same four things happen to every photo, video, recording, note and document you add, on every plan:

1. **You add it**, from the in-app camera or recorder, your photo library, or any file on your phone.
2. **It's encrypted** with AES-256-GCM on the phone, with the file's own random 256-bit key, in 4 MB pieces.
3. **It's checked**: compared against the original before it counts. Changes save all at once or not at all.
4. **It's saved** on your phone only, with its name, folder and thumbnail encrypted too.

## Photos

The Photos tab keeps private photos encrypted and out of your gallery.

- **In-app camera.** Photos you take with Take Photo go straight into the vault. Nothing is saved to your phone's gallery.
- **Importing.** Import from Photo Library. Each photo and its thumbnail is encrypted before it's written to your phone.
- **Browsing.** Photos sit in a grid grouped by month, newest first. Pinch to change the grid size, and zoom up to 10× in the viewer.
- **Thumbnails** are encrypted like the photos, and they're decrypted only as they scroll into view.
- **Folders.** The Photos tab shows every photo wherever it's filed, and the Files tab lets you organise them into nested folders.

### Clearing originals

HypaVault doesn't remove photos from your gallery automatically. After an import, it offers to remove the originals and explains how.

- **iPhone:** delete the originals in the Photos app, including the Recently Deleted album, and check any cloud photo backup.
- **Android:** delete the originals in your gallery app and any cloud photo backup.

The copies in HypaVault stay encrypted on your phone.

## Videos

The Videos tab is where private videos are recorded, encrypted and played without passing through your gallery.

- The in-app camera records video directly into HypaVault. Nothing is saved to your gallery.
- Imported videos are encrypted before they're saved.
- Each file is stored in encrypted 4 MB pieces, so large videos stream piece by piece as they play. They're never decrypted whole or saved back to your gallery.
- The Videos tab shows every video in the vault, wherever it's filed, newest first and grouped by month.
- You can share a video out of the vault. Share decrypts a copy for your phone's share sheet, after a warning that the copy leaves the vault unprotected.

To hide videos on iPhone, import them from Photo Library or record them with the in-app camera, then delete the originals in the Photos app, including Recently Deleted.

## Audio

HypaVault's recorder records audio straight into your encrypted vault, never into your phone's own storage.

1. Tap + and choose Record Audio.
2. Record, pausing and resuming as you need. The full-screen recorder shows a large timer and a live waveform.
3. Name the recording and save it, encrypted.

Until you save it, the recording exists only in memory, so leaving the app mid-recording keeps nothing.

The Audio tab lists every recording and audio file, with a built-in player and scrubber. One clip plays at a time. You can also import audio files you already have, and they're encrypted like everything else.

## Files and documents

The Files tab is a full file manager for passports, IDs, PDFs and any other file type, kept in nested folders on your phone.

- **Any file type:** PDFs, documents, spreadsheets, archives and anything else. Each type keeps its own colour and icon.
- **Nested folders**, with a tappable path back up. Drag items onto a folder to move them.
- **Views and sorting:** List or Icons, sorted by name, date, size or type, with the choice saved per folder. Move, copy and rename one item or many.
- **Encrypted names:** file contents, every file and folder name, and the folder structure itself are encrypted.
- **Search** finds anything in the open vault by name.
- **Delete** asks first, and it's permanent.
- **Sharing** decrypts a copy for your phone's share sheet, after a warning that the copy leaves the vault unprotected.

To add files, tap + and choose Import Documents or New Folder.

Keeping ID documents in HypaVault means they're encrypted on your phone, kept apart from your normal files, and never uploaded anywhere.

## Notes

Text notes are written in the app and save as you type, encrypted. Use them for anything private that you'd rather not keep in an ordinary notes app.

## Seed phrase notes

A seed phrase note holds a crypto wallet's 12 or 24-word phrase in a numbered grid.

- **Hidden until you hold.** The words show only while you press and hold, then hide again.
- **Discreet in the list.** A 12-word phrase reads "12 words, hidden", so a glance gives nothing away.
- **Paste a whole phrase** at once to fill the grid.
- **Clipboard.** Copied secrets clear from the clipboard after 60 seconds.

To create one, tap + and choose New Note, then pick a seed phrase note. Type or paste the words. They're encrypted as they save.

### Why not a screenshot?

Screenshots sit in your gallery, and often in a cloud photo backup, where malware can scan for them. An encrypted note keeps the words out of both.

The safest place to store a seed phrase starts with a paper copy somewhere safe. For a digital copy, use an encrypted note instead of a screenshot, email or ordinary notes app. See the HypaVault blog post [Where to Store a Seed Phrase, and Where Not To](https://hypavault.com/blog/where-to-store-a-seed-phrase).

### Seed phrase or recovery phrase?

They're different things:

| | Seed phrase note | HypaVault recovery phrase |
|---|---|---|
| What it holds | Your crypto wallet's words | The 12 words HypaVault gives each vault |
| What it does | Lets a wallet be restored | Resets the vault's passcode, opens its backups, brings it to a new phone |
| Where it lives | In the Notes tab, encrypted | On paper, written down by you |

Store a BIP39 passphrase and your HypaVault recovery phrase apart from the seed phrase itself.

## How many items can I keep?

The Free plan holds 50 photos, 5 videos, 5 notes, 5 audio clips and 5 other files, counted across the whole phone. Pro removes the limits on every kind of file. On either plan, reaching a limit never locks anything away: everything you've stored stays viewable and exportable.

## Back up what you store

Everything in this guide lives only on your phone. Back Up Now puts everything in the vault into one encrypted file, free on every plan. See [Guide 3](03-backups-recovery-and-new-phones.md).

## Next guides

- [Guide 6: Plans, platforms and frequently asked questions](06-plans-platforms-and-faq.md)
- [Guide 1: Getting started](01-getting-started.md)
