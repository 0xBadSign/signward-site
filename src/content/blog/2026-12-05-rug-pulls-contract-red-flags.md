---
title: "Rug pulls: contract red flags to check before you buy"
description: "A rug pull is when a token's creators drain liquidity or abuse hidden contract powers; owner permissions and upgradeable proxies are the signs to check."
pubDate: 2026-12-05
category: explainer
tags: ["rug-pull", "smart-contracts", "tokens"]
sources:
  - title: "EIP-173: Contract Ownership Standard"
    url: "https://eips.ethereum.org/EIPS/eip-173"
  - title: "EIP-1967: Proxy Storage Slots"
    url: "https://eips.ethereum.org/EIPS/eip-1967"
  - title: "EIP-20: Token Standard"
    url: "https://eips.ethereum.org/EIPS/eip-20"
heroPrompt: "An abstract illustration of a rug being pulled from under a row of small glowing coins, in muted teal and amber tones, no text."
---

A rug pull is when the people behind a token take the value out from under its buyers. They either pull the liquidity that makes the token tradable, or they use powers hidden in the contract to mint, freeze or tax holders. You cannot remove the risk, but a few checks on ownership, upgradeability and liquidity expose many of the common setups before you put money in.

## The two main shapes of a rug pull

Most rug pulls fall into one of two patterns.

The first is a **liquidity pull**. A token trades against a pool, for example the token paired with ETH. Whoever supplied that pool's liquidity holds receipt tokens that let them withdraw it. If they withdraw, the pool empties of the valuable asset, and what remains is a token nobody can sell for anything meaningful. The price chart drops to near zero within one or two transactions.

The second is a **contract power abuse**. The token contract itself contains functions that only a privileged address can call. Examples include minting new supply, changing transfer taxes to a very high value, blocking specific addresses from selling, or pausing all transfers. The creators wait for buyers, then use the power.

Both patterns depend on the same thing: someone keeps control that ordinary holders do not have. Your checks are about finding out who holds that control and whether it has really been given up.

## Check who owns the contract

Many contracts follow a simple ownership pattern, formalised in EIP-173. There is an `owner` address, and certain functions are restricted to it. On a block explorer you can read the owner on the contract's page, usually under "Read contract".

What you want to see is one of two things. Either the contract has no owner-only functions that matter, or the owner has been renounced, meaning set to the zero address so nobody can call those functions any more. Renouncing is not a guarantee of safety on its own, because a token can be dangerous in other ways, but an active owner who can change taxes or block wallets is a clear open risk.

Also look at what the restricted functions actually do. A function that changes a marketing wallet is minor. A function that can set an individual address's balance, blacklist sellers, or mint without a cap is a serious one.

## Check whether the code can be swapped

A verified contract on an explorer lets you read the source. That helps only if the code you read is the code that runs. Many projects use an **upgradeable proxy**. In that design, the address you interact with forwards calls to a separate implementation contract, and an admin can point the proxy at new code later. Storage slots for this are standardised in EIP-1967, and explorers often show a "Read as Proxy" option or an implementation address.

If a token is behind a proxy, the code you reviewed today can be replaced tomorrow. That is not always malicious. Established projects upgrade for good reasons, usually with a timelock and a multisig as admin. The red flag is an upgradeable token whose admin is a single fresh wallet with no delay. Ask who can upgrade, how fast, and whether holders get any warning.

## Check where the liquidity sits

For a pool-traded token, find the liquidity position and see who holds the receipt tokens. There are three common situations:

- The receipt tokens are held by an ordinary wallet. That wallet can withdraw at any time.
- The receipt tokens are sent to a burn address. The liquidity can no longer be withdrawn by anyone.
- The receipt tokens are in a lock contract with a release date. The liquidity is stuck until then, and the date matters.

A short lock that ends soon only delays the problem. Also check how large the pool is compared with the amount you plan to buy. A tiny pool means your own purchase moves the price a lot, and exits are hard even without any bad intent.

## Check holder concentration and behavior

Open the token's holder list. If a handful of wallets, other than the pool and known lock contracts, hold most of the supply, they can sell into the pool and collapse the price. Look for many new wallets that were funded from one source around launch, since that pattern is often one actor splitting holdings to look distributed.

Also look at the early transactions. Large buys by wallets connected to the deployer shortly before public promotion are worth noticing. None of this proves fraud alone, but several of them together describe a setup that favors insiders.

## Remember what these checks cannot show

A clean result is not a clearance. Contracts can be written so that dangerous behavior lives in a place you did not look, and sellers can pass every check and still abandon a project. Social proof such as influencer posts, large follower counts and trending lists is easy to buy and tells you nothing about the contract.

Keep position size to money you can afford to lose, buy from a separate hot wallet, and be wary of any token you only learned about through an unsolicited message. If a token is also impossible to sell after you buy it, that is the related honeypot trap covered in our earlier post.

## How Signward helps

Signward is a wallet-safety tool that reviews what a transaction or approval would do before you sign. It can flag requests that grant broad token permissions, which is relevant when a fresh token asks for an approval right after you buy it. It does not predict whether a project will succeed, and it cannot detect every contract risk.

This article is educational and is not financial advice. Always do your own research.
