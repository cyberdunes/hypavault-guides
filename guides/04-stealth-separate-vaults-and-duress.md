# Guide 4: Stealth Mode, Separate Vaults and the Duress Passcode

[Back to the README](../README.md) · Official pages: [Stealth Mode](https://hypavault.com/features/stealth-mode) · [Additional Vaults](https://hypavault.com/features/additional-vaults) · [Duress Passcode](https://hypavault.com/features/duress-passcode)

HypaVault's core protection is encryption on your phone. On top of that, Pro adds three features for situations where discretion or pressure matters: a lock screen that looks like a calculator or clock, up to three separate vaults, and a duress passcode. This guide explains what each one does, how to set it up, and what it can't do.

All three are part of Pro. The encryption itself is the same on Free and Pro.

## Stealth Mode

Stealth Mode disguises your vault as an ordinary utility. The lock screen becomes a working calculator or an alarm clock, and the app icon can change to match.

Security never depends on the disguise. It's an extra layer, and the vault stays encrypted whether the disguise is on or off. Your vault isn't less secure without Stealth Mode.

### At a glance

| | |
|---|---|
| Lock screens | Light, Dark, Calculator or Clock |
| App icons | HypaVault, Calculator or Clock |
| Wrong tries | Never shown as errors or lockouts |
| Plan | Pro |

### The calculator disguise

The calculator really calculates. Order of operations, %, ± and delete all work.

To open the vault, type your passcode and press =. Any other sum is just arithmetic.

### The clock disguise

The clock shows a list of alarms. To open the vault, tap +, type your passcode as the alarm time and tap Save. Anything else just sets an alarm.

### The app icon

You can choose the HypaVault, Calculator or Clock icon.

- **On iPhone**, the icon changes, but the name under it stays "Hypa", and iOS asks you to confirm the change.
- **On Android**, both the icon and the name change.

### Wrong passcodes

The disguises never say a try was wrong and never show a lockout. A wrong passcode looks like any other number.

### Recovery while disguised

To reach recovery options, press and hold the calculator's display, or the Alarms title on the clock. From there you can use "Forgot Passcode?" with the vault's recovery phrase.

### Set up Stealth Mode

1. Open Settings › Stealth Mode.
2. Choose a lock screen: Light, Dark, Calculator or Clock.
3. Pick the matching app icon when HypaVault offers it.

If Pro ends, the lock screen returns to the passcode screen and the icon to HypaVault. Nothing is deleted.

## Separate vaults

With Pro, one phone can hold up to three separate vaults. One lock screen opens them all, and the passcode you type decides which one opens. Nothing in one vault shows that the others exist.

### At a glance

| | |
|---|---|
| Vaults | Free: 1. Pro: up to 3 on one phone |
| Each vault has | Its own 6-digit passcode and its own 12-word recovery phrase |
| Switching | Lock, then enter another passcode |

### Why separate vaults help

You can keep separate parts of life apart: personal photos, family documents, work contracts or travel papers, each behind a different passcode. Each vault also backs up on its own.

### What stays hidden

- There's no list, no count, no names and no switcher. There isn't a vault switcher anywhere, by design.
- The app never says you've used all your vaults.
- The phone always holds four identical-looking key slots, used or not, so without a passcode there's no list, count or name of vaults anywhere.

### Create another vault

1. Upgrade to Pro.
2. Create a vault with its own 6-digit passcode.
3. Write down that vault's own 12-word recovery phrase.

### Switch vaults

Lock the vault and enter another passcode.

### Recovery with several vaults

Each vault's recovery phrase resets only its own passcode and opens only its own backups. Keep each paper phrase labelled so you know which vault it belongs to.

## The duress passcode

A duress passcode is a second HypaVault passcode for moments when someone forces you to unlock. A normal lock screen protects nothing in that situation.

### What happens when you enter it

- **It looks like a normal unlock.** Nothing on screen looks different.
- **An empty vault opens**, set aside for this when you turned the duress passcode on, with no sign that duress was used.
- **Every other vault on the phone is erased** in one silent step. Their keys are destroyed, so their files can never be decrypted again, and the files are then deleted in the background.

The vault the duress passcode opens is empty. There's no decoy setting, and it can't be filled with decoy files.

### Getting your vaults back

A backup and its recovery phrase bring an erased vault back, so keep a recent backup of each vault somewhere off the phone.

### If you enter it by mistake

It erases everything just the same. Choose a code you won't type by mistake, use it only when you must, and keep your backups current.

### If Pro ends

An existing duress passcode keeps working after Pro ends.

### Set up a duress passcode

1. Back up each vault first.
2. Turn on Duress Passcode in Settings and choose a second passcode.
3. If you're ever forced to unlock, enter the duress passcode.
4. Later, restore your vaults from their backups with their recovery phrases.

## Other protections that apply all the time

These aren't tied to Pro, and they work alongside the features above:

- The vault locks the moment you leave the app, or 30 seconds later if you choose.
- A cover hides the app in the app switcher.
- On Android, screenshots and screen recordings of the app show black. iPhone doesn't allow apps to block screenshots, so HypaVault covers itself in the app switcher and while the screen is recorded or mirrored.
- After 5 wrong tries, the lock screen waits 30 seconds, doubling after each miss, up to an hour.

## Limits to keep in mind

Disguises and separate vaults help with discretion. Like any vault, HypaVault can't protect copies you share out of the vault, malware on the phone, or someone watching while the vault is open. And if you lose both your passcode and your recovery phrase, nobody can get the data back, including Cyberdunes.

## Next guides

- [Guide 5: Photos, videos, audio, files and seed phrases](05-storing-photos-files-and-seed-phrases.md)
- [Guide 3: Backups, recovery and new phones](03-backups-recovery-and-new-phones.md)
