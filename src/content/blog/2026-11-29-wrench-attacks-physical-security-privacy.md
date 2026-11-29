---
title: "Wrench attacks: why crypto privacy is physical safety"
description: "A wrench attack is physical coercion to force a crypto transfer. Here is how attackers find targets and how to reduce what strangers can learn about you."
pubDate: 2026-11-29
category: "explainer"
tags: ["wrench attacks", "privacy", "operational security"]
sources:
  - title: "Jameson Lopp: Known physical Bitcoin attacks (GitHub)"
    url: "https://github.com/jlopp/physical-bitcoin-attacks"
  - title: "ethereum.org: Protect yourself from scams and stay safe"
    url: "https://ethereum.org/en/security/"
  - title: "FTC: What To Know About Cryptocurrency and Scams"
    url: "https://consumer.ftc.gov/articles/what-know-about-cryptocurrency-and-scams"
heroPrompt: "An abstract illustration of a glowing key hidden behind frosted glass, with faint thin lines tracing from it toward a small house, symbolizing exposed personal information."
---

A wrench attack is a crime where someone uses physical force or threats, rather than code, to make a person hand over crypto. The name comes from the idea that a cheap wrench beats expensive encryption. These attacks are rare compared with phishing, but they are serious, and they usually start with information the victim shared themselves.

This post explains how targets are chosen, why self-custody changes the risk, and the practical habits that reduce it.

## Why attackers use force

Most crypto theft is remote. Attackers prefer phishing and malware because it is cheap and low risk. A physical attack only makes sense when the attacker believes a specific person holds a large amount and can be found.

Crypto is also attractive because transfers are irreversible and fast. If a victim is pressured to send funds, there is no bank to call and no chargeback. That is why the aim of prevention is simple: do not be identifiable as someone worth targeting.

## How targets are identified

Attackers rarely guess. They connect small pieces of public information:

- **Public wallet addresses linked to a name.** Posting your address in a profile, a tip jar, or a screenshot ties your identity to your balance, which anyone can look up on a block explorer.
- **ENS names and social handles.** A name like yourname.eth makes the link easy to search.
- **Showing off.** Photos of gains, hardware devices, or lifestyle posts signal that you hold value.
- **Data leaks.** Exchange customer databases and marketing lists have leaked in the past, sometimes exposing names, emails, phone numbers and home addresses. A leak of this kind can tell an attacker who uses crypto and where they live.
- **Delivery and event details.** Shipping addresses on hardware wallet orders, conference badges and meetup photos can reveal location.

None of these alone is a disaster. Combined, they form a profile.

## Why self-custody changes the picture

If your assets sit with a regulated exchange, a thief cannot easily force a withdrawal without also defeating account protections and withdrawal delays. With self-custody, whoever can see or compel your keys controls the funds. That is the trade-off of holding your own assets, and it is a reason to plan for the human side of security as well as the technical side.

Self-custody is still a good choice for many people. The point is to design your setup so that no single moment of pressure empties everything.

## Habits that reduce exposure

**Separate your public identity from your holdings.** Use a different wallet for public activity such as tips, NFTs you display or on-chain community roles. Keep your main savings in a wallet whose address you have never posted.

**Do not discuss balances.** Avoid sharing amounts in chats, replies and screenshots, including blurred ones that leave the address or a recognizable layout visible.

**Be careful with names.** If you use ENS, remember it links a readable identity to every transaction on that address. Consider whether that is acceptable for the wallet you use it with.

**Protect your physical address.** Use a mailbox or forwarding address for hardware orders when you can, and avoid wearing or displaying branded hardware gear that advertises that you hold crypto.

**Limit what one moment can move.** Use a daily-spend wallet with a modest balance and keep larger holdings behind extra steps, such as a multisig that requires more than one signer, or time delays where the setup supports them. A person under pressure can then only reach part of the funds. Choices like this are about reducing damage, not eliminating risk.

**Check your leak exposure.** Search your email on a breach notification service and treat any exchange leak as a reason to change passwords, enable app-based two-factor authentication and expect more phishing, since leaked contact details are often reused for scams.

**Tell trusted people carefully.** The fewer people who know how much you hold and where it is stored, the fewer can be pressured or leaked through.

## If someone does threaten you

Your safety matters more than any amount of crypto. Do not try to be a hero. Contact local emergency services as soon as it is safe, and report the incident to the police. Transfers are traceable on public ledgers, and a prompt report gives investigators the best chance to follow the funds. Avoid anyone who later offers to "recover" them for a fee; that is a separate scam.

## How Signward helps

Signward focuses on the remote side of the problem: it helps you check addresses, approvals and signing requests before you act, so everyday phishing and drainer attempts are easier to spot. It cannot prevent physical coercion, so the privacy habits above remain your own responsibility.

## Key takeaways

- Wrench attacks target people who are identifiable and believed to be wealthy.
- Reduce linkage between your real identity, your address and your balance.
- Split funds so no single moment of pressure reaches everything.
- In a real threat, prioritize your safety and report to the police.

This article is for education only and is not financial, legal or safety advice.
