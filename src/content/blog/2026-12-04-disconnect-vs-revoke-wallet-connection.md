---
title: "Disconnect vs revoke: why leaving a dapp doesn't cancel approvals"
description: "Disconnecting a site from your wallet only ends its view of your address, while token approvals stay on-chain until you revoke them separately."
pubDate: 2026-12-04
category: explainer
tags: ["approvals", "wallet-connection", "revoke"]
sources:
  - title: "EIP-20: Token Standard (approve and allowance)"
    url: "https://eips.ethereum.org/EIPS/eip-20"
  - title: "EIP-1193: Ethereum Provider JavaScript API"
    url: "https://eips.ethereum.org/EIPS/eip-1193"
  - title: "EIP-2612: Permit extension for EIP-20 signed approvals"
    url: "https://eips.ethereum.org/EIPS/eip-2612"
heroPrompt: "An abstract illustration of a cut cable lying beside a still-glowing padlock on a separate chain, in muted teal and amber tones."
---

Disconnecting a site from your wallet only ends that site's ability to see your address and send requests to your wallet. It does not cancel any token approval you already granted. Approvals live on the blockchain, so a site you disconnected from can still spend what you approved until you revoke the approval itself.

## Two different things called "connected"

People often use "connected" for two unrelated states.

The first is a **wallet connection**. When you press "Connect wallet", the site asks your wallet to share one or more accounts. In browser wallets this goes through the provider interface described in EIP-1193, and the result is that the page can read your public address and ask your wallet to sign messages or send transactions. It is a permission about visibility and requests, stored in your wallet or browser.

The second is a **token approval**. An approval is a record in a token contract that says a particular spender address may move a certain amount of your tokens. In the ERC-20 standard (EIP-20) this is the `approve` and `allowance` mechanism. The record sits on-chain, in the token's own storage, and it does not depend on any website being open or connected.

Disconnecting changes the first state. It has no effect on the second.

## What disconnecting does and does not do

Disconnecting is still useful. After you disconnect:

- The site can no longer see your address through the wallet without asking again.
- It cannot silently pop up new signature requests in your wallet session.
- A malicious page cannot keep pestering you from an old session.

But disconnecting does not:

- Remove an unlimited or large token allowance you approved earlier.
- Cancel an NFT "approve for all" permission.
- Invalidate a signed off-chain permission that has not yet been used or has not expired.

A spender contract does not need your website to be connected. If it holds an allowance, anyone able to call that contract in the right way can use it. That is why a drainer that gets one approval can act later, from its own server, long after you closed the tab.

## Signed permissions are a third case

Some approvals never touch the chain when you sign them. EIP-2612 permits and similar schemes let you sign a message that grants an allowance, and whoever holds the signature submits it later. The same applies to some marketplace orders and Permit2-style transfers. Until the signature is used or reaches its deadline, it can remain valid, and it does not appear in a simple list of on-chain approvals until it is submitted.

So a complete clean-up has to consider three things: the wallet connection, on-chain allowances, and any signatures you may have given that are still within their validity window.

## A practical cleanup routine

1. **Disconnect sites you no longer use.** Open your wallet's connected sites or sessions list and remove what you do not recognise or no longer need. For WalletConnect-style sessions, end the session from the wallet app too.
2. **Review on-chain approvals separately.** Use your wallet's approvals view or a reputable approvals checker for each network you use. Look for spenders you do not recognise and for unlimited allowances on tokens you rarely trade.
3. **Revoke what you do not need.** A revoke is a transaction that sets the allowance to zero, so it costs gas. Revoke the risky ones first: unknown spenders, old airdrop-related ones, and anything on a valuable token.
4. **Prefer limited approvals going forward.** When a site lets you edit the spending cap, set it close to the amount you need. This limits what a compromised or malicious spender can take.
5. **Move funds if you suspect a live threat.** If you approved something you now think was malicious, revoking may race against the attacker. Moving the assets to a fresh wallet first is often safer for valuable tokens, then revoking afterward.

## Common misunderstandings

**"I closed the tab, so it's over."** Closing a tab ends the page session only. Any approval remains.

**"The site shows me as disconnected, so I'm safe."** That status reflects the connection, not allowances.

**"Revoking also removes the site's access to my address."** Revoking does not change the wallet connection, and it cannot hide a public address, which is visible on-chain anyway.

**"I only signed, I didn't send a transaction."** A signature can grant spending rights. Read what the prompt says it authorises, not just whether it costs gas.

## When to do this

A good habit is a short review after any session on a new or unfamiliar site, and a fuller review every few months. Do it immediately after anything that felt wrong: a prompt that did not match what you clicked, an unexpected token appearing, or a site you reached through an ad, DM or unfamiliar link.

## How Signward helps

Signward reads approval and signature requests before you confirm them and flags patterns such as unlimited allowances, unfamiliar spenders and requests that do not match the action on the page. That helps you avoid granting a risky approval in the first place, which is easier than cleaning one up. It is a warning aid, not a guarantee, and you should still read what your wallet shows.

*This article is for education only and is not financial advice. No security practice makes a wallet completely safe.*
