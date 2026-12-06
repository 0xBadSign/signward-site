---
title: "Fake tokens: same name and ticker, different contract"
description: "Anyone can deploy a token with any name and symbol, so the contract address is the only identity that matters; verify it before you buy, swap or approve."
pubDate: 2026-12-06
category: explainer
tags: ["fake-tokens", "smart-contracts", "verification"]
sources:
  - title: "EIP-20: Token Standard"
    url: "https://eips.ethereum.org/EIPS/eip-20"
  - title: "EIP-55: Mixed-case checksum address encoding"
    url: "https://eips.ethereum.org/EIPS/eip-55"
  - title: "ERC-20 token standard (ethereum.org)"
    url: "https://ethereum.org/en/developers/docs/standards/tokens/erc-20/"
heroPrompt: "An abstract illustration of two nearly identical glowing coins side by side, one with a faint crack running through it, in muted blue and amber tones, no text."
---

A fake token is a contract that copies the name, ticker and logo of a real asset but lives at a different address. Token names and symbols are free-text fields that anyone can set, so they prove nothing. The contract address is the real identity, and checking it before you buy, swap or approve is the single most useful habit against impersonation.

## Why a name and ticker prove nothing

The ERC-20 standard defines optional `name()` and `symbol()` functions that return plain strings. Nothing in the standard, or on the chain, enforces that these strings are unique. Deploying a contract that reports itself as "USDC" or "ETH" costs a few dollars in gas and needs no permission.

Wallets and block explorers display these strings because users expect them. That is exactly what impersonators rely on. A token can look identical to the real one in a wallet list, a search result or a chart, while being a completely different contract with no value and possibly hostile code.

## Where fake tokens reach you

There are a few common routes.

**Search results and aggregators.** A decentralized exchange or price site may list many tokens with the same ticker. Searching by symbol and picking the top result, or the one with a familiar logo, is how people end up buying the wrong asset.

**Unsolicited deposits.** A token appears in your wallet that you never bought, often with a name that mentions a reward or a claim. It is sent to many addresses at once. The token itself usually does nothing to you, but it points to a website or tells you to "swap" it, and the site is where the damage happens.

**Links in social posts and chats.** A post says "buy the new token here" with a chart link or a swap link that pre-fills a contract address. The pre-filled address is the attacker's.

**Lookalike versions of real tokens.** A bridged or wrapped token may legitimately exist on a chain, but so may a counterfeit with the same symbol. Without checking the address you cannot tell them apart.

## What a fake token can actually do

Most fake tokens are simply worthless, and the loss is the money you paid for them. Some are worse.

- **Sell restrictions.** The contract lets you buy but blocks or heavily taxes sells. This overlaps with honeypot tokens, where the test is whether a small sell succeeds.
- **Approval bait.** The token or its website asks you to approve spending to "unlock" or "claim." An approval on a real asset you hold, such as a stablecoin, can then be used to move it.
- **Fake balance displays.** A token can report any balance and price to a wallet interface. A large number shown next to a fake symbol is not money you own.

The first two are the reason to treat any unexpected token as untrusted content, not as a gift.

## How to verify the real token

The reliable method is to get the contract address from a source you trust and compare it to what you are about to interact with.

1. **Start from the project's official site or documentation**, reached through a bookmark or a link you typed yourself, and look for the published contract address on your chain.
2. **Cross-check on a block explorer.** Open the address and confirm the token name, symbol, decimals and total supply look right. A genuine major token usually has a very large holder count and a long transaction history. A token created yesterday with a few holders is not the established asset.
3. **Compare the full address, not the first and last characters.** Addresses use mixed-case checksum encoding (EIP-55) to catch typos, but a lookalike can share its start and end with another. Compare the whole string or paste it into the explorer and verify.
4. **Confirm the chain.** The same ticker on a different network is a different token. Check that the address belongs to the network you selected.
5. **Use a small test amount** when you are not sure, and check that you can also sell or move it back before committing more.

If a swap interface lets you paste a contract address, paste the one you verified instead of picking from a search list.

## What to do with tokens you did not ask for

Do not click the links in the token's name or the website it advertises, and do not try to sell or swap it through a site it points you to. Leaving it untouched is safe. Most wallets let you hide a token from your view. If you already approved something because of one, review and revoke that approval.

## Limits of these checks

Verifying the address tells you that you are interacting with the intended contract. It does not tell you that the project is honest or that the token is a good idea. A genuine contract can still carry owner privileges, and a verified address can still be a risky asset. Treat address verification as the minimum step, not a guarantee.

## How Signward helps

Signward is built to flag when the token or contract you are about to interact with does not match what you expect, and to show what an approval would permit in plain language before you sign. It is one extra check in front of your own verification, not a replacement for it.

*This article is for education only and is not financial advice. No security practice removes all risk.*
