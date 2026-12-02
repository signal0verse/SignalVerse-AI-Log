# 2026-12-02 — Limitless daily and weekly settlement audit

Read-only review on 2026-12-02, Kuala Lumpur time. The active production release and the checked GitHub default branch both reported `385a9569d8cb8acf1530a4b7399dba0326c7cea8`. The application service was active. The shipped Limitless panel is a read-only assessment. The review checked whether its markets can support per-account scheduled Demo positions under the existing Polymarket evaluation policy.

## Daily settlement evidence

The sampled daily BTC and ETH Up/Down contracts specify the 60-second Chainlink TWAP for BTC/USD and ETH/USD at noon New York time on successive dates. Up wins when the closing value is greater than or equal to the opening value. These records are Polymarket mirrors according to their Limitless metadata. Their price rule references Chainlink and the Limitless payout was independently checked on Base. [Limitless resolution mechanics](https://docs.limitless.exchange/user-guide/market-resolution.md) · [Chainlink TWAP documentation](https://docs.chain.link/data-streams/concepts/twap-streams).

| Settled sample | Opening and closing prices in venue metadata | Limitless result | Base CTF payout |
| --- | --- | --- | --- |
| [BTC daily](https://api.limitless.exchange/markets/btc-up-or-down-daily-p-1795529132761) | $59,370.47176294 → $58,506.22037031 | Resolved, Down, index 1 | [0, 1] |
| [ETH daily](https://api.limitless.exchange/markets/eth-up-or-down-daily-p-1795529142461) | $1,666.75356675 → $1,643.22797844 | Resolved, Down, index 1 | [0, 1] |

Both windows ran from 2026-11-24 17:00 UTC to 2026-11-25 17:00 UTC. Read-only calls to the [official Limitless conditional-token contract](https://docs.limitless.exchange/user-guide/smart-contracts) on Base (chain ID 8453) used finalized block 65,031,370. Both conditions had two slots and denominator 1. BTC condition ID was `0x0cf56d3985eac40763f5d18908086a7bdd644677f66804945e845d7a3ee3afe4`. ETH condition ID was `0x89d6b4dfcd109c07d632afd20c8dff5f9cc6fd8959c74648974f40d7a74fdd43`. The sampled active SOL daily condition had denominator 0 and zero numerators at that block. The sampled settled BTC 5-minute condition returned [1, 0] and agreed with the venue's Up result.

Two attempts to obtain the historical BTC closing report for 2026-11-26 01:00 MYT in the [Chainlink public Settlement Verifier](https://data.chain.link/streams/btc-usd-twap-60s-streams) returned a JSON parsing error. Independent signed Chainlink report verification remains open. The sample's venue settlement and finalized Base payout agree. The Limitless [oracle candle endpoint](https://docs.limitless.exchange/api-reference/markets/oracle-candles) returned recent one-minute Chainlink-labelled candles for the tracked daily contracts. The historical BTC minute candle values at the settlement boundary differed from the values in the venue settlement metadata. The public verifier also documents a minimum 15-minute delay. These observations do not establish a fresh, independently verified TWAP input for the existing model's two-minute maximum input age. [Settlement Verifier reference](https://docs.chain.link/data-streams/reference/data-streams-api/settlement-verifier).

## Weekly settlement evidence

The weekly crypto groups examined specify the high or low of closed Binance BTCUSDT or ETHUSDT one-minute candles named in the market rules. The current sampled BTC and ETH groups cover November 30 through December 6 and follow Polymarket results. The sampled weekly rules show Binance as the price reference. The recurring Up/Down timeline did not provide a Chainlink weekly series for the four sampled assets. [Current BTC weekly contract](https://api.limitless.exchange/markets/74000-1796015130760) · [Current ETH weekly group](https://limitless.exchange/markets/what-price-will-ethereum-hit-november-30-december-6-2026-1796015225522?team=1300-1796015225530).

For the [historical November 23–29 BTC weekly group](https://limitless.exchange/markets/what-price-will-bitcoin-hit-november-23-29-2026), the [Binance Spot market-data endpoint](https://developers.binance.com/en/docs/products/spot/rest-api) returned all 10,080 one-minute BTCUSDT candles for the rule window from 2026-11-23 05:00 UTC inclusive to 2026-11-30 05:00 UTC exclusive. The highest candle high was $64,603.12 and the lowest low was $57,300.38. All four checked outcomes agreed with the Limitless result and the same pinned Base block.

| Threshold | Reproduced result | Base CTF payout |
| --- | --- | --- |
| Upward touch $64,000 | Yes | [1, 0] |
| Upward touch $66,000 | No | [0, 1] |
| Downward touch $58,000 | Yes | [1, 0] |
| Downward touch $56,000 | No | [0, 1] |

The old child contracts' API expiration extended beyond the observation window in the rules. The authoring rules define the candle boundaries used in this audit. The current Limitless preview matches symbol-prefixed slugs and recognizes weekly cadence from the weekly slug pattern. The sampled groups have a question-title parent and numeric child slugs, which explains why the preview displayed zero weekly in the catalog sample. The sampled active groups span two months. Under the current strategy, cross-month weekly touch contracts are Shadow-only. The downward-touch cases were useful for verifying outcomes and remain outside the existing scheduled Demo template.

## Scheduled Demo and release status

- The same Polymarket scheduled-evaluation policy requires 24 to less than 72 hours remaining for daily entry and 72 to 168 hours for weekly entry. The current Limitless daily Up/Down rounds span 24 hours, and once trading is open they have under 24 hours remaining. The current sampled weekly contracts are cross-month and outside the existing entry template.
- The shipped Limitless adapter reports `VENUE_RULE_UNVALIDATED` for the v2 price-model path. Admission also needs verified prospective price evidence. The final payout audit does not establish an eligible live model input. Neither sampled venue catalog nor historical settlements supplied a prospective position under the existing policy.
- There was no source change, product test run, candidate commit, CI dispatch, deployment, database migration, or account update. The audit created no Demo position and made no manual production write. No historical observation was scored. The deployed SHA above is the existing release.
- Read-only production checks returned HTTP 501 for the Real execution route and a false Real flag. The read-only check found zero Prediction autonomous-learning runs in the preceding 24 hours and no active Prediction learning job. Real trading, wallet signing, and automatic learning were left untouched. No orders or funds were moved.
- These are settlement samples. Statistical validation remains incomplete.
