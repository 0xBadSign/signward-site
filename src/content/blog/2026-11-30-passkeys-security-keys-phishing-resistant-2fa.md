---
title: "Passkeys and security keys: 2FA that resists phishing"
description: "Passkeys and security keys bind a login to the real website, so a fake site cannot capture a usable code. Here is how that protects exchange accounts."
pubDate: 2026-11-30
category: "explainer"
tags: ["passkeys", "2fa", "exchange security"]
sources:
  - title: "CISA: Implementing Phishing-Resistant MFA (fact sheet)"
    url: "https://cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf"
  - title: "CISA: Next Level MFA, FIDO Authentication"
    url: "https://cisa.gov/blog/2022/10/18/next-level-mfa-fido-authentication"
  - title: "FIDO Alliance: CISA and USDA stop credential phishing with FIDO authentication"
    url: "https://fidoalliance.org/cisa-usda-stops-credential-phishing-with-fido-authentication/"
---

Passkeys and hardware security keys are a form of two-factor login that is tied to the real website address. If you are tricked into visiting a fake exchange page, your passkey or key simply does not respond, so there is no code for an attacker to capture and replay. This makes them much stronger against phishing than SMS codes or authenticator app codes.

This post explains why one-time codes can be phished, how passkeys and security keys differ, and how to set them up for the accounts that hold your crypto.

## Why one-time codes can be phished

A six-digit code from SMS or an authenticator app proves you have the device. It does not prove you are typing it into the right website. A phishing page can look identical to your exchange, ask for your password, then ask for your code, and pass both to the real site in real time. The attacker logs in as you before the code expires.

Push approvals have a similar weakness. Attackers who already hold your password can trigger repeated approval prompts and hope you tap "yes" out of habit or annoyance. Number matching reduces this risk, and CISA describes it as a useful interim step, but it is weaker than phishing-resistant methods.

The common thread is that you, a human, are the one deciding whether the page is genuine. Passkeys and security keys remove that decision.

## How passkeys and security keys bind to the site

Both are built on the FIDO and WebAuthn standards. When you register, your device creates a key pair for that specific website. The private key stays on your device or security key. The site stores only the public key.

When you log in, the browser tells your device which website address is asking. The device only signs a challenge for the address it registered with. A lookalike domain is a different address, so there is nothing to sign. The check happens in software between the browser and your device, not in your eyes.

This is why CISA's guidance points to FIDO and WebAuthn as the main widely available phishing-resistant option, and why it treats SMS and basic app codes as a lower tier.

## Passkey or hardware security key

They share the same protocol but store the private key differently.

- **Passkeys** are usually stored on your phone or computer, protected by a fingerprint, face scan or device PIN. Many can sync across your devices through your platform account. They are convenient and a large step up from codes.
- **Hardware security keys** are small physical devices you tap or plug in. The private key never leaves the device. They suit your highest-value accounts, but you must buy and keep spares.

For a normal user, a passkey on a well-protected phone is a solid choice. For an exchange account holding significant funds, a hardware key plus a backup key is a stronger setup. Neither is a guarantee, but both close off the most common route, which is a convincing fake login page.

## What they do not protect against

Phishing-resistant login protects the login. It does not protect everything else, and it is worth being clear about the limits.

- **Wallet signatures.** A passkey on your exchange does nothing if you sign a malicious message in your wallet. Those are separate risks.
- **Malware on your device.** If your computer or phone is compromised, an attacker may act inside your session after you log in.
- **Account recovery.** If a fallback such as SMS reset or email reset remains enabled, an attacker may go around your passkey. A strong login is only as strong as the weakest recovery path.
- **Social engineering.** Someone posing as support can still persuade you to change settings or remove your key.

## How to set it up for your crypto accounts

1. **Start with email.** Your email account resets everything else. Put a passkey or security key on it first.
2. **Then your exchanges.** Enable passkey or security key login wherever it is offered, and add it as your main second factor.
3. **Register a backup.** Add a second key or a second device, and store it somewhere separate. Losing your only key can lock you out.
4. **Remove weak fallbacks.** Where the service allows, turn off SMS codes and set a withdrawal address allowlist or delay.
5. **Bookmark the real site.** Even with a passkey, using a saved bookmark avoids fake pages and sponsored search results.
6. **Keep recovery codes offline.** Store them on paper or in an offline vault, not in a notes app that syncs.

If a site does not support passkeys or keys, an authenticator app is still much better than SMS. Prefer it over text messages, and keep your password unique.

## How Signward helps

Signward is a tool for checking wallet-related risk, such as suspicious sites and signature requests, before you approve them. It does not replace strong account login, and it does not manage your passkeys. Think of the two as covering different layers: passkeys protect how you sign in to services, and a pre-signing check helps you review what you are about to approve in your wallet.

*This article is for education only and is not financial or security advice. Review the settings of each service you use.*
