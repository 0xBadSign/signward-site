---
title: "ENS name spoofing: when a .eth name is not who you think"
description: "Lookalike and address-copying ENS names can send your funds to a scammer. Here is how the trick works and how to check a name before you pay."
pubDate: 2026-12-20
category: "explainer"
tags: ["ens", "spoofing", "address verification"]
sources:
  - title: "ENSIP-15: ENS Name Normalization Standard"
    url: "https://docs.ens.domains/ensip/15"
  - title: "ENS Support: Homoglyphs"
    url: "https://support.ens.domains/faq/normalization/homoglyphs"
  - title: "Cointelegraph: Wallet impersonation scam using ENS"
    url: "https://cointelegraph.com/news/wallet-impersonation-scam-ens-uniswap"
heroPrompt: "An abstract illustration of two nearly identical nameplates side by side, one resting on a solid path and the other leading toward a dark gap, calm muted colors, no text, no logos."
---

ENS name spoofing is when an attacker registers a .eth name that looks like a name or address you trust, then points it at their own wallet. If you send funds to that name without checking, the money goes to the attacker. A readable name is only as safe as the care you take in confirming it is the right one.

## What an ENS name actually is

The Ethereum Name Service lets people use a name such as friend.eth instead of a long 0x address. The name is a record that points to an address chosen by whoever owns the name. That convenience is useful, but it moves the risk. Instead of misreading a hex string, you can now misread a word.

Anyone can register an available name and point it anywhere. Nothing in the system vouches that a name belongs to the real person or project you have in mind. Trust has to come from you checking where the name came from.

## Lookalike characters

Some characters in different alphabets look almost the same on screen. These are called homoglyphs. A name that appears to read "vitalik" could in theory use a character from another script that renders almost identically, and it would be a different name pointing to a different wallet.

ENS addresses this with a normalization standard, ENSIP-15. It defines how names are cleaned up and which constructions are rejected, including invisible characters and many confusable characters. The ENS support documentation says its own app refuses most lookalikes at registration. That is a real protection, but it has limits. It governs what the app lets you register and what compliant software accepts. It does not guarantee that every confusable name is impossible to create elsewhere, and it does nothing about names that are simply similar in spelling, such as an extra letter or a swapped word.

The practical point: a name that passes through software without an error is not proof that it is the name you meant.

## Names built to copy an address

A second trick targets people who verify by glancing at the start and end of an address. Press coverage of a 2024 case reported that scammers registered .eth names designed to imitate a well-known person's wallet address, and that some interfaces surfaced the fake match prominently when the real address was searched. The idea is to catch someone who wants to double check, and lead them to the wrong destination.

This overlaps with address poisoning, which we cover separately. Both exploit the habit of trusting a partial match. A related warning from ENS guidance is that you should never add .eth to your own address to "prove" ownership or verify a transfer on a stranger's request. That is a known scam pattern.

## Why unexpected names are a warning sign

Most real transfers start from a source you already trust, such as a friend, a team, or your own notes. Spoofing works when the name arrives unprompted: in a direct message, a reply under a post, a "new official address" announcement, or a search result you did not expect.

Treat any of these as higher risk:

- A name that closely resembles a known person, exchange, or project but arrived through a message or comment.
- A request to move funds to a "new" name because the old one has a problem.
- A name suggested by a stranger who is helping you "recover" or "verify" something.

## How to check a name before you send

These steps reduce the risk. They do not remove it.

1. **Get the name from a source you control.** Use a bookmark, a contact you saved earlier, or a name the person tells you through a channel you already trust. Do not rely on a name pasted into a chat by someone new.
2. **Compare the resolved address, not just the name.** After the name resolves in your wallet, check that the address matches what you expect, including the middle characters, not only the first and last few.
3. **Look for subtle differences.** Check letter by letter for extra characters, swapped letters, or look-alike symbols. If a name is displayed oddly or contains characters you cannot type on your keyboard, stop.
4. **Send a small test amount first** for a new recipient, then confirm they received it through a separate channel.
5. **Confirm out of band.** For large or first-time payments, ask the recipient to confirm the name and address by a second route, such as a call or an in-person message.
6. **Save verified recipients.** Once confirmed, store the entry in your wallet's address book so future payments do not depend on a fresh lookup.

## What a wallet can and cannot do

Wallets and block explorers can display the full resolved address, flag names that look unusual, and warn about first-time recipients. They cannot know whether a name is the one you intended. That intent exists only in your head, so the final comparison is always yours.

## How Signward helps

Signward is a tool for reviewing what you are about to approve. When a transaction names a recipient, it can help you view the resolved address and see when the destination is new to your wallet, so the check in step 2 is easier to do. It is an extra layer of review, not a guarantee, and it does not replace confirming the recipient through a trusted channel.

This article is educational and is not financial advice.
