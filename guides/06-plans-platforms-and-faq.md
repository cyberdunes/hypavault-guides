# Guide 6: Plans, Platforms and Frequently Asked Questions

[Back to the README](../README.md) · Official pages: [Pricing](https://hypavault.com/pricing) · [FAQ](https://hypavault.com/faq)

This guide covers what the Free and Pro plans include, where HypaVault runs, and answers to common questions.

## Free and Pro

HypaVault's encrypted vault is free, backups included. Pro is for when your vault outgrows the limits or you want features like Stealth Mode, separate vaults or a duress passcode.

Every plan uses the same encryption: AES-256-GCM, a key for every file, and a 12-word recovery phrase.

| | Free | Pro |
|---|---|---|
| Price | $0 | $24.99 a year, or $39.99 once (Lifetime) |
| Free trial | Not included | 3 days, yearly plan |
| Photos | 50 | Unlimited |
| Videos | 5 | Unlimited |
| Notes and seed phrases | 5 | Unlimited |
| Audio clips | 5 | Unlimited |
| Other files | 5 | Unlimited |
| Vaults on one phone | 1 | Up to 3 |
| Duress passcode | Not included | Included |
| Stealth Mode lock screens and icons | Not included | Included |
| Auto-Lock and privacy cover | Included | Included |
| Lockout after wrong tries | Included | Included |
| Encrypted backup and restore | Included | Included |
| Sync with another phone | Receive on a new phone | Send and receive |
| Share Vault | Not included | Included |

Prices are US prices. Your App Store or Google Play shows the price in your currency, which may differ by country.

### The free trial

Choose the yearly plan and start your 3-day trial. Every Pro feature unlocks right away. Cancel at least 24 hours before the trial ends, in your App Store or Google Play account settings, and you won't be charged. The stores give one trial per account.

### Your files are never held back

- **At the Free limit:** everything you've stored stays safe, viewable and exportable. You just can't add more of that kind until you upgrade or make room.
- **If Pro ends:** nothing is deleted or locked. Every file stays viewable and exportable, every vault still opens, and an existing duress passcode keeps working. You just can't add past the Free limits, the lock screen returns to the passcode screen, the icon returns to HypaVault, and sync and Share Vault wait until you're back.

Free limits apply across the whole phone, not per vault.

### Buying and refunds

Purchases are made in the app, through the App Store or Google Play. The website doesn't sell anything. Apple or Google takes the payment and handles refunds under their own policies, so HypaVault never sees your card.

Restore Purchases brings Pro back on a new phone signed in to the same App Store or Google Play account.

## Platforms

- iPhone (iOS 16 or later)
- iPad, with layouts designed for the larger screen: more columns, a split-view Settings, all orientations, Split View and Stage Manager
- Android phones and tablets (Android 10 or later)
- There's no desktop version.

Languages: English, Simplified Chinese, Hindi, Spanish and French, with Automatic following your phone. The Terms of Service and Privacy Policy stay in English. The app has Light, Dark or Automatic appearance.

HypaVault is made by Cyberdunes, in Mumbai, India.

## Frequently asked questions

**Do I need an account?**
No. Setup is just a passcode: open the app, choose one, and your vault is ready. HypaVault never asks for an email or phone number.

**Where are my files stored?**
On your phone only, encrypted. Nothing you store ever reaches Cyberdunes, and backups go only where you save them.

**Can Cyberdunes see my files?**
No. Your files are encrypted on your phone with keys only your passcode or recovery phrase can open. Cyberdunes never receives them.

**How is my data encrypted?**
Every file is encrypted on your phone with AES-256-GCM before it's saved. Each vault has its own random 256-bit key, and every file has its own key too. See [Guide 2](02-how-hypavault-protects-your-files.md).

**What stops someone guessing my passcode?**
It's stretched with Argon2id and bound to a device key in your phone's secure storage. After 5 wrong tries the lock screen waits 30 seconds, doubling after each miss, up to an hour.

**Why won't it accept 123456 as my passcode?**
Easy guesses, such as runs like 123456 or repeats like 111111, are refused.

**What happens if I forget my passcode?**
Tap "Forgot Passcode?" and enter your 12-word recovery phrase, then choose a new passcode. Nobody else can reset it, including Cyberdunes.

**What if I lose my recovery phrase too?**
Then nobody can open the vault, including Cyberdunes. Write the phrase on paper and keep it safe, and make backups.

**Can Cyberdunes recover my vault?**
No. It never receives your keys, passcode or recovery phrase, so it can't open your vaults, reset your passcode or bring back anything lost.

**How do backups work?**
Back Up Now makes one encrypted file of your vault, checks that it opens, and lets you save it wherever you like. It opens only with your recovery phrase. Backups are free on every plan.

**Can I move HypaVault to a new phone?**
Yes. Restore an encrypted backup with your recovery phrase, or (with Pro) send the vault from your old phone over Wi-Fi. If you restore your whole phone from a backup, HypaVault asks for each vault's recovery phrase. Use Restore Purchases to bring back Pro.

**Does sync use the cloud?**
No. Sync goes straight from one phone to the other over your Wi-Fi, encrypted, with no server in between. Both phones need to be on the same network.

**Can I share a vault with someone?**
With Pro, Share Vault makes an encrypted copy and a one-time code. Send them separately, and the other person opens it in HypaVault as their own vault, with their own passcode.

**Can I have more than one vault?**
With Pro, up to three, each with its own passcode and recovery phrase. Nothing in one vault shows that the others exist. Free has one.

**Can anyone tell how many vaults are on my phone?**
No. The phone always holds four identical-looking key slots, used or not, so without a passcode there's no list, count or name of vaults anywhere.

**What is a duress passcode?**
A second passcode for when someone forces you to unlock. It looks like a normal unlock, silently erases every other vault on the phone and opens an empty one.

**What is Stealth Mode?**
With Pro, your lock screen can be a working calculator or an alarm clock, and the app icon a calculator or a clock. Type your passcode into the calculator and press =, or set it as an alarm time. On iPhone the name under the icon stays "Hypa"; on Android it changes too.

**Can I keep crypto seed phrases in it?**
Yes. Seed phrase notes hold 12 or 24 words, encrypted, and show the words only while you press and hold.

**What happens to the originals in my gallery?**
They stay there until you delete them. After an import, HypaVault offers to remove the originals and explains how, because Recently Deleted and any cloud photo backup may still hold copies.

**When does the vault lock?**
The moment you leave the app, by default, or 30 seconds later if you choose. A cover hides the app in the app switcher.

**Does HypaVault connect to the internet?**
The app's interface makes no network calls of its own. The only outside service is RevenueCat, for purchases, and it never sees your vaults.

**What does HypaVault collect?**
Only what a purchase needs. The App Store or Google Play takes the payment, and RevenueCat records it with an anonymous ID. Nothing you store, and no names or personal details, ever reach Cyberdunes.

**Does HypaVault show ads?**
No. It carries no advertising and has no ad or analytics software inside.

**Does it block screenshots?**
On Android, yes: screenshots and screen recordings of the app show black. iPhone doesn't allow apps to block screenshots, so HypaVault covers itself in the app switcher and while the screen is recorded or mirrored.

**What can't HypaVault protect against?**
Copies you share out of the vault, malware on the phone, or someone watching while the vault is open. And if you lose both your passcode and your recovery phrase, nobody can get the data back.

## Getting help

- Help Center: [https://hypavault.com/support](https://hypavault.com/support)
- Guides: [https://hypavault.com/guides](https://hypavault.com/guides)
- Support email: mail@hypavault.com

Support will never ask for your recovery phrase.
