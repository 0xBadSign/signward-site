---
title: "Fake revoke sites: when the security tool is the scam"
description: "Scammers clone approval-revoke tools and fake security checks to drain wallets. Here is how the trick works and how to review approvals safely."
pubDate: 2026-12-12
category: "explainer"
tags: ["phishing", "token approvals", "fake tools"]
sources:
  - title: "Blockaid: How wallet drainers use fake revoke sites and Twitter phishing"
    url: "https://blockaid.io/blog/how-wallet-drainers-use-fake-revoke-sites-and-twitter-phishing-to-exploit-victims"
  - title: "SlowMist: Behind the mask, how a fake security expert tricked crypto users"
    url: "https://slowmist.medium.com/behind-the-mask-slowmist-reveals-how-a-fake-security-expert-tricked-crypto-users-083026798a82"
  - title: "MetaMask Support: What is a malicious token approval?"
    url: "https://support.metamask.io/th/stay-safe/safety-in-web3/what-is-a-malicious-token-approval/"
heroPrompt: "An abstract illustration of a shield-shaped key that is secretly hollow, revealing a trapdoor beneath it, calm blue and amber tones, no text, no logos."
---

A fake revoke site is a cloned copy of a real approval-management tool, or an invented "wallet security check", built to look like protection while it steals. Instead of cancelling an approval, the page asks you to sign something that grants an attacker access, or to type in a seed phrase. Reviewing approvals is good practice, which is exactly why scammers imitate it.

## Why attackers target people who want to be safe

After a scam or a scare, many users search for a way to "clean" their wallet. Attackers know this and place themselves where those users look: search ads, replies under security posts, direct messages from "researchers", and urgent alerts claiming your wallet is "at risk".

The target is a person who is already worried and ready to act quickly. That state is the opening. A calm user checks the address bar. A frightened one clicks the link in the alert.

## The common versions of the trick

**The cloned revoke page.** A lookalike domain copies the layout of a well-known approval tool. You connect your wallet, see a list of approvals, and press revoke. The transaction you are asked to sign is not a revoke. It may be a fresh approval, a permit-style signature, or a transfer. Security firms have documented drainer operators building these pages deliberately for victims who arrive worried about earlier approvals.

**The "security check" that wants a key.** Some sites offer to scan your wallet for risks, then ask you to enter a private key or recovery phrase "to verify ownership". No genuine scan needs either. SlowMist has documented a campaign where a fake security expert pushed users toward a page that imitated a revoke tool and collected keys. Anyone who types a seed phrase into a website has handed over the whole wallet.

**The fake alert.** A message or post says a contract you used was exploited, your approvals are dangerous, and you must revoke immediately using the attached link. Real project teams do publish warnings, but they point to their own official channels and rarely rely on a link that must be opened within minutes.

**The ad at the top of search.** Searching for a revoke tool can surface a sponsored result that is not the real site. Position in a results list is not proof of identity.

## What the malicious signature can look like

A genuine revoke is an on-chain transaction that sets an allowance to zero for one spender. It costs a small network fee and shows a clear "approve" call with an amount of 0.

Warning signs in the prompt:

- The amount is not zero, or is shown as "unlimited" or a very large number.
- The function is a transfer, a setApprovalForAll with the value true, or a permit-style typed-data signature, not a zero-amount approval.
- The spender is an address you have never seen.
- The wallet shows an unreadable blob, or the transaction simulation reports your tokens leaving.
- The fee is far higher than a normal approval change should cost.

If the action on screen does not match the word "revoke", stop and reject it.

## A safer way to review approvals

1. **Start from your own bookmark or your wallet.** Many wallets include a permissions or approvals view. Block explorers also offer approval checkers, reached by typing the explorer address yourself. Use a bookmark you saved earlier, not a link someone sent you.
2. **Verify the domain character by character.** Look for swapped letters, extra words, or an unusual top-level domain. Our guide on lookalike domains covers the common patterns.
3. **Never enter a seed phrase or private key on any site.** No approval tool needs them. Connecting a wallet and typing a recovery phrase are different acts, and only the first is ever normal.
4. **Read each prompt before signing.** For a revoke, confirm the allowance becomes zero and the spender is the one you intended to remove.
5. **Do the work from a clean device.** If you suspect infostealer malware, new approvals will not help until the device is cleaned.
6. **Move funds if you have been compromised.** If a real malicious approval exists and you are worried, moving assets to a fresh wallet can be faster than revoking one allowance at a time, as long as the new wallet's seed has never touched the compromised device.

It is also worth remembering that revoking only affects approvals. It does not undo a stolen seed phrase, and it does not fix a transfer you already signed.

## How Signward helps

Signward reads what a transaction or signature would do before you confirm it and shows it in plain language, including whether an "approve" sets a non-zero allowance, which address becomes the spender, and whether a site's domain resembles a known one. If a page calls itself a revoke tool but the request grants access instead of removing it, that mismatch is the kind of thing the preview is meant to surface. It is an extra check, not a replacement for verifying the site yourself.

## Quick summary

- A real revoke sets an allowance to zero and nothing else.
- Security tools are a favourite disguise because worried users act fast.
- Get to approval tools through your wallet or a bookmark, never an alert or ad.
- No legitimate service asks for your seed phrase or private key.

This article is for education only and is not financial or security advice for your specific situation.
