---
title: "EIP-7702 delegation phishing: when a signature hands over your account"
description: "A malicious EIP-7702 authorization lets someone else's contract code run as your wallet address, so one signature can enable batched, repeatable drains."
pubDate: 2026-12-02
category: explainer
tags: ["eip-7702", "delegation", "signature-phishing"]
sources:
  - title: "EIP-7702: Set Code for EOAs (Ethereum Improvement Proposals)"
    url: "https://eips.ethereum.org/EIPS/eip-7702"
  - title: "EIP-7702 Phishing Attack (arXiv)"
    url: "https://arxiv.org/abs/2512.12174"
  - title: "Wintermute warns Pectra upgrade leaves Ethereum users at risk of automated attacks (The Block)"
    url: "https://www.theblock.co/post/356481"
  - title: "Beware of EIP-7702 Authorization Scams (TokenPocket Help Center)"
    url: "https://help.tokenpocket.pro/en/security-knowledge/security-measure/eip-7702-scam"
heroPrompt: "An abstract illustration of a plain key-shaped door whose lock is being replaced by a larger, unfamiliar mechanism that slides in from the side, in cool blues and a warning amber."
---

EIP-7702 lets a normal Ethereum address (an EOA) point to a smart contract and run that contract's code as if it were its own. That enables useful features like batching. It also means a single malicious authorization signature can let an attacker's code act as your wallet, so it deserves the same suspicion as a token approval or more.

## What EIP-7702 actually changes

Before EIP-7702, an EOA could only sign transactions. It had no code. The proposal adds a signed "authorization" that sets a small delegation marker on the account. That marker points to a contract address, and from then on calls to your address execute that contract's logic.

The authorization contains a chain id, the contract address to delegate to, a nonce and your signature. Anyone can submit it on your behalf, so the person who gets you to sign does not need you to send a transaction or pay gas. The specification is public and short, and it is worth reading if you want the exact format.

Legitimate uses include batching an approval and a swap into one step, or letting an app sponsor your gas. The feature itself is not a scam. The risk is in which contract you delegate to.

## How the phishing version works

The attacker's goal is to get you to sign an authorization that points to a contract they control, often a "sweeper" that can move out your native coin and tokens in one batched call. The prompt might be dressed up as a wallet "upgrade," "verification," "security update" or "batch confirmation."

Two properties make this different from an ordinary bad signature:

- **It is account-wide.** A token approval covers one token and one spender. A delegation changes how the whole address behaves, so every asset on that address is in scope on that chain.
- **It can persist.** The delegation stays in place until it is replaced. Researchers studying this attack class describe it as a new type of phishing where one signed tuple, rather than many individual transactions, is what the victim gives up. See the arXiv paper in the sources for their measurements.

An authorization can also be written with chain id zero, which makes it valid on every chain where the address is used. That widens the blast radius further, which is why the delegation target and chain scope matter.

## What this does and does not mean for security

It helps to be precise about the root cause. A large share of early EIP-7702 abuse reported by market makers and analysts involved addresses whose private keys were already leaked. In those cases, delegation mostly made it cheaper and faster for thieves to sweep a compromised wallet, rather than creating a new way in. Commentators such as Wintermute made this point in June 2025.

The phishing version is the other half: no key was leaked, but the user was tricked into signing the authorization themselves. Both stories share one lesson. Whoever controls the key, or gets a valid signature from it, controls what code the address runs.

Delegation also does not remove your own control. You hold the key, so you can sign a new authorization that points the account somewhere else, including to the zero address to clear the delegation. That only helps if you act before assets are gone, and it does not help if the key itself is compromised.

## How to recognize a risky prompt

You do not need to read bytecode. Look for these signals before signing:

- **You did not start it.** If a site asks for an "authorization" or "account upgrade" right after you connected, stop.
- **Vague wording.** Prompts that say "verify wallet," "enable batch," "security patch" or "claim eligibility" without naming a contract you recognize.
- **An unfamiliar delegate address.** A trustworthy wallet should show the contract you are delegating to. If it does not, treat the request as unreadable.
- **Pressure.** Countdown timers, "account will be restricted," or support messages urging you to sign quickly.
- **Mismatch with what you wanted.** If you asked to swap and the prompt mentions delegation, close it and ask why.

Some wallets now warn when a delegation is requested or limit which delegate contracts they allow. Those protections vary, so do not assume yours has them.

## What to do if you signed one

Treat it as an active compromise. Move remaining assets to a fresh wallet with a new seed phrase generated on a clean device, then check your address on a block explorer or your wallet's delegation view to see whether a delegation is set. If one is, clear it by delegating to the zero address, or simply stop using that address. Then review and revoke token approvals on the old account, as covered in our post on revoking approvals.

Do this from a device you trust. If the signing prompt came from a malicious site, assume the browser session is untrusted until you have cleaned it up.

## Habits that reduce the risk

- Keep a small hot wallet separate from long-term holdings, so one bad signature cannot reach everything.
- Prefer wallets that display the delegate contract and warn on 7702 authorizations.
- Never sign something you cannot read in plain terms. If a prompt shows only hex, decline.
- Get wallet upgrades from official app stores or the project's verified site, not from links in messages.
- Do not paste or share seed phrases or private keys anywhere. A leaked key makes delegation unnecessary for the thief.

## How Signward helps

Signward checks signature and delegation requests before you approve them and flags patterns such as delegation to unfamiliar contracts, account-wide scope and urgent "upgrade" wording. It gives a plain-language summary of what a request would allow. It is an extra check and does not replace careful reading or good key hygiene.

*This article is for education only and is not financial or legal advice.*
