---
title: "Telegram trading bots: the custody risk behind the speed"
description: "Telegram trading bots often create and hold your wallet keys for you, so a bot breach or fake bot can empty the wallet without any approval from you."
pubDate: 2026-12-01
category: explainer
tags: ["telegram-bots", "custody", "private-keys"]
sources:
  - title: "Telegram bots BONKbot and Solareum users suffer $520,000 in losses (Forklog)"
    url: "https://forklog.com/en/telegram-bots-bonkbot-and-solareum-users-suffer-520000-losses-due-to-hacks/"
  - title: "Crypto trader loses $200K after Telegram bot leaks private keys (Cryptopolitan)"
    url: "https://www.cryptopolitan.com/crypto-trader-loses-200k-telegram-bot/"
  - title: "Bot Wallets Drained? Who Stole Your Binance Life? (OneKey)"
    url: "https://onekey.so/blog/learn/bot-wallets-drained-who-stole-your-binance-life"
heroPrompt: "An abstract illustration of a small paper-plane shape holding a glowing key inside a translucent glass box, with a faint hand reaching toward it from outside."
---

Telegram trading bots let you buy and sell tokens from a chat window. To do that quickly, most of them create a wallet for you and keep its private key on their servers. That makes them custodial in practice: if the bot is breached, impersonated or badly built, your funds can leave without any signature from you.

## How these bots actually work

A typical bot gives you a deposit address when you press start. Behind the scenes, the service generates a keypair and stores the private key so it can trade on your behalf the moment you tap a button. No wallet pop-up appears, no transaction preview, no confirmation on a device you control.

That is the whole appeal: speed. It is also the whole risk. In a normal self-custody wallet, the key stays with you and every action needs your signature. In a bot, the signing happens on someone else's infrastructure, and your protection depends on how well that operator secures it.

## Why a breach looks different from a normal drain

Most wallet drains rely on you approving something: a token allowance, a permit signature, a malicious transaction. Those leave traces you can review and revoke.

A key-level compromise is different. If an attacker holds the private key, they can sign anything on any chain the key works on. There is no approval to revoke because none was needed. Public reporting on the May 2026 SIGMA bot case, for example, described on-chain analysts concluding that the attacker had direct key access rather than exploiting an approval or a contract bug, though the exact cause was not officially confirmed. Earlier cases such as BONKbot in 2024 followed a similar pattern, with users losing funds and operators and users disputing the cause.

The practical lesson: once a key has been exposed, the wallet is finished. Moving funds out and abandoning that address is the only real fix.

## The fake bot problem

Attackers also copy popular bot names. A lookalike bot or a "verification" page can ask you to import a seed phrase, paste a private key, or connect a wallet to "unlock" features. Search results, group chats and direct messages all promote these. Telegram usernames are easy to imitate, and a verified-looking profile picture proves nothing.

A real bot never needs your seed phrase for an existing wallet. If a chat asks for it, that is the scam. Our post on seed phrase phishing covers why.

## Exporting keys creates a second risk

Many bots offer a "export private key" button. Pasting that key into another wallet app, a browser extension, or a website moves the risk rather than removing it. If the key was ever stored by the bot, exporting it does not make it private again. The safer move is to send the funds to a fresh address generated in a wallet you control, then stop using the old one.

## A safer way to use bots if you still want them

You can reduce the damage a bot can do without pretending the risk is gone.

- **Treat bot balances as spending money.** Keep only what you are prepared to lose in the bot wallet. Do not use it as storage.
- **Sweep profits out regularly** to a wallet whose key you generated and hold, ideally a hardware wallet.
- **Never reuse a seed phrase or key** from your main wallet in any bot or related site.
- **Find the bot from the project's official site,** not from search results, replies or group posts. Check the exact username.
- **Turn on Telegram's two-step verification** and review active sessions. A hijacked Telegram account can control a bot wallet, which ties into the account risks described in our post on SIM swaps and exchange account security.
- **Do not paste commands or keys** into the chat because a stranger or a support account told you to.

## How to tell if your wallet is already exposed

Warning signs include small unexplained outgoing transfers, tokens you did not buy, or a bot that suddenly asks you to "re-verify" or "re-import" your wallet. If you suspect exposure, do not wait for a confirmation. Create a new wallet elsewhere, move funds over, and stop using the old address. Revoking approvals on an exposed key rarely helps, since the attacker can simply sign new transactions.

If you are unsure what a wallet has approved or interacted with, our guide to revoking token approvals explains how to check. That helps with approval-based risk, though not with a leaked key.

## How Signward helps

Signward is a browser extension that checks the sites and requests you interact with and flags known phishing domains and risky signing prompts before you confirm. It cannot protect a key held by a third-party bot, because those signatures never pass through your browser. It can help with the fake-bot side, such as a lookalike website that asks you to connect a wallet or sign something unexpected.

## Key takeaway

A Telegram trading bot trades convenience for custody. Use it as you would a prepaid card: load a little, spend it, and keep your real holdings somewhere you control.

*This article is for education only and is not financial advice. No tool or habit makes crypto use completely safe.*
