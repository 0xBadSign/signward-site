---
title: "Solana token delegates: the approval that works differently"
description: "Solana has no ERC-20 style allowances, but a delegate approval or a direct transfer signature can still drain a token account. Here is how to read them."
pubDate: 2026-12-19
category: "explainer"
tags: ["solana", "token approvals", "wallet drainers"]
sources:
  - title: "Solana Docs: What Does Revoking a Delegate Do?"
    url: "https://solana.com/docs/tokens/basics/revoke-delegate"
  - title: "Solana Docs: Approve Delegate"
    url: "https://solana.com/docs/tokens/basics/approve-delegate.md"
  - title: "Check Point Research: Inferno Drainer Reloaded"
    url: "https://research.checkpoint.com/2025/inferno-drainer-reloaded-deep-dive-into-the-return-of-the-most-sophisticated-crypto-drainer/"
heroPrompt: "An abstract illustration of a single key handed through a small window to a shadowy figure, while a larger locked vault stays behind, calm muted colors, no text, no logos."
---

On Solana, a "delegate" is an address you allow to move or burn a set amount of tokens from one of your token accounts. It is Solana's version of a token approval, but it works differently from Ethereum allowances. Knowing the differences helps you read a wallet prompt and clean up after a mistake.

## How a Solana delegate works

Your tokens on Solana do not sit in your main wallet address. Each token you hold lives in its own token account, which your wallet controls as the owner. The Token Program lets the owner of a token account approve a delegate for a chosen amount. According to the Solana documentation, that delegate can then transfer or burn tokens from that account up to the approved amount.

Two details matter for safety. First, a token account holds only one delegate at a time, and approving a new delegate replaces the previous one along with its allowance. Second, the approval is tied to a single token account, not to your whole wallet. Approving a delegate for one token does not automatically expose your other tokens.

This is different from an ERC-20 approval, where one spender address can hold separate allowances across many tokens and the allowance is stored in the token contract. On Solana, the delegate and its amount are stored on the token account itself.

## Why delegates still matter for scams

Legitimate apps sometimes use delegation, for example for certain trading or automation features. A scam site can request the same thing. If you sign an approval that names the attacker as delegate for your full balance, they can transfer those tokens out later without asking you again. The amount can be your entire holding, so treat a delegate approval as handing over that token until you revoke it.

The risk is easy to miss because the prompt may be short, and a "claim" or "verify" button gives no hint that an approval is being created. Researchers have documented how drainer kits push victims toward signing whatever the kit needs, and the same social tricks (urgency, fake rewards, fake security checks) apply on every chain. The Check Point write-up on a returning drainer family is a good look at how organized these operations are.

## The other way to lose tokens: a plain transfer

Many Solana thefts need no approval at all. A malicious site can build a transaction that simply transfers tokens, or SOL, out of your accounts and ask you to sign it. If the wallet shows a clear preview, you can see this. If you click through quickly, you may approve the transfer yourself.

A transaction on Solana can also contain several instructions at once: a harmless-looking one, followed by one that moves your assets. So the question to ask is not "does this look like a normal connect?" but "what does the full list of effects say?" A wallet preview that shows balance changes can help, but it has limits, as covered in our post on transaction previews.

Some instructions change who controls an account rather than moving tokens right away. Wallets with good previews tend to warn about these, and any prompt that mentions changing authority, owner or delegate over your account deserves a full stop. If a site you came to for a simple task asks for this, close it.

## What to check before you sign on Solana

- **Read the effect, not the button label.** Look for approve, delegate, set authority or assign wording, and for token amounts leaving your account.
- **Ask why.** A site that only reads your balance or shows a gallery has no reason to need an approval. Be extra cautious about claims, airdrops and "wallet verification" pages.
- **Check the amount.** If an approval is requested, prefer one you understand and can limit. An approval equal to your full balance is a large grant.
- **Verify the address you are on.** Many drainers rely on lookalike domains and fake support, so use bookmarks you created yourself.
- **Keep valuables apart.** A separate wallet for experiments limits what one bad signature can reach. Our guide on using a separate hot wallet covers the setup.

## How to revoke a delegate

Revoking is a single instruction. Per the Solana documentation, the Revoke instruction clears the delegate fields on the token account, and either the token account owner or the current delegate can sign it. After that, the former delegate has no authority to move or burn tokens from that account. This works for both the original Token Program and the Token Extension Program.

In practice you will use a wallet feature or a Solana revoke tool to find token accounts that have an active delegate, then send the revoke transaction. Be careful which tool you use, because fake revoke sites exist (see our post on fake revoke sites). Use a tool you reached from a source you trust, check the prompt before signing, and expect to pay a small network fee.

Two limits are worth knowing. Revoking stops future transfers by the delegate, but it cannot return tokens that were already moved. And revoking does nothing about a leaked seed phrase: if the phrase is exposed, the attacker controls the whole wallet, and the only fix is to move assets to a new wallet created on a clean device.

## How Signward helps

Signward reviews what a transaction or signature would do before you approve it and flags risky patterns such as broad approvals or unfamiliar destinations. It is one extra check, not a guarantee, so keep reading the prompt yourself.

*This article is for education only and is not financial or security advice for your specific situation.*
