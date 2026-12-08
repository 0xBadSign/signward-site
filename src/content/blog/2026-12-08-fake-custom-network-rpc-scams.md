---
title: "Fake custom networks and RPC scams: what adding one risks"
description: "A custom network or RPC you add to your wallet controls what balances you see and what you broadcast, so only add networks you have verified yourself."
pubDate: 2026-12-08
category: "explainer"
tags: ["rpc", "custom network", "phishing"]
sources:
  - title: "MetaMask Support: Verifying custom network information"
    url: "https://support.metamask.io/configure/networks/verifying-custom-network-information/"
  - title: "MetaMask Support: Fake token investment scams and pig butchering attacks"
    url: "https://support.metamask.io/privacy-and-security/staying-safe-in-web3/fake-token-investment-scams-and-pig-butchering-attacks"
  - title: "TokenPocket: Beware of custom RPC node scams"
    url: "https://help.tokenpocket.pro/en/security-knowledge/common-fraud-cases/beware-of-custom-rpc-node-scams"
heroPrompt: "An abstract illustration of a signal path passing through a distorted mirror that bends a clear line into a false one, calm muted colors."
---

A custom network, or custom RPC, is a connection setting that tells your wallet which server to ask for balances and where to send your transactions. If a scammer persuades you to add one, they can control what your wallet displays, including balances that look real but cannot be moved.

This post explains what an RPC does, how fake networks are used in scams, and a short checklist before you add one.

## What an RPC endpoint actually does

Your wallet does not hold coins. It holds keys, and it asks a node for blockchain data through an RPC endpoint, a web address that answers requests such as "what is this account's balance?" and "please broadcast this signed transaction".

Wallets ship with trusted defaults for major networks. When you add a custom network, you supply a name, a chain ID, a currency symbol and an RPC URL. The wallet then trusts whatever that URL says.

That trust is the risk. A dishonest endpoint can report invented balances, hide real activity, or return misleading data when your wallet estimates a transaction. MetaMask states plainly that it does not verify custom networks. Its checks catch obvious inconsistencies, but a network can pass them and still be malicious or misrepresented by the site that asked you to add it.

## How scammers use fake networks

The pattern is usually part of a longer con. After building trust through chat, a "friend", an "investment adviser" or a support impersonator, the scammer asks you to add a network, often described as a test network or a special platform chain. MetaMask describes this in its guidance on fake token investment scams: the victim is guided to add a custom network and then a token that imitates a familiar symbol such as USDT or ETH.

Because the token name is just a label chosen by whoever deployed it, a "USDT" on a fake network can show any balance at all. TokenPocket reports similar cases where victims imported a malicious RPC node, saw a balance, and then found it could not be sold or transferred.

The goal is often not to steal from the fake network directly. It is to make a balance look real so you deposit more real funds into the scheme, pay "fees" to withdraw, or send assets from your genuine wallet to an address the scammer controls. This is closely related to the pattern described in our post on pig butchering.

## Why a verified-looking network can still mislead

Several details can make a bad network look plausible:

- **Real chain ID, wrong RPC.** The chain ID may match a legitimate network, while the RPC URL points to a server the attacker runs.
- **Copied branding.** Names, icons and symbols are free text. Anyone can call a network "Ethereum Mainnet Fast".
- **Wallet prompts that feel official.** An "add network" popup comes from your wallet, which can make the request seem more trustworthy than the website that triggered it.

A malicious RPC cannot, by itself, take your private key, since the key stays in your wallet. The danger is what it lets the attacker control: the information you act on. If you believe a balance or a transaction result, you may make decisions that move real money.

## A checklist before adding a custom network

MetaMask's guidance suggests verifying network details against an independent source and researching who runs the network. A practical routine:

1. **Ask why.** If a stranger, a chat contact or an unsolicited message tells you to add a network, treat that as a warning sign on its own.
2. **Find the details yourself.** Look up the chain ID and RPC on the network's official documentation, reached through your own search or a bookmark, not from the message that asked you.
3. **Compare every field.** Check the chain ID, symbol and RPC URL against that independent source. A mismatch in any field is a reason to stop.
4. **Research the network.** Look at its website, its social accounts and the people behind it. A real network has history and independent coverage.
5. **Be careful with imported tokens.** A token with a familiar symbol on an unfamiliar network is not the same asset. Check the contract address.
6. **Reject if unsure.** You can always decline now and try again later after more research.

## If you already added one

Remove the network from your wallet settings and do not deposit anything further. Do not pay any "withdrawal fee" or "tax" to access a balance you were shown. If the scammer also had you sign approvals, review and revoke them, as covered in our guide on revoking token approvals. Be wary of anyone who offers to recover the money, since recovery scams often follow.

If you used a seed phrase anywhere on a related site, move your assets to a fresh wallet.

## How Signward helps

Signward is built to help you read what a request actually asks for before you approve it, and to flag signals such as unfamiliar domains or risky approvals. It cannot judge every custom network, and no tool replaces checking a chain ID and RPC against official documentation yourself.

*This article is for education only and is not financial or security advice.*
