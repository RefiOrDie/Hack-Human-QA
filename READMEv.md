# 🧪 HumanQA — Verified Human Testing Bounties

> Sybil-resistant QA testing marketplace built on [Alien Protocol](https://alien.org). Every tester is a verified human. No bots. Instant pay.

**🏆 Built at Alien Hack @ Frontier Tower SF**

## What It Does

Developers post paid QA testing bounties. Only Alien ID–verified humans can claim them. Testers complete task checklists and get paid instantly via Alien Wallet.

**Problem:** Fake app reviews, bot-filled beta tests, worthless QA feedback.  
**Solution:** One human = one tester. ZK-proof identity. Instant ALIEN payments.

## Demo

👉 **[Live App](https://YOURUSERNAME.github.io/humanqa)** *(update this link)*

**Demo flow:**
1. Click **Verify →** on the Alien ID bar
2. Watch the ZK-proof verification animation
3. Browse bounties → open the Greptile **Code Review** bounty
4. Check off all 5 tasks → Submit
5. Watch ALIEN payment hit your wallet instantly
6. Check the **How** tab to see full sponsor integration story

## Alien Integration

| Feature | Integration |
|---------|------------|
| **Identity** | Alien ID (ZK-proof verified unique human) |
| **Payments** | Alien Wallet (instant bounty payouts) |
| **Bridge** | Auto-detects `window.__ALIEN_AUTH_TOKEN__` inside Alien app |
| **Fallback** | Demo mode with simulated verification in browser |

### Architecture

```
Inside Alien App     →  Host injects JWT  →  Auto-verified  →  Real auth
Outside (browser)    →  No token          →  Demo mode      →  Simulated flow
```

**Lifecycle:** App sends `app:ready` signal on load ([docs](https://docs.alien.org/react-sdk/lifecycle)) — required for Alien host to reveal the mini app. Uses vanilla JS bridge API (`send('app:ready', {})`) since this is a non-React app.

Production path: backend verifies JWT via `@alien_org/auth-client` JWKS, moves bounty state + wallet server-side.

## Sponsor Integrations

- 👽 **Alien** — Core identity + payments
- 🐙 **GitHub** — Devs link repos, testers file issues directly
- 🔍 **Greptile** — Human + AI code review bounties (3x bug detection)
- ⚡ **Cline** — App was vibe-coded with Cline AI coding agent
- 🔒 **ProxLock** — Alien ID–gated physical access testing at Frontier Tower
- 🏢 **Frontier Tower** — Community-gated bounties for building residents
- 🚀 **ACCELR8** · 🧠 **Kalibr** · 🎪 **Dabl Club** · 🎯 **One Degree Labs** · 🐂 **Red Bull**

## Tech

Single HTML file. No build step. No dependencies. Pure HTML/CSS/JS.

- Accessible (ARIA tabs, keyboard nav, reduced-motion support, focus management)
- XSS-safe (all DOM built with `createElement`/`textContent`)
- Mobile-first responsive design

## Run Locally

```bash
open index.html
```

## License

MIT
