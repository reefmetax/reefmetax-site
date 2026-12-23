---
title: Post-Quantum Security in Crypto: Why Pyth Network Joined Base's 33-Member Working Group
date: 2026-12-23
description: A plain-English look at post-quantum crypto security, why Pyth Network joined Base's 33-member Post-Quantum Working Group targeting Q1 2027, what Anthropic's 220+ cryptography notes revealed about Bitcoin and Zcash, and what holders should do today.
faq:
  - q: Do crypto holders need to move their funds for post-quantum security today?
    a: No. Base states that no action is needed today, users do not need to move funds or switch wallets, and holders should ignore any site or message telling them to migrate assets now. Coinbase CEO Brian Armstrong also noted there is no immediate threat, though teams are working urgently to upgrade.
  - q: Why did Pyth Network join Base's Post-Quantum Working Group?
    a: Pyth joined as one of 33 founding members to help keep on-chain market data verifiable in a post-quantum world. Because DeFi apps rely on cryptographically signed price feeds, oracle signature verification needs to be tested and upgraded alongside wallet signatures before mainnet launch.
  - q: When is Base targeting post-quantum account support?
    a: Base is targeting Q1 2027 for post-quantum account support and H1 2027 for the full stack, with the 33-member working group kicking off in January 2027. Base notes these roadmap dates are targets and may change.
---
Quantum computing has been all over crypto timelines this week, and a lot of holders are asking the same two questions: is my wallet in danger today, and why are major teams suddenly talking about post-quantum upgrades?

The short version is calm and practical. No quantum computer today can break Bitcoin or Ethereum wallets, but upgrading an entire crypto ecosystem takes years of coordination. That is why Base just launched a 33-member Post-Quantum Working Group with Pyth Network as a founding member, why Anthropic released more than 220 cryptography research notes on Bitcoin and Zcash, and why builders are starting the work now instead of waiting.

## Why quantum computers matter to crypto wallets

Every time you send a coin, swap a token, or approve a transaction, your wallet signs that request using elliptic-curve cryptography. Today's computers cannot reverse a public signature to figure out your private key.

A large enough quantum computer running Shor's algorithm could eventually break those elliptic-curve signatures. If that happened before networks upgraded, an attacker could forge signatures and spend funds from exposed accounts. Post-quantum cryptography replaces those signatures with math, such as hash-based or lattice-based schemes, designed to resist quantum attacks.

Coinbase CEO Brian Armstrong summed up the timeline on [December 23](https://x.com/brian_armstrong/status/2135640727719739420): "Short version: no immediate threat, but it's worth moving with urgency to upgrade, which is exactly what we're doing."

## Base launches a 33-member Post-Quantum Working Group with Pyth

On [December 17](https://x.com/base/status/2133623775396860330), Base introduced the [Base Post-Quantum Working Group](https://www.base.org/blog/post-quantum-working-group) with 33 founding members across wallets, exchanges, DeFi protocols, bridges, oracles, and infrastructure providers. Alongside Pyth Network, founding members include Coinbase, Ledger, Phantom, Rainbow, Uniswap, Aave, 1inch, Morpho, Alchemy, Fireblocks, Privy, and RedStone.

The group kicks off in January 2027 with three clear goals:

- Review integrations by the end of January to map how users sign, which smart contracts verify signatures, and how contract upgrades get approved.
- Test real end-to-end flows on Base testnet once post-quantum accounts go live there, including normal checkouts, canceled approvals, and retries after dropped connections.
- Support post-quantum accounts when they launch on Base mainnet, or share a clear rollout schedule.

Base is [targeting Q1 2027](https://x.com/base/status/2133623778189996054) for post-quantum account support and H1 2027 for the full stack. Participation is voluntary and non-binding, and roadmap dates are targets that may change.

## Why Pyth Network is at the table

On [December 18](https://x.com/PythNetwork/status/2133848669166190716), Pyth Network confirmed its seat in the working group with one line that explains why oracles matter here: "Market data you can verify has to stay verifiable, quantum or not."

Price oracles sit underneath DeFi lending, perpetuals, and on-chain settlement. When Pyth delivers a price feed to a smart contract, that update is cryptographically signed so apps can verify it came from authorized data publishers. Upgrading user wallets is only half the job; if the price feeds and smart contracts underneath DeFi apps are not quantum-ready too, the stack still has a weak link. Having Pyth in the room from day one means price verification gets tested alongside wallet signatures before mainnet rollout.

## What Anthropic's 220+ cryptography notes revealed

The conversation picked up even more speed on December 22 when Anthropic published a public GitHub repository with more than 220 numbered cryptography research notes drafted by Claude, highlighted by [Wu Blockchain](https://x.com/WuBlockchain/status/2135479597752070277) and [Crypto Briefing](https://cryptobriefing.com/anthropic-bitcoin-quantum-upgrade-risk/). The repository is explicitly framed as rough research notes rather than a product launch, and two studies stood out:

- **Bitcoin trade-offs:** Note 000011 examines a December 7 Delving Bitcoin proposal combining standard elliptic-curve spending with a SHRINCS hash-based post-quantum backup. It highlights the block-space cost: a stateless SHRINCS signature takes 5,777 bytes, meaning a Bitcoin block that fits roughly 4,700 Taproot payments today would fit just over 300 stateless post-quantum backup transactions.
- **Zcash privacy trade-offs:** Note 000012 uses Zcash's proposed Tachyon protocol to show why privacy networks face heavier math. A lattice commitment takes 594 bytes compared to a 32-byte elliptic-curve point, and a shifted lattice key with its signature takes 2.9 kB compared to 96 bytes on a curve.

## What holders should do right now

Base's own guidance is clear: no action is needed today. You do not need to move funds or switch wallets, and you should ignore any site or message telling you to migrate assets right now. When upgrades roll out, follow official announcements from your wallet provider and network.

Crypto moves fast, and seeing wallets, exchanges, DeFi protocols, and oracles like Pyth coordinate early is a healthy sign for the whole space. Stay sharp, stay patient, and keep building with the pack.

Not financial advice. Do your own research.

## Sources

- Base, [Introducing the Base Post-Quantum Working Group](https://www.base.org/blog/post-quantum-working-group)
- @base on X, [33 founding members announcement](https://x.com/base/status/2133623775396860330)
- @base on X, [Q1 2027 and H1 2027 target timeline](https://x.com/base/status/2133623778189996054)
- @PythNetwork on X, [Pyth joining Base's Post-Quantum Working Group](https://x.com/PythNetwork/status/2133848669166190716)
- @brian_armstrong on X, [Coinbase CEO on quantum timeline and urgency](https://x.com/brian_armstrong/status/2135640727719739420)
- @WuBlockchain on X, [Anthropic cryptography research repository summary](https://x.com/WuBlockchain/status/2135479597752070277)
- Crypto Briefing, [Claude's research notes map post-quantum paths for Bitcoin and Zcash](https://cryptobriefing.com/anthropic-bitcoin-quantum-upgrade-risk/)
