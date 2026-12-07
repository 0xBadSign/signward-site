---
title: "Browser-in-the-browser: fake popups that mimic real logins"
description: "A browser-in-the-browser attack draws a fake login window inside a web page, with a convincing address bar. Here is how to test a popup and stay safe."
pubDate: 2026-12-07
category: "explainer"
tags: ["phishing", "browser-in-the-browser", "fake popups"]
sources:
  - title: "Kaspersky: Browser-in-the-browser attack, a new phishing technique"
    url: "https://www.kaspersky.com/blog/browser-in-the-browser-attack/43554/"
  - title: "Malwarebytes: Attackers are using Sneaky 2FA to create fake sign-in windows that look real"
    url: "https://www.malwarebytes.com/blog/news/2025/11/attackers-are-using-sneaky-2fa-to-create-fake-sign-in-windows-that-look-real"
  - title: "Mimecast: Browser-in-the-Browser (BitB) phishing campaign"
    url: "https://www.mimecast.com/threat-intelligence-hub/browser-in-the-browser-phishing-campaign/"
---

A browser-in-the-browser (BitB) attack is a phishing trick where a web page draws a fake popup window, complete with a title bar, padlock and address bar, and loads the attacker's login form inside it. Because the "address bar" is just part of the page, it can show any URL the attacker likes, including a real one.

This post explains how the trick works, why it matters for crypto users, and a few quick tests that expose a fake window.

## What a browser-in-the-browser attack is

Many sites let you sign in through a separate popup, for example "Continue with Google" or "Connect wallet". Real popups are genuine browser windows, and their address bar belongs to the browser. People have learned to glance at that bar and trust it.

The BitB technique was described publicly by a security researcher known as mr.d0x. The attacker builds a page that imitates such a popup using ordinary HTML and CSS. The imitation includes window controls, a lock icon and a text field that looks like a URL bar. Inside the frame, the page loads a phishing form. Security vendors including Kaspersky, Mimecast and Malwarebytes have reported the approach in real campaigns, and Malwarebytes described a phishing kit sold to criminals that includes this capability.

The key point is simple: anything drawn inside the page can be faked. Only the real browser chrome, the toolbar and tabs outside the page area, is trustworthy.

## Why it works so well

The attack targets a habit rather than a flaw. Security advice often says "check the URL before you type your password". BitB gives you a perfect-looking URL to check. The fake window also copies the look of your operating system and browser, so it feels native.

Campaigns usually add a pressure step first. Reported examples include a message claiming a copyright complaint, followed by a fake CAPTCHA, and only then the fake sign-in popup. By the time the login appears, the visitor is already in a hurry and has stopped looking closely.

## Why crypto users should care

Most BitB campaigns aim at email, social media and cloud logins, but those accounts are valuable to crypto users too. A stolen email account can reset exchange passwords. A stolen social account can be used to post fake announcements or send fake support messages. An exchange login captured through a fake popup can be used right away, sometimes together with a relayed one-time code.

Wallet connection flows can be imitated too. A fake "connect wallet" or "sign in with your wallet" window inside a page can ask for a seed phrase, which no real wallet popup ever does. A page that shows its own window asking for your recovery words is a scam regardless of how real the frame looks.

## Quick tests for a fake popup

None of these needs special tools.

1. **Try to drag it out.** A real popup is its own window and can be dragged outside the edge of the parent browser window. A fake one is stuck inside the page and gets clipped at the border.
2. **Look at the taskbar or dock.** A genuine popup usually appears as a separate window. A fake one does not.
3. **Minimize or move the main window.** If the popup disappears with the main browser window, it was part of the page. This test is described in Kaspersky's write-up.
4. **Right-click inside it.** On many fake windows, the context menu will show page options like "Inspect" for the whole page rather than a separate window.
5. **Check the real address bar.** Look at the toolbar of your actual browser, above the page. If that shows a site you did not expect, stop.

If a popup fails any test, close the whole tab. Do not type anything into it.

## Habits that beat the trick

- **Open the service yourself.** Type the address or use a bookmark you made earlier, then sign in there. Skip popups that appeared after clicking a link in a message.
- **Use a password manager.** These tools fill credentials based on the real site address, so they stay empty on a fake page. An empty autofill on a page that looks right is a useful warning.
- **Prefer passkeys or hardware security keys.** They are tied to the real site and will not work on a lookalike. Our post on passkeys covers this in more detail.
- **Never enter a recovery phrase into any web page.** Wallet popups do not ask for it. See our post on seed phrase phishing.
- **Be suspicious of urgency.** Copyright claims, account suspension notices and fake CAPTCHAs are common first steps.

## How Signward helps

Signward is a wallet security tool that reviews connection and signing requests before you approve them. It can flag requests that come from a site address that does not match a known project, which helps when a fake page tries to lead you into a wallet prompt. It does not replace the habits above, and it cannot judge a fake login window for a non-wallet account such as email.

## What to do if you entered details

Change the password for the affected account from a separate, trusted device or a fresh browser session. Turn on phishing-resistant two-factor sign-in, and sign out other sessions. If it was an exchange account, contact the exchange through its official app or website. If you typed a seed phrase anywhere, treat that wallet as compromised and move funds to a new wallet created with a new phrase.

*This article is for education only and is not financial or legal advice. No security measure is a guarantee, so take care with every sign-in and signature.*
