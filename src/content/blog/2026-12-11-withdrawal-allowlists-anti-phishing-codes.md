---
title: "Withdrawal allowlists and anti-phishing codes explained"
description: "A withdrawal allowlist limits where an exchange account can send funds, and an anti-phishing code marks real emails. Here is how to set both up."
pubDate: 2026-12-11
category: "guide"
tags: ["exchange security", "allowlist", "phishing"]
sources:
  - title: "CISA: Avoiding Social Engineering and Phishing Attacks"
    url: "https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks"
  - title: "FTC: What To Know About Cryptocurrency and Scams"
    url: "https://consumer.ftc.gov/articles/what-know-about-cryptocurrency-and-scams"
heroPrompt: "An abstract illustration of a vault door with a single narrow approved path leading out of it, calm blue and amber tones, no text, no logos."
---

A withdrawal allowlist is an exchange setting that only lets your account send funds to addresses you saved in advance, usually with a waiting period for new ones. An anti-phishing code is a secret phrase the exchange adds to its genuine emails. Together they make a stolen password or a convincing fake email far less costly.

This guide explains what each control does, where it falls short, and how to configure them sensibly. Exact menu names differ between exchanges, so treat the steps as a pattern rather than a script.

## What a withdrawal allowlist does

Most exchange thefts follow the same path. An attacker gets into the account, or tricks the owner into approving a login, and then withdraws everything to an address they control. The allowlist breaks that last step.

When the feature is on, withdrawals go only to addresses on your saved list. Adding a new address usually triggers extra verification, such as an email code, a security key tap, and often a cooling-off period, commonly a day or more. Some exchanges call it an address book, trusted addresses or whitelist. The names vary, the idea does not.

The cooling-off period matters as much as the list. If an attacker adds their own address, you get time to notice the alert email and lock the account before any money moves.

## What it does not do

An allowlist protects the account, not your judgment. It will not help in these cases:

- You add the attacker's address yourself, for example after being told to "move funds to a safe wallet" by a fake support agent.
- The attacker already holds a trusted device and every verification factor, and the exchange does not enforce a waiting period.
- You copy a poisoned or swapped address into the list. If a lookalike address ended up in your clipboard, you have allowlisted the wrong destination.
- Your self-custody wallet is drained. The exchange cannot see signatures made from your own wallet.

So the list is a strong second lock, not a replacement for care when you add entries.

## Anti-phishing codes: what they are for

Phishing emails and texts often imitate exchange security alerts: "unusual login", "withdrawal pending, click to cancel". An anti-phishing code is a word or phrase you choose and the exchange includes in every genuine email it sends you. A fake email cannot include it because the attacker does not know it.

This works best as a quick filter. If an email claims to be from the exchange and lacks your code, treat it as fake and do not click anything. If the code is present, you still should not rush, but the message is more likely genuine.

Limits to know:

- The code only helps if you remember to look for it. Many people skim past it.
- It does not cover text messages or social media DMs unless the exchange says it does.
- If an attacker has already compromised your inbox or the account itself, they may see the code. It defends against outsiders, not insiders.
- Do not reuse the code anywhere else, and do not make it something guessable like your username.

## How to set both up

1. Turn on a phishing-resistant second factor first. A security key or passkey is stronger than SMS codes. See our post on passkeys and security keys.
2. Find the security settings and enable the withdrawal allowlist or address book. If there is an option to restrict withdrawals to allowlisted addresses only, choose it.
3. Add only addresses you control or have verified through a separate channel. Check the full address, not just the first and last characters.
4. Send a small test transfer to a newly added address before moving anything large.
5. Set an anti-phishing code that is unique and unrelated to your other credentials.
6. Review the exchange's alert settings so you get emails and push notifications for logins, new devices, new addresses and withdrawals.
7. Learn the lockout path. Know where the "freeze account" or "disable withdrawals" option is before you ever need it.

## Habits that make the controls work

- Reach the exchange by typing the address yourself or using a bookmark, never from an email link or a search ad. See our post on sponsored search ads.
- Treat any request to add a new address "urgently" as a scam signal. Real support does not ask you to move funds to a different address.
- Keep your email account secured to the same standard. Password reset flows usually run through it.
- Revisit the allowlist now and then and delete addresses you no longer use.

## How Signward helps

Signward focuses on the wallet side of these risks. It warns when a site or signature request looks like known phishing, and it helps you read what a transaction or approval would actually do before you confirm it. It does not manage exchange accounts, so the settings above remain something you configure with your exchange directly.

## Summary

A withdrawal allowlist with a waiting period makes a hijacked exchange account much harder to empty, and an anti-phishing code gives you a quick way to dismiss fake emails. Neither is a guarantee, and both depend on you adding only trustworthy addresses and reaching the exchange through bookmarks. Set them up once, test them, and revisit them occasionally.

This article is for general education and is not financial advice.
