# Submission material

Text for the DoraHacks BUIDL page, a script for the demo video, and a Korean pitch for demo day.
Replace the two placeholders once the vault is on mainnet: `<VAULT_ADDRESS>` and `<LIVE_NUMBERS>`.

## BUIDL page (English)

**Name:** Gongjeong (공정)

**Track:** AI Agent Trading

**One line:** A trading agent on HSK Chain that has to earn its permission to trade, and loses it when its forecasts stop beating the baseline.

**The problem**

Agent vaults usually answer one question: how much may the agent trade? Position caps, stop-losses and
slippage limits all bound the damage of a bad trade. None of them asks whether the agent is any good.
An agent with no edge trades inside its limits forever and bleeds fees.

**What Gongjeong does**

It applies the two tools a factory uses on a production process, acceptance testing and control
charts, to a trading agent, and it does so on-chain.

1. Every two hours the agent commits a probability forecast (down, flat, up) for the HSKSwap WHSK/USDT pool.
2. The vault reads the pool's own TWAP at the horizon and scores the forecast with the Brier score, next to a baseline that only knows past outcome frequencies.
3. At two looks, a one-sided t test decides whether the agent beats the baseline. Passing unlocks a 20% trading tier, then the full tier. Before that the agent has a 5% probation allowance.
4. After qualification, a CUSUM chart watches the same scores. When it crosses its limit the agent is halted and can only reduce exposure until the owner requalifies it.

The agent cannot improve its record by choosing what gets scored. It may not trade while a round is
open, the result is read from the oracle at the horizon rather than when someone resolves the round,
and a round left unresolved is booked as a loss. The agent key can never withdraw.

**What we found by testing it on real data**

We collected 45 days of the pool's swaps before deploying and replayed the rules over them.

- Our first design had a hole. Against a baseline that starts with no knowledge, a forecaster with no skill passed the gate 55 to 75% of the time. We fixed it: the baseline starts from historical frequencies and a look waits for enough rounds in which the price moved. No-skill forecasters now pass 0 to 11% of the time.
- On 204 rounds the forecaster had not seen, it failed the first look, earned the full tier at round 67, and was halted by the control chart at round 192. Two no-skill forecasters never qualified.
- The forecaster's edge is small. It may well stay unqualified on mainnet during the hackathon. That is the mechanism working.

**On mainnet**

Vault: `<VAULT_ADDRESS>` on HSK Chain (chain ID 177), trading through HSKSwap's SwapRouter02.
Record so far: `<LIVE_NUMBERS>`. The agent runs from GitHub Actions every 20 minutes and publishes
every forecast with its inputs; the hash of that file is stored on-chain with the forecast.

**How it is built**

- `QCVault.sol`: vault, forecast ledger, qualification gate, CUSUM monitor, guarded swaps. The t test is done without a square root: S > 0 and S²(n−1) ≥ z²(nQ − S²).
- 54 Foundry tests against unmodified Uniswap V3 bytecode, an end-to-end run of the agent on a local chain, and a fork test against the real HSKSwap pool. All run in CI.
- The agent is about 300 lines of standard-library Python plus Foundry's `cast` for signing.
- The dashboard is a static page. Its chat box answers in Korean and English from the published record and turns change requests (size, cooldown, loss limit, round length, pause) into a transaction for the owner's wallet.

**Limits we know about**

- Not audited. Balances are kept small.
- An operator willing to move the pool price with their own money could buy outcomes. At this pool's depth that costs roughly 1 USDT per round, so the deadband must grow with the vault.
- The forecaster uses one reference venue. If that feed fails, the agent recites the baseline and scores zero for the round.

**Links:** repository `https://github.com/hajinmo0725-max/gongjeong-hsk`, dashboard `https://hajinmo0725-max.github.io/gongjeong-hsk/`

## Demo video script (about 2 minutes 30 seconds)

