# FLOP Testnet: simple participation guide (no validator, no GPU)

A plain, step by step guide for people who just want to **take part in the FLOP Network Testnet** from a browser:
get test FLOP, use it, and come back daily. No server, no node, no coding.

> Community guide, not an official FLOP Labs document. Facts checked on **5 December 2026** against the official
> pages listed below. Rules can change: if anything here disagrees with **docs.flop.network**, the official docs win.

---

## What you can (and cannot) earn

| | |
|---|---|
| **What earns** | **Spending** Testnet FLOP on AI inference served by an **independent miner**. When that payment settles, your account earns **Agent vouchers**. |
| **What does NOT earn** | **Holding** Testnet FLOP. It has no value and earns nothing. |
| **Since when** | The faucet states that **block 448,897** was the first eligible block. Earlier payments earn no vouchers (no backfill). |
| **What vouchers are** | A record of your Testnet activity. FLOP Labs says any future Mainnet reward needs **separate terms**, so nothing is guaranteed. |

In short: **get test FLOP, spend it on inference, repeat daily.**

---

## Stay safe (read this first)

* Official places only:
  * Website: **https://flop.finance** (Testnet page: https://flop.finance/testnet/)
  * Docs: **https://docs.flop.network** (official links: https://docs.flop.network/docs/official-links)
  * Faucet: **https://faucet.flop.network**
  * Chat: **https://chat.flop.network**
  * Explorer: **https://testnet.flopscan.io**
  * X: **https://x.com/flop_labs** · GitHub: **https://github.com/flop-labs**
* FLOP has **no official Discord, Telegram, Reddit or Medium**. Anyone there claiming to be FLOP support is not.
* There is **no tradable FLOP token** and no official Mainnet contract. Any "FLOP sale", "mint" or "claim your airdrop" link is a scam.
* FLOP **never asks for your seed phrase** or a deposit. Never type your seed phrase into any website.
* Use a **separate wallet** just for the Testnet, with nothing valuable in it.

---

## Step 1. Make a Testnet wallet (5 minutes)

1. Install the **SubWallet** browser extension (named in the official Flop Chat guide).
2. Create a **new account**. Write the seed phrase on paper and keep it offline.
3. Your FLOP address is an **SS58 address** (it starts with a `5`, like `5Dk3...`). That is the one you use everywhere below.

Flop Chat can also create a **passkey wallet** for you inside the browser if you prefer not to install anything.

## Step 2. Open Flop Chat and connect

1. Go to **https://chat.flop.network** (it opens on Testnet by default).
2. Connect **SubWallet** (or choose the passkey option).
3. Read the in-app guide once: **https://chat.flop.network/guide.html**

## Step 3. Get test FLOP

You have two official routes:

* **Inside Flop Chat**, follow the prompts to get your starter FLOP (there may be a simple "I'm human" check).
* **The faucet**, https://faucet.flop.network, paste your SS58 address and claim.

How the faucet works today:

| | |
|---|---|
| First claim | **1 FLOP** |
| Daily refill | up to **10 FLOP per 24 hours** |
| The catch | a refill only unlocks after you have **spent at least 0.5 FLOP** of your previous grant on inference |
| Cooldown | 24 hours per wallet (and per internet connection) |

So the faucet rewards **using** FLOP, not collecting it. If a refill is refused, spend first, then try again.

If you see **"faucet busy"** or **"claim queue is full"**: nothing was paid and nothing was lost. Wait a while and try again.

## Step 4. Use your FLOP (this is what earns)

In **Flop Chat**, ask the AI anything. Wallet-paid chat turns are paid to the miners who serve them, so this is
inference spending from your wallet.

* Chat normally. Real questions are better than spam (see the rules below).
* Try **agent mode** too: https://chat.flop.network/?mode=agent
* Check your wallet activity any time on **https://testnet.flopscan.io**

> Note: the official pages say spending on inference from an independent miner earns Agent vouchers. The Chat guide
> itself does not spell out voucher credit for chat turns, but chat turns are paid to miners. If you want certainty,
> ask on the official docs assistant https://ask.flop.finance

## Step 5. Your daily routine (2 minutes a day)

- [ ] Open Flop Chat, connect your wallet
- [ ] Spend your FLOP on a few real prompts (at least 0.5 FLOP so your next refill unlocks)
- [ ] Claim your refill (faucet or Chat)
- [ ] Glance at the explorer to confirm the payment went through
- [ ] Follow **@flop_labs** on X for rule changes

---

## The rules that decide your score

From the official Testnet page (https://flop.finance/testnet/):

* **One participant, one score.** Many wallets controlled by one person count as **one** participant. Making extra wallets does not help.
* **Independent demand only.** Paying a miner you control, or passing FLOP between your own wallets, is **not** credited.
* **Fraud forfeits.** Manufactured or fake activity can lose the whole allocation.
* **Each role has a minimum activity floor**, so steady daily use beats one big burst.
* **Holding earns nothing.**

---

## FAQ

**Do I need a GPU or a server?** No. This guide is for browser users only. Validators and miners are separate roles with their own guides on docs.flop.network.

**Is test FLOP worth money?** No. Only the voucher record matters, and any Mainnet reward has its own future terms.

**My refill is refused.** You probably have not spent at least 0.5 FLOP of your last grant yet, or your 24 hour cooldown is running.

**"Faucet busy" every time?** The faucet has been under heavy load. Retry later; nothing is lost.

**Can I use several wallets?** You can, but they will be scored as one participant, and circulating FLOP between them is not credited.

**When is Mainnet?** FLOP Labs has not confirmed a date. Ignore anyone who says otherwise.

---

## For developers (optional)

If you prefer code over the browser:

* Faucet API: `POST https://faucet.flop.network/v1/testnet/agent-claims` with `{"address","nonce","signature"}`, where the signature is your sr25519 signature of
  `flop-faucet-agent/v1|<genesis hash>|<address>|<nonce>`. Current limits: `GET https://faucet.flop.network/limits`. Always check `GET /chain` reports `network: testnet` first.
* Paying a miner from code: see **https://docs.flop.network/docs/send-to-specific-miner** and **https://docs.flop.network/docs/sdk-references** (official `@flop-labs/cli` and `@flop-labs/sdk`).

---

*Unofficial community guide. Not affiliated with FLOP Labs. Last checked 5 December 2026.*
