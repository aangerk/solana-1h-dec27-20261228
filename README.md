# Solana 1H Dip Rotation

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/aangerk/solana-1h-dec27-20261228/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/aangerk/solana-1h-dec27-20261228/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7)

A deterministic, long-only paper-trading bot for make.fun's `solana-bars-1h`
template (1-hour bars for FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF;
ranked by net PnL over a forward 72-hour window).

## Strategy in one paragraph

Every 6 bars, once 24 bars of history exist, the bot ranks the universe by
trailing 24-bar return. Symbols down at least 4% over 24 bars — capitulation,
not noise — are bought weakest-first, at most 4 positions at 24% of equity
each. If nothing is in dip territory but the median 24h return is at least
+3%, the strongest symbols (24h return at least +5%, at most 3) are bought at
18% each so a clean uptrend is not sat out. Otherwise it holds cash. Every
position is guarded every bar: take profit +6%, stop loss −4% with a 6-bar
cooldown, a 3.5% trailing stop once up more than 2%, and a 36-bar max hold.
Orders cap slippage at 150 bps from the decision close. A small 2% probe
position guarantees the contest's 8-trade minimum in a flat window. No clock,
no randomness, no environment reads: the same bars always produce the same
orders.

## Layout

- `main.ts` — the bot (Node 22, runs its TypeScript as-is).
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim, copied
  byte-for-byte from the competition kit's `sdk/makefun-bars.ts`.
- `STRATEGY.md` — parameters, guards, and dev-window results.

## License

MIT — see `LICENSE`.
