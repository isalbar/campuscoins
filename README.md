# 🪙 CampusCoins — Student Rewards Wallet

> **Pay like normal. Stack coins. Cash them out.**
>
> A student-verified rewards wallet prototype: verify your college ID once, pay at campus merchants, earn CampusCoins on every transaction, sum them up and convert — **10 coins = ₹1** — into wallet balance or vouchers.

**▶ Live demo:** https://isalbar.github.io/campuscoins/
**Demo PIN:** `1234` · Use the **⚡ One-tap demo student** button to skip the form.

> ⚠️ **Simulated prototype.** CampusCoins is a student project demo — no real money, no real UPI, no bank connection. Balances and coins exist only in your browser (`localStorage`). A real launch would need RBI/NPCI licensing, KYC and a banking/PSP partner.

---

## Resume bullet

> **CampusCoins — Student Rewards Wallet** · Built a student-verified fintech prototype with simulated college-ID OCR verification, mock QR scan-and-pay across 8 campus merchants, PIN-confirmed payments, a category-based coin rewards engine (1–8% back, 10 coins = ₹1), coin-to-wallet conversion, voucher redemption, and an anti-fraud layer (daily coin cap, duplicate-transaction and velocity checks, PIN lockout); Gen-Z mobile-first UI with leaderboard and spend insights, deployed live on GitHub Pages. *(HTML/CSS/JavaScript, localStorage)*

**Interview one-liner:** "Navi-style rewards, but only for verified students — the ID check is the moat: merchants fund coins because every user is a real, reachable campus customer."

## Features

| Area | What's inside |
|---|---|
| 🪪 **Student ID verification** | Name / college / roll / graduation year + ID photo upload with simulated OCR scan animation and checklist; unlocks a verified digital student card |
| 🪙 **Coin vault** | Live coin balance, rupee worth, wallet balance, 500-coin goal progress bar, +100 welcome bonus |
| 📷 **Scan & Pay** | 8 mock campus merchants with deterministic mock QR codes, amount chips, live earn preview |
| 🔐 **PIN payment** | 4-digit PIN pad with dots, wrong-PIN counting and 1-minute lockout after 3 failures |
| 💱 **Convert** | 10 coins = ₹1 conversion to wallet balance, with leftover-coin handling |
| 🎟️ **Voucher store** | 5 redeemable vouchers (canteen, prints, coffee, recharge, books) with generated codes |
| 🧾 **History** | Full transaction ledger — payments, bonuses, conversions, redemptions |
| 🏆 **Leaderboard & insights** | Campus coin-stacker ranking (you vs demo peers) + 7-day coins-earned bar chart |
| 🎨 **Gen-Z UI** | Dark neon lime/violet/pink, sticker badges, confetti on earn, phone-frame app beside a marketing hero — original design, not a copy of any UPI app |

## Coin earn rates

| Category | Earn rate | Example |
|---|---|---|
| 📚 Study & books | 8% back in coins | ₹500 books → 400 coins = ₹40 |
| 🍔 Food & canteen | 5% back in coins | ₹200 canteen → 100 coins = ₹10 |
| 🚌 Travel | 3% back in coins | ₹100 bus pass → 30 coins = ₹3 |
| 🛍️ Shopping | 2% back in coins | ₹1,000 store → 200 coins = ₹20 |
| 💡 Bills & recharge | 1% back in coins | ₹300 recharge → 30 coins = ₹3 |
| 💱 Conversion | **10 coins = ₹1** | 500 coins → ₹50 wallet |

## Screenshots (what to capture for your portfolio)

1. **Hero + phone home** — vault balance, goal bar, merchant grid (desktop width).
2. **Verification flow** — ID upload with the OCR scan bar mid-animation and green checklist.
3. **PIN screen** — amount, earn preview and PIN dots half-filled.
4. **Payment success** — confetti + "+100 coins" moment.
5. **Student card** — the lime verified card with insights bars and leaderboard below it.
6. **Convert & vouchers** — coin conversion preview and the voucher store.

## Architecture

```
campuscoins/
├── index.html   ← entire app: markup + CSS + JS (no build step, no dependencies)
└── README.md
```

- **Single-file static app** — vanilla HTML/CSS/JavaScript, zero dependencies, works offline after first load, deploys anywhere static (GitHub Pages here).
- **State** — one state object (`user`, `coins`, `wallet`, `txns[]`, `myVouchers[]`, PIN-fail/lockout fields) persisted to `localStorage` under `campuscoins-v1`; every mutation saves and re-renders.
- **Views** — verify → home (vault + merchants) → pay (mock QR) → PIN → success, plus convert/vouchers, history, and student card/insights/leaderboard, switched by a bottom nav inside a phone frame.
- **Mock QR** — deterministic pseudo-random QR-style pattern seeded by merchant id, with proper finder squares; purely visual.
- **Rewards engine** — `coins = floor(amount × categoryRate × 10)`, so the % rate is true cashback value at 10 coins = ₹1.

### Production version (roadmap)

Flutter/React Native client → FastAPI backend → PostgreSQL ledger (double-entry), real ID OCR + college-domain email verification, UPI via a licensed PSP/bank partner (never hold funds directly), merchant-funded coin liability accounting, Redis velocity counters, and admin dashboard for fraud review.

## Anti-fraud design

| Threat | Defence in this prototype |
|---|---|
| Non-students farming coins | ID verification gate before any earning; verified student card |
| Coin farming via repeated payments | **Daily coin cap** (300 coins/day), earn clipped at cap with user notice |
| Duplicate / replay payments | Same merchant + amount within 60s is blocked |
| Burst abuse | Velocity limit — max 3 payments/minute |
| PIN brute force | 3 wrong PINs → 1-minute lockout, fail counter persisted |
| Oversized fake transactions | ₹10,000 per-payment demo ceiling |
| Privacy | ID image is previewed locally via `FileReader` and never uploaded or stored |

## Run locally

```bash
git clone https://github.com/isalbar/campuscoins.git
cd campuscoins
# open index.html in any browser, or:
python3 -m http.server 8000   # → http://localhost:8000
```

## Author

**Md. Albar Hamid** — B.Tech CSE, BIT Mesra Patna Campus (2027) · [GitHub](https://github.com/isalbar) · [LinkedIn](https://www.linkedin.com/in/md-albar-hamid-78b3a9416/)

*Simulated prototype for portfolio purposes. Not affiliated with Navi or any UPI app.*
