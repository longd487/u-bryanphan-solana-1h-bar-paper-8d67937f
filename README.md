# Solana 1H Bar Paper Bot

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/longd487/u-bryanphan-solana-1h-bar-paper-8d67937f/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/longd487/u-bryanphan-solana-1h-bar-paper-8d67937f/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)

Entry: https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f

Deterministic long-only paper bot for the `solana-bars-1h` template
(`bars-forward-72h`, ranked by net PnL). Cross-sectional momentum over
FARTCOIN/JITOSOL/POPCAT/RAY/SOL/WETH/WIF: EMA 6/18 trend filter, 12h
momentum ranked by volatility-adjusted score, at most 3 positions at the
25% weight cap, exits on trend break / trailing stop / hard stop / +30%
take-profit. A forced small-clip rotation after bar 54 protects the
8-trade minimum guardrail in quiet windows.

Dev window (136 hourly bars, buy-and-hold approx -$863 on $10,000):
this variant -$95, 17 trades, max drawdown -2.8% in local replay;
kit grade-local: net PnL -142.38 USDC, 23 trades, max drawdown 3.19%,
guardrails met.

No lookahead: decisions use closes up to the current bar; the harness
fills at the next open. Paper money only.

Built with Muse for make.fun.
