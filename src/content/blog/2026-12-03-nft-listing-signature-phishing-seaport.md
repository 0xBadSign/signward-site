---
title: "NFT listing signature scams: the zero-price sale you sign"
description: "Marketplace listings are signed off-chain, so a disguised signature request can list your NFT for almost nothing and let a scammer buy it first."
pubDate: 2026-12-03
category: explainer
tags: ["nft", "signature-phishing", "seaport"]
sources:
  - title: "NFT listing scams (MetaMask Support)"
    url: "https://support.metamask.io/stay-safe/protect-yourself/nfts/nft-listing-scams/"
  - title: "Seaport protocol documentation (OpenSea)"
    url: "https://docs.opensea.io/docs/seaport"
  - title: "Seaport protocol repository and documentation (ProjectOpenSea, GitHub)"
    url: "https://github.com/ProjectOpenSea/seaport"
  - title: "OpenSea Scammers Went Phishing and Caught Over 250 NFTs From 17 Users (Blockworks)"
    url: "https://www.blockworks.com/news/opensea-scammers-went-phishing-and-caught-over-250-nfts-from-17-users"
heroPrompt: "An abstract illustration of a price tag hanging from a framed picture, with the number on the tag fading to empty while a faint hand reaches in from the edge, in muted teal and amber."
---

An NFT listing scam tricks you into signing a marketplace order that sells your NFT for zero or a token amount. The signature costs no gas and moves nothing at first, but anyone holding it can complete the "purchase" on-chain. The attacker buys your NFT for almost nothing, and no approval prompt ever warned you.

## Why listings are just signatures

Most large NFT marketplaces use an off-chain order model. When you list an NFT, your wallet signs a structured message that describes the sale: which token, what price, what fees, and how long the offer lasts. The marketplace stores it, and the on-chain contract only runs when a buyer submits that signed order. OpenSea's Seaport protocol works this way, and its documentation describes orders, fulfillment and conduits in detail.

This design is efficient. You can list many items without paying gas for each one. But it also means a valid signature is a standing offer to sell. If the price field says zero, the offer is to give the item away.

## How the scam works

The attacker needs you to sign a listing whose terms you did not read. A typical sequence looks like this:

1. You land on a fake mint page, a fake marketplace login or a "verify your wallet" step.
2. The site asks you to "sign in" or "confirm ownership" with your wallet.
3. The request is actually a marketplace order with a price of zero or close to it, with the attacker as the only sensible buyer.
4. You sign. Nothing visible happens.
5. The attacker, who already holds the signature, fulfills the order and receives your NFT. They can then resell it.

MetaMask's support documentation describes this pattern: the attacker knows about the near-zero listing before anyone else and buys it immediately. Security reporting from the NFT boom years documented waves of these thefts, including a case where more than 250 NFTs were taken from 17 users. Those reports are older, but the mechanism has not changed, because it relies on how the order model works rather than on a single bug.

## Why people sign without noticing

Three things make this scam work on careful people.

- **The prompt is hard to read.** Order data contains nested structures for items, prices and fees. Many wallets show them as a dense block, or as a vague "sign this message" with no plain summary.
- **No gas, no transaction.** Because a signature does not send a transaction, it feels safer than approving a token. Many users have learned to fear approvals but treat signatures as harmless.
- **The context sounds routine.** A site that says "sign to log in" gives you a reason to expect a signature prompt, so the prompt does not feel out of place.

If you want a broader view of how off-chain signatures can be abused, see our posts on Permit2 and on blind signing.

## What to check before you sign

A real login signature is short and readable text, usually a plain message with a site name and a nonce. A listing order is different. Use these checks.

- **Match the action to the request.** If you are only logging in, the prompt should not mention items, prices, consideration, offers or a marketplace contract. If it does, reject it.
- **Read the domain.** Wallets usually show which site is asking. If it is not the marketplace you expect, stop. Lookalike domains are common, so type the address yourself or use a bookmark.
- **Look for a price you did not set.** If your wallet decodes the order, confirm the amount. A zero or tiny amount on a valuable item is the whole scam.
- **Be suspicious of any unreadable prompt.** If the wallet cannot show you what the signature does, treat it as a reason to decline, not a formality.
- **Prefer wallets that decode typed data.** Readable previews do not catch everything, but they remove a lot of the guesswork.

## If you think you signed one

Speed matters, because the order only works until it is cancelled or expires.

1. Stop interacting with the suspicious site and do not sign anything else.
2. Check your NFTs and the marketplace's active listings page for orders you did not create.
3. Cancel open listings. Marketplaces generally offer an on-chain cancel, which costs gas but invalidates the order on the contract itself. Some also offer an off-chain cancel, which is free but depends on the marketplace's order book, so on-chain cancel is the stronger option when you are worried about a race.
4. Move any other valuable NFTs to a fresh wallet that has never connected to the suspicious site. Do this from a clean device if you can.
5. Revoke any token or NFT approvals the same wallet has granted, using a revocation tool you trust.

If the NFT has already sold, it usually cannot be recovered. Be careful with anyone who offers to "recover" it for a fee, since that is a common second scam.

## Habits that limit the damage

- Keep valuable NFTs in a wallet you rarely connect to anything. Use a separate wallet for minting and trying new sites.
- Avoid listing items in bulk unless you are on the marketplace's own, verified site.
- Treat every "sign in with your wallet" request on a site you reached through a link, ad or DM with extra suspicion.
- Do not rely on a floor price display to judge a prompt. The price you sign is the one in the order, not the one on the page.

## How Signward helps

Signward is built to read signature and transaction requests before you approve them and flag patterns such as marketplace orders with zero or near-zero prices, requests that do not match the stated action, and sites with known phishing signs. It can warn you, but it is not a guarantee, and you should still read what your wallet shows you.

*This article is for education only and is not financial or legal advice. No security practice makes a wallet completely safe.*
