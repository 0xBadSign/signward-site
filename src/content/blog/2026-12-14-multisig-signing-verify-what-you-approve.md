---
title: "Multisig signing: verify what you approve, not what you see"
description: "A multisig adds signers, not safety, if every signer trusts the same web page. Here is what to check on the device before you approve a transaction."
pubDate: 2026-12-14
category: "explainer"
tags: ["multisig", "safe", "signing"]
sources:
  - title: "Security Alliance: Secure multisig signing process"
    url: "https://frameworks.securityalliance.org/wallet-security/secure-multisig-signing-process.html"
  - title: "BleepingComputer: Lazarus hacked Bybit via breached Safe Wallet developer machine"
    url: "https://www.bleepingcomputer.com/news/security/lazarus-hacked-bybit-via-a-breached-safe-wallet-developer-machine/"
  - title: "SlowMist: Bybit's $1.5 billion theft unveiled, Safe{Wallet} front-end code tampered"
    url: "https://slowmist.medium.com/bybits-1-5-billion-theft-unveiled-safe-wallet-front-end-code-tampered-84b78f0fa9c2"
  - title: "pcaversaccio: safe-tx-hashes-util"
    url: "https://www.github.com/pcaversaccio/safe-tx-hashes-util"
heroPrompt: "An abstract illustration of several hands each holding a key over one shared lock, while a faint mirrored image of the lock shows a slightly different shape, calm blue and amber tones, no text, no logos."
---

A multisig wallet requires several people to approve a transaction, but it only protects you if each signer checks the real transaction, not a screen that describes it. If every signer trusts the same web interface, one tampered page can fool all of them at once.

## What a multisig actually protects against

A multisig, such as a Safe, spreads control across several keys. A single stolen key cannot move funds on its own, and one careless click is not enough. That is a real improvement over a single wallet, and it is why teams, DAOs and careful individuals use it.

What it does not do is verify the content of a transaction. Each signer still reviews something on a screen and then signs. If the screen is wrong, three signers can approve the same bad action with a clear conscience. The security of the group depends on how independently each person checks.

## The lesson from the Bybit incident

In February 2025, roughly 1.5 billion dollars in Ether was taken from an exchange cold wallet that used a Safe multisig. Public reporting from Safe, forensic firms and the press describes a consistent chain of events: a Safe{Wallet} developer machine was compromised, and malicious JavaScript was served through the Safe interface that the exchange's signers used. The signers saw a normal-looking transaction while the data they were signing was different. The US government and others attributed the attack to North Korean actors.

The takeaway is not that one product is unsafe. It is that the weak point was the display layer between the signers and the chain. The keys, the hardware devices and the multisig contract all worked as designed. The humans were shown the wrong picture.

## The two things to verify on the device

The practical defense is to move trust from the browser to the hardware wallet, and to check two items there.

**The transaction hashes.** Safe transactions produce hashes (the domain hash, the message hash and the combined Safe transaction hash). Your hardware wallet displays some of these. Before signing, compare them with values computed independently, for example with an open-source script such as safe-tx-hashes-util, ideally run on a separate clean machine. If the hash on your device does not match the hash for the transaction you intended, stop. A matching hash proves the device is signing the exact data you verified, whatever the web page showed.

**The operation type.** A Safe transaction has an operation field. Normal transfers and contract calls use a plain call. A delegatecall runs another contract's code in the context of your multisig, and it can rewrite the wallet's own logic or ownership. Security Alliance guidance treats an unexpected delegatecall to a contract you do not explicitly know as a major red flag. If you did not plan a delegatecall, do not sign one.

## Why blind signing makes it worse

If your hardware wallet shows only a long hexadecimal string and asks you to approve, you are blind signing. You are trusting the web page to have told the truth about it. Prefer devices and apps that decode the transaction on screen (clear signing), and treat a prompt you cannot read as a reason to pause. Our post on blind signing covers this in more depth.

## A practical checklist for signers

- Build the transaction, then verify it through a second path. Recompute the hashes on a different machine or tool, not the same browser tab.
- Confirm the recipient address, amount, chain and operation type on the hardware wallet screen, not only in the web interface.
- Do not copy calldata from the same interface you are trying to verify.
- Have signers verify independently and not just echo "looks good" in a chat. A group that reviews together tends to share the same blind spot.
- Treat urgent requests with extra care. Pressure to sign fast is how reviews get skipped.
- Keep signers' devices separate from the machines used for development, downloads and email. A signer's computer is part of the security perimeter.
- For large balances, consider a timelock or a spending limit module, so a single bad batch cannot empty the wallet immediately.

## What this means for individuals

Most people do not run a team multisig. The same idea still applies if you use a Safe for savings or a shared family wallet. Use a hardware wallet for every owner key, set a threshold that tolerates a lost key but not a single compromised one, and make it a habit to read the hardware screen before pressing the button. The extra minute is cheap compared with the cost of one wrong signature.

## How Signward helps

Signward is a tool that shows what a transaction or signature request does before you approve it, in plain language, and flags risky patterns such as unexpected approvals or unfamiliar contract calls. It is a complement to hardware-wallet verification, not a replacement: it cannot guarantee that a page is honest, so for multisig signing you should still compare hashes on your device.

## Key points

- A multisig protects against single-key loss, but not against a manipulated signing interface.
- Verify hashes on the hardware wallet against an independently computed value.
- Be suspicious of any delegatecall you did not plan.
- Avoid blind signing and use clear signing where available.

This article is for general education and is not financial or security advice.
