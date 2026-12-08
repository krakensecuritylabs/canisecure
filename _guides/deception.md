---
title: "Canary Tokens & Tripwires"
updated: "2026-12-08"
category: "Personal"
links: {"Canarytokens":"https://canarytokens.org","Canarytokens docs":"https://docs.canarytokens.org/guide/","Canarytokens on GitHub":"https://github.com/thinkst/canarytokens","Have I Been Pwned":"https://haveibeenpwned.com"}
---

Defenders usually have to be right every time. With a tripwire, the attacker has to be right every time.

Everything else on this site makes you harder to break into. Tripwires tell you **when someone is trying**, early, while you can still do something about it.

Security teams have used deception for years: fake credentials, fake files and fake servers that nobody legitimate should ever touch. If one of them gets touched, that's a near-certain sign of an intruder. You can do the same thing at home, for free, in about 15 minutes.

The main tool here is **Canarytokens** ([canarytokens.org](https://canarytokens.org)), a free service from Thinkst. You make a token (a file, a fake key, a QR code), give it an email address and a note to yourself about where you put it, and drop it somewhere tempting. If anyone opens or uses it, you get an email.

## Rules of the Road (Read These First)

1. **Only use devices and accounts you own.** Don't plant tokens on your employer's systems without asking their security team first. A surprise tripwire on a work laptop looks like an incident.
2. **Send alerts to an alias.** Use an email alias for alerts, not your main inbox.
3. **Write a clear memo.** Future you needs to know exactly which token fired and where it lives, e.g. "PDF in Dropbox/Taxes folder, laptop".
4. **Know what it sends.** A token works by calling home to Thinkst's service. If you'd rather keep that in-house, the code is open source on [GitHub](https://github.com/thinkst/canarytokens) and you can run your own.
5. **Keep a list.** Note every token you've placed (in your password manager) so you can clean them up later.

## Use Case 1: A Bait File Where an Intruder Would Look

If someone gets into your laptop or cloud storage, they go looking for passwords, tax forms and wallet backups. Give them one.

1. On [canarytokens.org](https://canarytokens.org), choose **MS Word** (or **Adobe PDF**).
2. Enter your alert alias and a memo like "Word doc, Google Drive / Finance".
3. Download it and rename it to something tempting: `passwords-2026.docx`, `wallet-recovery.pdf`, `tax-return-signed.pdf`.
4. Put it where it belongs: your cloud storage's Finance or Documents folder, your laptop's Documents folder, an old backup drive.
5. Open it once yourself to test it, and check the alert lands.

**Good to know:** Word tokens fire when the file is opened in Microsoft Office (Windows or Mac), and PDF tokens fire in most PDF readers. A browser or cloud preview may not trigger them, so treat a token as a smoke alarm, not a guarantee.

## Use Case 2: Fake Keys in the Places Attackers Search

Info-stealer malware and intruders scrape machines for anything that looks like a credential. Fake cloud keys are irresistible.

1. Choose **AWS API Keys** on canarytokens.org, add your alias and a memo.
2. Paste the fake keys into a place a thief would search: a note titled "AWS backup keys" in your notes app, a file named `credentials` in an old project folder, a secure note in your password manager.
3. That's it. Nobody legitimate will ever use those keys. If they're used, something on that device or account has been read by someone else.

## Use Case 3: Email Aliases as Breach Tripwires

1. Give every shop, newsletter and service its **own** alias (Hide My Email, SimpleLogin, a Proton catch-all, Firefox Relay). See the [Public Records guide](/guides/publicrecords) for more on aliases.
2. When phishing or spam shows up at `shoe-shop@...`, you know exactly who leaked or sold your address.
3. Turn that alias off, change that account's password, and be extra wary of anything "from" that company for a while.

Canarytokens also offers a **Unique email address** token: an address that should never get mail. Put it somewhere only a breach would expose (an old account's contact field, a contacts list) and you'll know when it leaks.

## Use Case 4: A Decoy Wallet

"Wrench attacks" are real: someone forces you to unlock your crypto wallet in person. A decoy lets you hand something over without handing over everything.

1. Most hardware wallets support an optional **passphrase** that opens a separate, hidden wallet. Check your device maker's official documentation for how yours does it.
2. Keep your real holdings behind the passphrase.
3. Leave a small, believable balance in the default (no-passphrase) wallet. That's the decoy.
4. Set up a watch-only alert on the decoy's address (most wallet apps and block explorers can notify you of activity). If it moves, you know.
5. **Your safety comes first, always.** A decoy is about protecting most of your funds, not about resisting someone who is threatening you.

See the [Cryptocurrency Wallet guide](/guides/cryptocurrencywallet) for the rest of your wallet setup.

## Use Case 5: A "Lost and Found" QR Code

1. Choose **QR Code** on canarytokens.org, add your alias and a memo like "Laptop sticker".
2. Print it on a small label: "Found this? Scan to return it."
3. Stick it inside your laptop bag, luggage, or on a device case.
4. If someone scans it, you get an alert. That doesn't mean it's been stolen, but it does mean your item has turned up somewhere you aren't.

## Use Case 6: Answers Only You Know (Because They're Made Up)

Security questions ("Mother's maiden name?", "First pet?") can be answered from your public records. So lie:

1. Answer with something random: "First pet?" --> `purple-anchor-tide`.
2. Save the question and the made-up answer in your password manager.
3. Bonus tripwire: if anyone ever calls you "verifying" with the **real** answer, that's a scam. Your accounts don't know the real answer.

## When a Tripwire Fires

1. **Don't panic, and don't ignore it.** Read the memo: which token, where.
2. **Assume that device or account is exposed.** From a **different**, trusted device, change the passwords for the affected accounts and check their sign-in activity.
3. **Check the device** for software you don't recognize, update it, and scan it. If in doubt, wipe and reinstall.
4. **Crypto?** Move funds from anything that device could reach to a fresh wallet set up on a clean device.
5. **Work device or account?** Tell your employer's security team right away.
6. **Make a new token.** A fired token has done its job. Replace it.

## Quick-Action Checklist

-   Make one bait file (Word or PDF) and put it in your cloud storage
-   Put fake AWS keys in a notes app or old project folder
-   One alias per service, alerts going to an alias
-   Crypto: decoy wallet + hidden passphrase wallet, watch-only alert on the decoy
-   Made-up answers to security questions, saved in your password manager
-   Your list of placed tokens, saved in your password manager
