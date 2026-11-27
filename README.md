# Gongjeong (공정)

A trading agent on HSK Chain that has to **earn** its permission to trade, and loses it when its
forecasts stop being better than chance. Entry for the HSK Chain Horizon Hackathon · Seoul, Track 1
(AI Agent Trading).

Status: contracts and tests are complete. Deployment scripts, the agent and the dashboard are in progress.

## Idea

Most agent vaults limit *how much* an agent may trade. This one also decides *whether* it may trade,
using the statistics a factory uses to qualify and monitor a process:

1. **Forecast.** Each round the agent commits a three-way probability forecast (down / flat / up) for
   the WHSK/USDT pool's time-weighted price one horizon ahead.
2. **Score.** The contract resolves the round from the pool's own TWAP and scores the forecast with
   the multi-category Brier score, next to a baseline that only knows past outcome frequencies.
3. **Qualify.** At fixed sample sizes a one-sided t test on the score differences decides whether the
   agent is better than the baseline. Passing unlocks a small trading tier, then a full one.
4. **Monitor.** After qualification a one-sided CUSUM chart watches the same differences. When it
   crosses its limit the agent is halted and can only reduce exposure until the owner requalifies it.

Everything above runs on-chain in `src/QCVault.sol`; the arithmetic is in `src/libraries/QCStats.sol`.
The agent can never withdraw. The owner always can.

## Layout

| Path | Contents |
| --- | --- |
| `src/QCVault.sol` | Vault, forecast ledger, qualification gates, CUSUM monitor, guarded swaps |
| `src/libraries/QCStats.sol` | Brier score, baseline, square-root-free t test, CUSUM step |
| `src/libraries/TwapLib.sol` | Pool TWAP and quotes |
| `test/` | Foundry tests against real Uniswap V3 bytecode |
| `research/collect.py` | Read-only collector for pool history and reference prices |

## Run the tests

```bash
npm ci
forge test -vv
```

The tests deploy the unmodified Uniswap V3 factory, position manager and SwapRouter02 from their npm
artifacts and reproduce the shape of the mainnet pool (18-decimal WHSK as token0, 6-decimal USDT as
token1, 0.3% fee).

## Caveats

Not audited. Built in a few days for a hackathon. Keep balances small.

## License

GPL-3.0-or-later. Files under `src/libraries/uniswap/` come from Uniswap V3 and keep their own
license headers.
