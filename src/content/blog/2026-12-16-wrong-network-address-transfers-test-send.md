---
title: "Wrong network, wrong address: how to send crypto safely"
description: "Crypto transfers cannot be reversed, so check the network and address, send a small test first, and only then move the full amount."
pubDate: 2026-12-16
category: "guide"
tags: ["transfers", "wallet hygiene", "address checks"]
sources:
  - title: "EIP-55: Mixed-case checksum address encoding"
    url: "https://eips.ethereum.org/EIPS/eip-55"
  - title: "EIP-155: Simple replay attack protection (chain IDs)"
    url: "https://eips.ethereum.org/EIPS/eip-155"
  - title: "ethereum.org: Staying safe in Ethereum and crypto"
    url: "https://ethereum.org/en/security/"
heroPrompt: "An abstract illustration of two separate road networks with a single bridge between them and a small marker crossing first, calm muted colors, no text, no logos."
---

To send crypto safely, confirm three things before you press send: the receiving address, the network you are sending on, and the asset itself. For any large or first-time transfer, send a small test amount first and move the rest only after it arrives. Blockchain transfers are final, so this habit is your main safety net.

This guide covers the most common ways transfers go wrong and a short routine that prevents most of them.

## Why mistakes are so costly

A transaction on a public blockchain is final once it is confirmed. There is no bank, support desk or chargeback process built into the protocol. If you send to the wrong address, the funds belong to whoever controls that address, if anyone does. If you send to an address that nobody controls, the funds are effectively gone.

Wrong-network sends are a separate problem. The same address format often works on many chains, so a wallet will happily let you send on a network the receiver does not support. Sometimes the funds can be recovered by whoever controls the receiving keys, and sometimes they cannot. It depends on the exchange, the chain and the token, and you cannot count on it.

## The three things to verify

**1. The address.** Addresses are long strings that humans cannot meaningfully read. Do not trust a quick glance at the first and last few characters, because an attacker can generate lookalike addresses that match both ends. Compare the full string, or at least several characters in the middle too. Copy it from the source you trust, such as your own wallet or exchange deposit page, and paste it rather than retyping it.

On Ethereum-style chains, many addresses use mixed upper and lower case letters. That is a checksum defined in EIP-55. It lets software catch some typing errors, but it only protects against accidental typos. It does not tell you the address belongs to the person you intend to pay.

**2. The network.** The same asset can exist on several networks, for example as separate tokens on different chains. An exchange deposit page usually asks you to choose the network, and the address for one network may be invalid or unmonitored on another. Make sure the network in your wallet's send screen matches the network the receiver expects. On EVM chains, each network has a chain ID (the idea is formalized in EIP-155), and your wallet shows the network name next to the account. Read it before you confirm.

**3. The asset.** Check the token contract, not just the name. Fake tokens often copy names and tickers. If you are sending a token, confirm you picked the right one from your own holdings rather than a lookalike. Also confirm the amount and the decimals. A missing digit is easy to make and impossible to undo.

## The test transaction routine

A test transaction costs a small fee and removes most of the uncertainty.

1. Open the receiving side first and copy the deposit address from there.
2. Check the network label on the receiving side and in your wallet.
3. Send a small amount, enough to be above any minimum deposit but small enough that losing it would not hurt.
4. Wait for confirmation, then check that it shows up on the receiving side.
5. Send the remaining amount, again pasting the address freshly rather than reusing the one in your clipboard from earlier.

For addresses you will pay repeatedly, save them in your wallet's address book only after a successful test. That reduces the chance of picking the wrong entry later, though you should still glance at the full address when you send.

## Where attackers fit in

Several scams target exactly this moment of copying and pasting. Clipboard malware swaps the address you copied. Address poisoning plants a lookalike in your transaction history so you copy the wrong one later. Fake support agents ask you to "verify" your funds by sending them somewhere. A test transaction does not stop all of these, but verifying the full address on a trusted screen before the final send catches most of them. If your wallet or hardware device shows the destination address on its own display, compare that with the address you intended, since software on your computer can alter what the browser shows.

## What to do after a mistake

Act quickly but calmly. If you sent to an exchange on the wrong network, contact that exchange's support with the transaction hash, because some platforms can help in specific cases. If you sent to a personal address, there is usually no recovery route. Be wary of anyone who contacts you offering to recover the funds for a fee, since recovery scams commonly follow a first loss.

## How Signward helps

Signward is built to show what a transaction will do before you sign it, including the destination address and the network it targets, so mismatches are easier to notice at the moment that matters. It cannot confirm that an address belongs to the person you meant to pay, so the test transaction habit still applies.

## A short checklist

- Copy the address from the trusted source and compare the full string.
- Match the network on both sides.
- Confirm the token contract and the amount.
- Send a small test and wait for it to arrive.
- Then send the rest.

This post is for educational purposes only and is not financial advice.
