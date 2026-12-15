---
title: "Unlimited token approvals: why a spending cap is safer"
description: "An unlimited token approval lets a contract spend your whole balance of that token, forever. Setting an exact cap limits the damage if that contract fails."
pubDate: 2026-12-15
category: "explainer"
tags: ["token approvals", "allowances", "wallet hygiene"]
sources:
  - title: "EIP-20: Token Standard (approve and allowance)"
    url: "https://eips.ethereum.org/EIPS/eip-20"
  - title: "Revoke.cash: What are token approvals?"
    url: "https://revoke.cash/learn/approvals/what-are-token-approvals"
  - title: "Uniswap Docs: Permit2 overview"
    url: "https://docs.uniswap.org/contracts/permit2/overview"
---

An unlimited token approval is a permission that lets a smart contract spend any amount of one of your tokens, at any time, until you cancel it. Most apps request it by default so you do not have to approve again. The trade-off is that your exposure to that contract never shrinks on its own.

This post explains how allowances work, why "unlimited" is the default, and how setting a cap changes your risk.

## How a token allowance works

Tokens such as ERC-20s do not let a contract pull funds from your wallet on its own. You first call `approve(spender, amount)` on the token. That records an allowance: the spender may later move up to that amount from your address using `transferFrom`. This design is part of the standard token interface (EIP-20).

Two details matter. The allowance is stored on the token contract, not in your wallet app, so it persists even if you uninstall the wallet or close the website. And it does not expire. An allowance you granted a year ago works the same today as the day you granted it.

## Why apps ask for "unlimited"

An exact-amount approval means a new approval transaction, and a new gas fee, every time you use the app. To avoid that friction, many interfaces request the largest possible value, often shown as a huge number or the word "unlimited". It is a convenience choice, not a technical need.

That convenience has a cost. Your tokens are protected only by the safety of the approved contract, for as long as the approval exists. If the contract has a bug, is upgraded by a compromised admin, or was malicious from the start, the attacker inherits your permission.

## What "unlimited" exposes

Consider two cases. In the first, you approve a swap contract for exactly the 500 tokens you want to trade. The swap uses them and the allowance drops to zero. In the second, you approve the same contract for unlimited tokens. The swap works the same way, but afterwards the contract can still move every token of that type you hold now or receive later.

If that contract is later exploited, the first case exposes nothing, since the allowance is already used up. The second exposes your entire balance of that token, including deposits you make months afterwards. The approval is the attack surface, and unlimited makes it as large as it can be.

This is also why phishing sites ask for approvals. A fake site cannot take your tokens without a permission, so it tries to obtain one, usually unlimited. A habit of reading the amount before confirming catches this pattern.

## How to set a cap

Most wallets let you edit the spending cap before you confirm. Look for an option such as "custom spend limit" or "edit permission" on the approval screen.

- **Match the cap to the task.** If you plan to swap 500 tokens, set the cap to 500, or a little above to allow for rounding.
- **Check the spender.** The prompt should name the contract you expect. If the address is unfamiliar or the app is one you reached through a link in a message, stop.
- **Treat zero-value surprises as warnings.** An approval request that appears when you were only supposed to view a page, or sign in, is not routine.

Be aware that some apps request a larger amount than you edited, or refuse to proceed with a low cap. That is a judgment call. For a service you use often and trust, a bigger cap may be reasonable. For a one-time visit to a new app, a tight cap is cheap insurance.

## Signature-based approvals are different

Not every permission shows up as an on-chain approval. Some tokens support permit signatures, and Permit2 lets an app collect a signed message that authorizes spending later. These carry an amount and an expiry inside the signed data, and they cost no gas to sign, which is why they are popular with attackers. The same rule applies: read the amount, the spender and the deadline before you sign. A prompt that is hard to read is a reason to decline.

## Review and revoke what is left

Setting caps helps going forward, but older approvals remain. Periodically look at the active approvals for your address using an approvals checker, and revoke any you no longer use. Revoking costs a small gas fee, so prioritize large balances, unlimited allowances and apps you have stopped using. Use a checker you reached by typing the address yourself or from a bookmark, since fake "revoke" sites exist.

## What a cap does not do

A cap limits how much one contract can take. It does not make a contract safe. If you set an exact cap for a malicious spender, you can still lose that exact amount. It also does not help with seed phrase theft or malware on your device. Treat caps as one layer alongside using a separate hot wallet with limited funds, checking the site before you connect and reviewing what each prompt asks you to approve.

## How Signward helps

Signward is built to show what a signature or approval request actually grants, including the spender, the amount and whether it is unlimited, before you confirm it. That makes an oversized permission easier to notice. It does not replace judgment about whether you trust the app asking.

*This post is for education only and is not financial or security advice. No tool or habit removes all risk.*
