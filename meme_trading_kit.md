
# Meme Trading Kit — All-in-One (Workflow, Checklists, Guides, Templates)

**Disclaimer:** This is educational information, not financial advice. Trading high-volatility tokens (meme coins) is very risky. Only trade money you can afford to lose. Use this guide to improve safety, not to guarantee profits.

---

## 1) Live token-finding workflow (step-by-step)
1. Set up accounts & tools
   - Wallet (MetaMask / Phantom)
   - DEX access (Uniswap/Sushi for ETH, Raydium/Orca for SOL)
   - Dexscreener, CoinGecko, CoinMarketCap, DEX analytics
   - Block explorer (Etherscan / Solscan)
2. Scan for candidates
   - On Dexscreener: sort by 1h volume or newly listed tokens
   - Look for a sudden volume spike ≥ 2–5x baseline
3. Quick triage (60–90 seconds)
   - Liquidity pool size ≥ $100k (or higher for safety)
   - Check token holders > 200
   - Verify contract on Etherscan/Solscan (source verified)
4. Safety checks (2–3 minutes)
   - TokenSniffer / Rugcheck quick scan
   - Owner/address renounced? Mint function? Can owners swap/withdraw liquidity?
   - Check liquidity lock information
5. Community & orderflow (1–2 minutes)
   - Twitter/Telegram: organic activity? bot spam or real users?
   - Check trades on Dexscreener: is buying pressure consistent?
6. Chart micro-analysis (1–2 minutes)
   - 1-min and 5-min candles: look for green continuation after pullback
   - Volume increasing on up-candles
7. Execute with plan
   - Entry on a pullback or small re-entry
   - Predefine TP & SL
   - Use small position size (1–3% of portfolio)
8. Exit discipline
   - Take partial profits early
   - If liquidity or buyers vanish, exit immediately

---

## 2) Meme coin risk checklist (printable)
- [ ] Verified contract on explorer
- [ ] Liquidity pool size ≥ $100k
- [ ] Liquidity lock verified
- [ ] No mint/burn/pausable/trading lock functions in owner role
- [ ] Ownership renounced or multisig governance
- [ ] TokenSniffer / GoPlus shows no major red flags
- [ ] >= 200 token holders (prefer > 500)
- [ ] Recent meaningful transfers (not all from one wallet)
- [ ] Community active (real messages, frequent posts)
- [ ] Team/account transparency (if present)
- [ ] Market depth adequate for exit (orderbook or pool depth)
- [ ] Slippage tested on small amount

---

## 3) Solana pump.fun safety guide (short)
- Pump.fun tokens are extremely high risk; lots of trading occurs in small liquidity pools and private bots.
- Use Solscan: check SPL token history and token account distribution.
- Check if token is a “wrapped” or memed token that has open mints.
- For Solana quick trades, always:
  - Confirm token mint address from multiple sources
  - Avoid tokens where the same wallet minted most supply
  - Use tiny test buys (<$10) to check buy/sell behavior
- Beware of false "claim" links; never connect wallet to unknown dApps.

---

## 4) Telegram bot setup guide (alerting, not trading)
Goal: Get instant alerts for new tokens / volume spikes.

Tools:
- Telegram account
- A server or free-hosted worker (Railway, Replit)
- Dexscreener API or webhooks, or a scraper for Dexscreener
- Bot basics:
  - Create Bot via BotFather -> get token
  - Build a small script that queries Dexscreener every 10–30s or listens to webhooks
  - Filters: volume increase %, new listing, liquidity threshold
  - When conditions met -> send message to TG channel or DM
Safety tips:
- Rate-limit alerts to avoid noise
- Include checks for Rug indicators before alerting
- Use a private channel for live trading only

---

## 5) Chart pattern cheat sheet (for 1–5 minute scalps)
- **Pullback + Continuation:** Ideal entry — wait for small retrace (10–30%) then enter on green candle with volume.
- **Breakout on high volume:** Enter after confirmed breakout candle closes above resistance on strong volume.
- **False break beware:** If price pumps vertically with massive single buys but no follow-through, expect a quick reversal.
- **VWAPs / EMA (9,21):** Quick EMAs crossing upward in the 1–5m timeframe is supportive.
- **Doji or reversal wick:** Large upper wick after pump = likely immediate reversal. Exit.

---

## 6) Sniper strategy for beginners (safe mode)
- **Do not** front-run gas-heavy sniper bots.
- Pre-approve a **tiny** buy to test slippage (e.g., $10).
- Use limit-style behavior: set a maximum slippage (e.g., 3–7%) depending on liquidity.
- Consider using the DEX interface (not a public sniper bot) or use smaller orders executed manually.
- Use position sizing: 1% of portfolio per trade.
- Automate only alerts — manual execution avoids bot arms race.

---

## 7) Trading log + risk plan (template)
- Date:
- Token:
- Network:
- Entry price:
- Exit price:
- Position size (USD & % portfolio):
- TP %:
- SL %:
- Outcome:
- Notes (why entered, signals observed, community notes)
- Lesson learned

Risk plan:
- Max daily loss: X% of portfolio
- Max per-trade risk: 1–3%
- Max concurrent trades: 2
- Stop trading after 3 consecutive losses (cooldown)

---

## Quick Technical Tools & Links (suggested)
- Dexscreener — top for DEX momentum scans
- Etherscan / Solscan — verify contracts
- TokenSniffer / RugCheck / GoPlus — quick automated checks
- CoinGecko / CoinMarketCap — broader context
- TradingView — quick charting
- Telegram (private channel), Twitter, Discord — community pulse

---

## Final checklist before any minute-scale trade (TL;DR)
1. Quick contract verification (explorer)  
2. Liquidity check (>= $100k)  
3. Basic rug/security checks (TokenSniffer etc.)  
4. Volume/price action on 1–5m charts  
5. Community confirmation & no forced mint/owner issues  
6. Predefine TP/SL and position size (1–3%)

---

If you'd like, I can:
- Turn this into a PDF (or PDF + printable checklist) and provide it for download.
- Build a Telegram alert script template (Python) you can run.
- Create a pre-formatted trading log CSV you can open in Excel.

Reply with which of the above you'd like as a downloadable file: `PDF`, `Markdown`, `CSV log`, or `Telegram script`.
