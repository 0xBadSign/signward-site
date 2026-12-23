---
title: "The 25th word: what a wallet passphrase protects and risks"
description: "A BIP-39 passphrase adds a second secret to your seed phrase, creating a separate wallet. It helps if the seed leaks, but a lost passphrase cannot be recovered."
pubDate: 2026-12-23
category: "guide"
tags: ["seed phrase", "passphrase", "hardware wallet"]
sources:
  - title: "BIP-39: Mnemonic code for generating deterministic keys (Bitcoin Improvement Proposals)"
    url: "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki"
  - title: "Ledger Academy: Passphrase, an advanced security feature"
    url: "https://www.ledger.com/academy/passphrase-an-advanced-security-feature"
  - title: "Trezor Learn: Passphrases and hidden wallets"
    url: "https://trezor.io/learn/a/passphrases-and-hidden-wallets"
heroPrompt: "An abstract illustration of a key with one extra hidden tooth, casting a shadow that forms a second, separate door, muted colors, no text, no logos."
---

A wallet passphrase, often called the "25th word", is an optional extra secret that is combined with your seed phrase to produce a completely different wallet. Anyone who finds only your seed words opens an empty or decoy wallet. The trade-off is serious: if you forget the passphrase, the funds cannot be recovered.

## What the passphrase actually is

The BIP-39 standard turns your recovery words into a seed, and that seed generates all your accounts. The standard also allows an optional passphrase to be mixed in during that step. Despite the nickname, it is not one of the 2,048 words on the list. It is free-form text, so it can be a long sentence, include spaces, numbers and symbols, and it is case sensitive.

Because the passphrase changes the seed itself, every different passphrase produces a different wallet with different addresses. The same 24 words with no passphrase give you one wallet. The same words with passphrase "A" give another, and with passphrase "B" another still. None of them reveals that the others exist.

## Why people use one

The main benefit is protection against a leaked or stolen seed phrase. If someone photographs your paper backup, finds it in a drawer, or a phishing page tricks you into typing the words, they still lack the second secret. They would derive only the wallet without the passphrase.

A second benefit is separation. Some people keep a small balance in the no-passphrase wallet and the real savings behind a passphrase. Under physical pressure, such as a coercion attempt, handing over the seed words reveals only the smaller wallet. This is sometimes called plausible deniability, and it works only if the decoy looks believable.

## The risks you take on

A passphrase moves risk from "someone finds my words" to "I lose or mistype my passphrase". There is a lot to know here:

- **No error for a wrong passphrase.** A typo does not produce a warning. It quietly opens a valid but empty wallet. People sometimes panic, thinking funds vanished, when they simply entered the wrong text.
- **No recovery path.** There is no reset. Wallet makers cannot retrieve it, and neither can anyone else.
- **It is not stored in the seed backup.** If you only back up the 24 words, you have backed up only the decoy wallet.
- **Heirs need instructions.** Someone inheriting your setup needs to know that a passphrase exists, or they may conclude the wallet is empty.

## How it fits with hardware wallets

Many hardware wallets support passphrases, and some let you type it on the device itself instead of on a computer. Typing it on the device is safer, because a computer infected with an infostealer or keylogger can capture what you type. Check your own wallet's documentation, since the flow differs between models.

A passphrase does not change what you sign. If you approve a malicious transaction or a harmful token approval from the passphrase wallet, the funds are still gone. It protects against seed exposure, not against bad signatures.

## Choosing and storing a passphrase

A good passphrase is long and memorable to you but not guessable. A short common word is weak, because an attacker who has your seed can try many guesses offline. Several unrelated words or a long phrase works better than a clever short string.

Store it separately from the seed words. Keeping both on the same sheet defeats the purpose. Many people write the passphrase on a different piece of paper kept in a different place, and some memorize it and keep a sealed written copy as a fallback. Do not save it in a notes app, email, cloud storage or a photo.

## A sensible way to start

1. Create a new wallet and practice with a small amount first.
2. Add a passphrase, send a small test amount to the passphrase wallet, then wipe or reset the device and recover with the seed plus passphrase to prove your backup works.
3. Confirm you can reproduce the exact spelling, capitalization and spacing.
4. Only then move larger amounts.

If you are not comfortable managing a second secret, a plain seed phrase stored well may be the better choice for you. A simple setup you can reliably recover is worth more than an advanced one you might lock yourself out of.

## How Signward helps

Signward is built to help you check what a transaction or signature asks for before you confirm it, which matters because a passphrase wallet can still be drained by a harmful approval. It does not store or see your seed phrase or passphrase, and it cannot recover a lost one.

This article is for education only and is not financial or security advice.