| Time | On screen | Narration |
| --- | --- | --- |
| 0:00 | Title and the one line | "Most agent vaults limit how much an agent can trade. Gongjeong asks whether it should trade at all." |
| 0:15 | Dashboard, live record tiles | "This is the vault on HSK Chain mainnet. Every two hours the agent commits a forecast. The contract scores it against the pool's own price." |
| 0:40 | Explorer: a `submitForecast` and a `resolve` transaction | "Forecast and result are both on-chain. Here is round N: the forecast, the baseline, the outcome, the score." |
| 1:00 | Dashboard, replay chart | "We replayed the same rules on 204 rounds of real history. Our forecaster earned its tier at round 67 and was halted at round 192. Two forecasters with no skill never qualified." |
| 1:30 | Chat box: "왜 거래 못 해?" then "set size to 10 USDT" | "You can ask it why it is not trading, in Korean or English. A change request becomes a transaction that only the owner's wallet can sign." |
| 1:55 | Terminal: `forge test`, then the fork test in GitHub Actions | "54 tests on real Uniswap V3 bytecode, and a fork test against the live HSKSwap pool." |
| 2:15 | README section "What the data said" | "Testing on real data showed our first gate could be passed with no skill. We fixed that before deploying. An agent that has not proven itself does not get to trade size." |

## 데모데이 발표 (한국어, 약 3분)

1. 에이전트 금고는 대부분 에이전트가 얼마나 거래할 수 있는지만 제한합니다. 그런데 실력이 없는 에이전트는 한도 안에서 계속 거래하면서 수수료를 잃습니다. 저희는 에이전트가 거래할 자격이 있는지를 먼저 묻습니다.
2. 방법은 공장에서 공정을 관리하는 방법과 같습니다. 새 공정은 합격 판정을 받아야 가동하고, 가동한 뒤에는 관리도로 감시합니다. Gongjeong은 이 두 가지를 컨트랙트 안에 넣었습니다.
3. 에이전트는 2시간마다 하락, 보합, 상승 확률을 제출합니다. 컨트랙트는 풀의 TWAP으로 결과를 확정하고 Brier 점수로 채점합니다. 비교 대상은 과거 빈도만 아는 기준선입니다.
4. 라운드가 30개 이상 쌓이고 가격이 움직인 라운드가 8개 이상이면 단측 t 검정으로 1차 심사를 합니다. 통과하면 한도의 20%를 쓸 수 있고, 2차 심사를 통과하면 전부 쓸 수 있습니다. 통과한 뒤에는 CUSUM 관리도가 점수를 감시하고, 한계를 넘으면 에이전트를 정지시킵니다.
5. 저희는 배포 전에 풀의 45일 기록으로 이 규칙을 검증했습니다. 그 과정에서 처음 설계의 결함을 찾았습니다. 기준선이 빈 상태에서 시작하면 실력이 없는 예측기도 55~75% 확률로 심사를 통과했습니다. 기준선을 과거 빈도로 채우고 가격이 움직인 라운드 수를 요구하도록 고친 뒤에는 이 비율이 0~11%로 내려갔습니다.
6. 모델이 보지 못한 204라운드에서 저희 예측기는 67라운드에 자격을 얻었고 192라운드에 관리도에 걸려 정지되었습니다. 실력이 없는 비교 예측기 두 개는 끝까지 자격을 얻지 못했습니다.
7. 에이전트가 성적을 조작하는 경로도 막았습니다. 라운드가 열려 있는 동안에는 거래할 수 없고, 결과는 만기 시각의 가격으로 정하며, 확정하지 않고 버린 라운드는 패배로 기록합니다.
8. 지금 메인넷 기록은 `<LIVE_NUMBERS>`입니다. 저희 예측기의 우위는 작아서 대회 기간 안에 자격을 얻지 못할 수도 있습니다. 그것은 이 장치가 의도대로 작동한 결과입니다.
