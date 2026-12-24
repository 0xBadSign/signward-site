---
title: "EIP-2612 permit: the gasless approval attackers love"
description: "An EIP-2612 permit is an off-chain signature that sets a token allowance later, so signing it can hand over spending rights without any visible transaction."
pubDate: 2026-12-24
category: "explainer"
tags: ["permit", "token approvals", "signature phishing"]
sources:
  - title: "EIP-2612: Permit Extension for EIP-20 Signed Approvals"
    url: "https://eips.ethereum.org/EIPS/eip-2612"
  - title: "EIP-712: Typed structured data hashing and signing"
    url: "https://eips.ethereum.org/EIPS/eip-712"
  - title: "OpenZeppelin Contracts: ERC20Permit"
    url: "https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20Permit"
heroPrompt: "An abstract illustration of a signed paper slip floating beside an unlocked vault door, with a faint clock fading behind it, muted colors, no text, no logos."
---

An EIP-2612 permit is a signed message that approves a spender to move your tokens, without you sending a transaction. Whoever holds the signature can submit it on-chain later. That convenience is also the risk: signing a permit can give away spending rights while your wallet shows no gas fee and no obvious approval.

## How a normal approval works

With a classic ERC-20 token, letting an app spend your tokens takes two steps. First you send an `approve` transaction that sets an allowance for a spender address. Then the app calls `transferFrom` to move tokens within that allowance. The approval is an on-chain transaction, so it costs gas, appears in your history and shows up on block explorers and approval-checking tools.

## What permit changes

EIP-2612 adds a `permit` function to tokens that choose to implement it. Instead of sending an approval transaction, you sign a structured message off-chain. It contains the owner, the spender, the amount, a deadline and a nonce. Anyone can then submit that signature to the token contract, which verifies it and sets the allowance as if you had called `approve`.

The benefit is real. Apps can combine approval and use into one step, and users do not need native gas just to approve. The standard relies on EIP-712 typed data, which lets a wallet display the fields instead of an opaque string of bytes.

Not every token supports permit. It must be built into the token contract, so many older tokens only offer classic approvals.

## Why attackers care about it

A permit signature is not a transaction. Signing costs nothing, so a drainer site can ask for it without the friction of a gas prompt, and nothing changes on-chain until the attacker chooses to submit it. A signature collected today could be submitted minutes later, when you have already closed the tab.

Because the allowance is set at submission time, the usual trace is thin. You might see no approval in your wallet history until the attacker's transaction lands, and that transaction pays gas from the attacker, not from you. The tokens can move in the same transaction that submits the permit.

The fields in the signed message are what matter:

- **Spender:** the address that gains the right to move your tokens. If you do not recognize it, treat it as hostile.
- **Value:** how much it can spend. A very large number is effectively unlimited.
- **Deadline:** how long the signature stays valid. A far-future deadline gives an attacker time to wait.
- **Nonce:** protects against replay of the same signature, but it does not protect you from a signature you willingly gave to the wrong party.

## What a permit prompt looks like

Wallets usually show a "Permit" or "Sign typed data" request with the token name and the fields above. A good prompt names the token contract, the spender, the amount and the expiry. A bad one shows a generic "Sign message" screen, a wall of hex, or text that claims it is only for logging in or verifying your wallet.

A signature request is a different thing from a connection request. Connecting a wallet only shares your public address. Signing, especially typed data with the words permit, spender or value, can authorize spending.

## Practical habits

1. Read the spender and the amount before signing. Compare the spender to the app's official documentation, not to a link sent by a stranger.
2. Prefer a specific amount over unlimited when the app lets you choose, and prefer short deadlines.
3. Be suspicious of any "gasless" prompt that appears right after connecting to an unfamiliar site, especially one reached through an ad, a DM or an airdrop claim.
4. If a wallet warns that a signature is risky, stop and verify instead of clicking through.
5. Keep your main holdings in a separate wallet from the one you use to try new apps, so one mistaken signature has a limited cost.
6. If you think you signed something wrong, move the remaining tokens to a fresh wallet first. A permit that has not yet been submitted can sometimes be neutralized by bumping the token's nonce, but that is not available in every wallet or on every token, so moving funds is the dependable step.

## Revoking after the fact

If a permit was already submitted, it created an ordinary allowance on the token contract, and you can revoke it like any other approval, using the revoke tools in your wallet or a trusted approval checker. This is covered in our guide to revoking approvals. Revoking cleans up the allowance, but it cannot return tokens that have already moved.

## How Signward helps

Signward is built to help you read a signature request before you approve it. It aims to flag permit-style typed data, show the spender and amount in plain language, and warn when a request looks like a spending approval rather than a login. It is one layer of help, not a guarantee, so keep reading prompts yourself.

*This article is educational and not financial advice. Always verify requests independently before signing.*
