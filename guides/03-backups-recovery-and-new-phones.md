# Guide 3: Backups, Recovery and New Phones

[Back to the README](../README.md) · Official pages: [Encrypted Backups](https://hypavault.com/features/encrypted-backups) · [Your Recovery Phrase](https://hypavault.com/support/recovery-phrase)

Your HypaVault files live only on your phone, and no company server holds a copy. That keeps your files private, and it makes backups and your recovery phrase your safety net. This guide explains how backups work, what to do if you forget your passcode, and how to move your vault to a new phone.

## Encrypted backups at a glance

| | |
|---|---|
| Format | One encrypted .hypa file per vault |
| Opens with | That vault's 12-word recovery phrase |
| Cost | Free on every plan |
| Reminder | When your last backup is more than 14 days old |
| Backup drill | Offered once, when a vault holds 20 items |
| Stored | Wherever you save it |

## Make a backup

1. Tap Back Up Now.
2. HypaVault builds one encrypted .hypa file and checks that it opens.
3. Save the file wherever you like, and keep your recovery phrase safe.

You can save the file to Files, a drive, a computer or a cloud drive of your choice. Backups go only where you put them. Wherever you save it, the file is encrypted, and only the vault's recovery phrase opens it.

### Why "checked before it's saved" matters

Before calling a backup saved, HypaVault opens the finished file to make sure it works. A backup that can't be opened is no backup at all, so this check happens before you rely on it.

### What's inside a backup

A .hypa backup is made of 1 MiB segments, each encrypted with AES-256-GCM and protected against truncation and reordering. It's padded to standard sizes, and it carries no device, name or identity data. So the file itself reveals very little about you or what's inside.

## Check that you can restore

Once a vault holds 20 items, HypaVault offers a one-time backup drill to prove a backup opens. Take the offer. It's the easiest way to find out that you know where the file is and where your paper phrase is, before you ever need them.

## Restore from a backup

Restore from Backup adds back what's missing and removes nothing. Restoring won't delete files you added after the backup was made.

A backup can also bring a vault to a new phone: restore the .hypa file on the new phone with the vault's recovery phrase.

## Your recovery phrase

Your recovery phrase is 12 words HypaVault generates when a vault is created, using the BIP39 standard. They're shown once, can't be copied, and are never stored.

They:

- reset a forgotten passcode,
- open the vault's backups, and
- bring the vault to a new phone.

Every vault has its own phrase, and each phrase works only for its own vault. You can replace a vault's phrase with a new one at any time in Settings › Recovery Phrase.

Write the words on paper and keep them somewhere safe and offline. Anyone who has your recovery phrase can open your backups.

## If you forget your passcode

1. On the lock screen, tap "Forgot Passcode?".
2. Enter the vault's 12-word recovery phrase.
3. Choose a new passcode.

If you use a Stealth Mode disguise, press and hold the calculator's display, or the Alarms title on the clock, for recovery options.

If you have several vaults, enter the phrase of the vault you want to open. Each vault has its own 12 words, and each resets only its own passcode.

Cyberdunes can't reset your passcode instead. It never has your keys, passcode or recovery phrase. If the lock screen makes you wait between phrases, that's the lockout at work: recovery phrase tries are slowed down the same way as passcode tries, starting at 30 seconds after 5 wrong tries and doubling, up to an hour.

If you lose your recovery phrase too, nobody can open the vault, including Cyberdunes.

## Moving to a new phone

There are three ways, none of which involves a HypaVault server.

### Option 1: Restore an encrypted backup

1. Make a fresh backup on the old phone.
2. Copy the .hypa file to the new phone.
3. Install HypaVault and restore the backup with the vault's recovery phrase.

### Option 2: Send the vault over Wi-Fi

With Pro, [Sync with Another Phone](https://hypavault.com/features/sync-with-another-phone) sends an encrypted copy of a vault directly to another phone on the same Wi-Fi network.

1. Put both phones on the same Wi-Fi.
2. Scan each other's QR codes, or copy and paste the codes.
3. Send the vault. A phone that doesn't have it yet opens it with the vault's recovery phrase.

Things to know about sync:

- It goes straight from one phone to the other, encrypted, with no server or relay in between. It doesn't use the cloud.
- It's a one-time send, not continuous background sync. Send again later to copy what's new. The sending phone keeps its vault.
- If the other phone already has that vault, it gets only what's new. Deletions aren't synced.
- It doesn't work over mobile data. Both phones must be on the same local Wi-Fi network.
- Sending needs Pro. Receiving a vault as the first vault on a new phone works on Free.

### Option 3: Restore your whole phone from a backup

If you restore your whole phone from a backup, HypaVault asks for each vault's recovery phrase to bring it over.

### Bring back Pro

Use Restore Purchases, signed in to the same App Store or Google Play account you bought Pro with. Moving your files is a separate, encrypted step.

## Phone backups and HypaVault

- **iPhone:** an iCloud or computer backup may include HypaVault's data in encrypted form, but never the device key, so it opens only with each vault's recovery phrase.
- **Android:** HypaVault's data is left out of Google's cloud backup.

Because of this, make your own encrypted .hypa backups rather than relying on the phone's backup.

## Sharing a vault with someone else

[Share Vault](https://hypavault.com/features/share-vault), part of Pro, hands someone an encrypted copy of a whole vault, opened with a one-time, 25-character share code.

1. Choose Share Vault to make the encrypted copy and its code.
2. Send the file and the code separately, for example the file by email and the code in person. Neither opens the vault alone.
3. The recipient, who needs HypaVault, imports it with their own passcode and a new recovery phrase.

Every file is re-encrypted with new keys when the recipient imports it, so the original file and code can no longer open the copy. A shared vault is a snapshot, not a link: later changes aren't shared. The file carries no device or name data.

To share a single file, use Share. It decrypts a copy for your phone's share sheet, after a warning that the copy leaves the vault unprotected.

## Backups and the duress passcode

If you use a duress passcode, keep a recent backup of each vault somewhere off the phone. When the duress passcode is entered, every other vault's key is destroyed, and a backup and its recovery phrase are what bring an erased vault back. See [Guide 4](04-stealth-separate-vaults-and-duress.md).

## A backup routine

- Make your first backup right after setup.
- Make a new backup when the 14-day reminder appears.
- Do the backup drill when it's offered.
- Back up each vault separately if you have more than one, and label each paper phrase.
- Make a fresh backup before changing phones.

## Next guides

- [Guide 4: Stealth Mode, separate vaults and the duress passcode](04-stealth-separate-vaults-and-duress.md)
- [Guide 2: How HypaVault protects your files](02-how-hypavault-protects-your-files.md)
