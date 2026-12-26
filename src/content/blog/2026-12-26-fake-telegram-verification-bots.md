---
title: "Fake Telegram verification bots: the 'prove you're human' trap"
description: "Fake verification bots in crypto groups push you to connect a wallet or sign a message; real group verification never needs your wallet or seed phrase."
pubDate: 2026-12-26
category: "explainer"
tags: ["telegram", "phishing", "social engineering"]
sources:
  - title: "Telegram Bots: official documentation"
    url: "https://core.telegram.org/bots"
  - title: "ethereum.org: Protecting yourself from scams"
    url: "https://ethereum.org/en/security/"
  - title: "CISA: Avoiding Social Engineering and Phishing Attacks"
    url: "https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks"
heroPrompt: "An abstract illustration of a friendly doorway guard figure made of simple shapes holding a mask, with a quiet locked vault behind it, muted colors, no text, no logos."
---

A fake Telegram verification bot is a scam that copies the "prove you are human" gate used by many crypto groups. It sends you to a site that asks you to connect a wallet, sign a message, or type a recovery phrase. A real verification step never needs any of these.

## How the scam works

Many legitimate crypto communities use a bot to keep spammers out. A new member sees a button such as "Verify" and clicks it, sometimes solving a simple puzzle. Attackers copy this look. They create a bot with a name close to a well-known one, then place it where it will be trusted.

The usual path has four steps:

1. You join a group, or an admin account is impersonated, and a message tells you to verify to unlock chat.
2. You tap a button that opens a bot chat or an outside website.
3. The page asks you to connect a wallet "to confirm you own assets" or to "check eligibility".
4. The connection leads to a signature request, an approval, or a request for your seed phrase.

The goal is the same as other phishing: get a signature or a secret. The verification story is only a reason to act quickly.

## Why it works on careful people

The gate feels routine. Joining a group, tapping a button and waiting for access is a familiar flow, so people lower their guard. Scammers also use urgency, such as "verify within 5 minutes or be removed", which pushes you to skip checks.

Another factor is that Telegram makes impersonation cheap. Anyone can create a bot, and names, profile pictures and descriptions can be copied. A bot that looks official in a chat is not proof of anything.

## What a real verification step looks like

Genuine anti-spam bots typically ask you to press a button or answer a basic question inside the chat. They do not need to see your wallet. Telegram's own documentation describes bots as programs that run inside the app and react to messages and buttons. Nothing in that design requires a wallet signature to join a group.

Some projects do use token-gated groups, where holding a certain token unlocks access. Even then, proving ownership can usually be done by signing a plain message, which costs no gas and moves no funds. The risk is that a malicious page can disguise something more dangerous as a plain message. So the rule is to read exactly what your wallet shows before you sign.

## Red flags to watch for

- A verification flow that opens an unfamiliar website instead of staying in the chat.
- A request to connect a wallet just to enter a group.
- Any prompt for a seed phrase, private key, or "wallet backup". No legitimate group needs these.
- A bot or admin name that is one character off from the real one.
- A direct message from a "moderator" telling you to verify, since real moderators rarely start private chats.
- A signature request that mentions approvals, permits, or "unlimited" spending.

## What to do instead

Treat a verification button as an unknown link. If the group is genuine, the project's official website or pinned announcement will normally describe how its verification works. Find that page yourself rather than following a link in the chat.

If you want to join a gated group, use a separate wallet with little in it. That limits the damage from a mistake, and it keeps your main holdings away from any new community. If a prompt asks for a signature, stop and read it. A request that grants spending rights is not a verification.

If you already connected a wallet or signed something, do not wait. Move remaining valuable assets to a fresh wallet, then review and revoke any token approvals the site may have obtained using a reputable revoke tool you open yourself. If you typed a seed phrase, assume that wallet is compromised and move funds to a new wallet created on a clean device.

## How Signward helps

Signward is built to show what a wallet request actually does before you confirm it. For a fake verification flow, that means a request that grants token spending rights can be flagged as an approval instead of passing as a simple sign-in. It is one extra check, not a guarantee, so the habits above still matter.

## The takeaway

A verification gate should confirm you are not a bot. It should not confirm you own a wallet. When a group asks for a signature, an approval or a recovery phrase to let you in, the safest answer is to leave and report the bot.

This article is for general education and is not financial or legal advice.
