# Nostr Spark — Native Asset Payment PoC

A proof of concept for a proposed Nostr NIP: metadata-driven, wallet-agnostic
on-chain payments ("Sparks") triggered directly from a Nostr client.

Single-file, vanilla JS (no build step) — open `index.html` in a browser.

## Idea

A recipient publishes a `wallets` array in their Kind 0 profile metadata (an
extension to NIP-01). Each entry describes one receiving address: asset,
chain (CAIP-2), address, and an optional deep-link template.

A sending client reads that array, auto-detects which wallets the user
actually has available in the browser — via
[EIP-6963](https://eips.ethereum.org/EIPS/eip-6963) for EVM chains and
[Wallet Standard](https://github.com/wallet-standard/wallet-standard) for
Sui/Solana/Bitcoin — and hands off the payment to whichever one matches:
the extension's own API on desktop, or a deep link on mobile if no
extension is present. No wallet names are hardcoded anywhere; detection is
purely capability-based.

Before handing off, the client publishes a **Kind 9736 "Spark Request"**
event to a relay. This is distinct from a Zap (Kind 9734/9735): Zaps are
Lightning-only and settle in-app, while a Spark opens a native wallet and
transfers an on-chain asset — the transaction itself is signed and
submitted by the user's wallet, not by the client. There's no receipt
event; confirmation comes directly from the wallet.

## Try it

Open `index.html`, then:

1. Load a recipient profile (fetch from a relay by pubkey, or load the
   built-in demo profile).
2. Select an asset from the wallets found in that profile.
3. Enter an amount and press **Spark / Send**.

The client publishes the Kind 9736 event to the relay, then opens the
matching wallet extension or deep link.

⚠️ **This connects to real wallet extensions / apps.** If you confirm a
transaction there, it may actually execute depending on your network
settings. Only use test wallets / test networks — do not use real funds.

## Status

Purely a demonstration of the wallet-discovery and hand-off flow, built to
accompany a NIP draft. Not production code.
