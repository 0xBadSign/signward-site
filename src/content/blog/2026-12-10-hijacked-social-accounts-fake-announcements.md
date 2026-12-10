---
title: "Hijacked X accounts: when a trusted profile posts a scam"
description: "A hacked verified account can post a drainer link that looks official, so judge the link and the transaction, never the profile that shared it."
pubDate: 2026-12-10
category: "explainer"
tags: ["social-engineering", "phishing", "x-twitter"]
sources:
  - title: "BleepingComputer: Mandiant's account on X hacked to push cryptocurrency scam"
    url: "https://www.bleepingcomputer.com/news/security/mandiants-account-on-x-hacked-to-push-cryptocurrency-scam/"
  - title: "Infosecurity Magazine: Mandiant's X Account Was Hacked in Brute-Force Password Attack"
    url: "https://www.infosecurity-magazine.com/news/mandiant-x-account-brute-force/"
  - title: "SecurityWeek: Mandiant details crypto theft campaign that hacked its X account"
    url: "https://www.securityweek.com/mandiant-details-crypto-theft-campaign-that-hacked-its-x-account-via-brute-force-attack/"
heroPrompt: "An abstract illustration of a trusted badge-like emblem cracking open to reveal a hook behind it, calm blue and amber tones, no text, no logos."
---

A hijacked social account is a real profile, with real followers and history, that an attacker has taken over to post a scam. Because the account is genuine, the post looks genuine. The safe habit is to treat every link in a crypto-related post as unverified, whoever posted it, and to judge the destination and the transaction instead of the profile.

## What happens in an account takeover

The attacker does not need to fake anything. They gain control of an existing account, then use its reputation. Typical steps look like this:

1. They take over the account through a weak or reused password, a stolen session, a phished login, or a missing second factor.
2. They change the display name, handle or profile picture to match a popular wallet or project, or they leave the identity alone and simply post.
3. They publish an urgent message, usually a free airdrop, a token claim, a mint, or a "security notice".
4. The link leads to a cloned site that asks you to connect a wallet and sign.

The trust you feel comes from the account, not from the content. That is the whole trick.

## A well-documented example

In January 2024, the X account of the security firm Mandiant was taken over. According to press coverage of the company's own investigation, the account was renamed to impersonate a popular Solana wallet and promoted a fake airdrop site. Mandiant said the likely cause was a brute-force password attack and acknowledged that two-factor authentication was not enabled on the account. Reporting tied the campaign to a drainer-as-a-service operation using a drainer known as CLINKSINK.

The lesson is not that one company was careless. A firm whose job is security was fooled by a missing safeguard on a social profile, which shows how easily any account can be used against its own audience.

## Why a hacked account is so convincing

Several things make this attack work better than an ordinary phishing message:

- **Borrowed authority.** Followers know the account and have seen genuine posts from it.
- **Speed.** The post often reaches many people before the owner regains access and deletes it.
- **Engagement as proof.** Replies and likes may come from bots or from people who were already tricked, which looks like social proof.
- **No spelling mistakes.** Attackers copy the tone and layout of real announcements.

Platform badges also do not prove that a post is safe. A badge says something about the account at that moment. It does not say that the person typing today is the owner.

## How to read a suspicious post

Check the post against facts you can verify elsewhere:

- **Is the offer unexpected?** Surprise airdrops, "last chance" claims and urgent security notices are the common lures.
- **Is it only on social media?** A real project usually has the same news on its official website, documentation and other channels. Open those yourself, typed or bookmarked, not through the post.
- **Does the post push a deadline?** Pressure is a signal, not evidence.
- **Did the name or handle change recently?** A sudden rename to a different brand is a strong warning.
- **Are replies limited or full of identical praise?** That can hide questions from real users.

If you cannot confirm the news through a second independent route, do nothing. Missing a genuine airdrop costs little. A drained wallet does not come back.

## What to do at the wallet level

Even if you click, you still have a chance to stop. The scam only works if you sign.

- Open links to claim pages in a browser profile with no wallet extension, just to look at them.
- Never enter a seed phrase on a website. No real project asks for it.
- Read the signature request. Unreadable data, requests for token approvals, or a "claim" that asks for permission over all your tokens are red flags.
- Use a separate wallet with a small balance for anything new, and keep long-term holdings elsewhere.
- If you did sign something suspicious, revoke the approval and move remaining assets to a fresh wallet quickly.

## If you run an account yourself

Projects and creators can lower their own risk:

- Turn on two-factor authentication using an authenticator app or a security key rather than SMS.
- Use a unique, long password from a password manager.
- Limit who has access, and remove old connected apps and sessions regularly.
- Prepare a plan for fast recovery: who contacts the platform, who posts a warning on other channels, and where followers should look for the truth.
- Pin a message that tells users the team will never ask for a seed phrase or send surprise claim links.

## How Signward helps

Signward is a wallet security tool that reviews a link or a pending transaction before you sign. It can flag lookalike domains and risky requests such as broad token approvals, which is useful when the link came from a source you trusted. It cannot tell you that a post is authentic, and no tool removes the need for you to confirm news through another channel.

*This article is for education only and is not financial or legal advice.*
