# Findings

Short results of the backtests and statistics, one section per topic. Newest information on top of each section.
Small samples are marked; treat them as tendencies, not rules.

---

## Sequential 9/13

**Test assets:** BTC (Bitstamp BTCUSD, 2016 – Dec 2026) and ETH (Binance ETHUSDT, Aug 2017 – Dec 2026), daily / 3D / weekly and 4h / 2h / 1h · **Tool:** `run_stats.py sequential` ·
**Indicator:** FL Sequential 9/13 Exhaustion · **Date:** 2026-12-21

Turns used: swing low / high = lowest low / highest high of ±28 days (≈ 4 per year), major = ±91 days (≈ 1 per year).
A signal counts when the turn is within ±7 days of its candle. Lift = hit rate ÷ hit rate of a random candle.

**BTC – works (buy side only):**
- **Perfected 3D buy 9 is the best low signal:** 80 % at swing lows (chance 20 %), 40 % at major lows (chance 5 %);
  30 days later up in 73 % of cases (median +6 %, average day 57 %).
- **Perfected daily buy 9:** 59 % at swing lows (3.3x chance); usually before the low or in the low candle itself
  (all 3 major-low hits: Jan 2022, Jun 2022, Feb 2026 were in the low candle).
- **Plain (not perfected) buy 9 is barely better than chance** (daily 38 %, 3D 20 %) and usually comes 2–3 days
  after the low: a late confirmation at most.
- **Daily buy 13 = early warning:** when it was near a low, always 1–8 days before it, with about −10 % more downside after the signal.
  Near a major low 22–29 % of the time (4.9–6.3x chance); 90 days later up in 67–71 % (median +21 %). Rare: 9 in 11 years.
- **13 followed by a new perfected 9 of the same side (within 3–10 candles) is NOT a stronger signal:** it means the
  trend continues. Daily sell cases: 0 of 7 at a swing high, BTC higher 30 days later in 7 of 7 (median +33 %).
  Buy case May 2022: −40 % more to the June low.
- **Weekly buy 9 came too early** (2 cases, both perfected, 2022): 6–8 days before the low with −24 % more downside.
  Not a reason to go all-in; fits continued DCA.

**BTC – does not work: the sell side.**
- Daily / 3D sell 9 and sell 13 almost never mark major highs (0–11 %); after them BTC mostly kept rising.
  In bull phases they show trend strength, not tops. Perfected sell 9s add nothing (most sell 9s are perfected).
- Only exception: weekly sell 13 (5 cases, 3 at swing highs, caught Apr 2021). Tops without any 13: Dec 2017,
  Nov 2021, Oct 2025.

**Coverage is low:** only 2 of 11 major lows had a daily 13 nearby, about half had a daily 9. Most turns come without
a signal.

**Lower timeframes 4h / 2h / 1h** (BTC Bitstamp 2016 – Dec 2026, `run_stats.py sequential --scale candles --tfs 4h,2h,1h`;
turns and window in candles of each timeframe: swing ±28, major ±91, window ±7 candles):
- **Signals find turns on both sides:** lift at major turns 1.7–3.4x, with large samples (50–360 thirteens, 250–1,200 nines
  per timeframe). Best: **4h sell 13** (2.8x, n=93) and **2h buy 13** (3.4x, n=114).
- **The sell side works intraday** (unlike daily): intraday tops are short-term exhaustion, not cycle tops.
- **Perfected makes no difference below daily** (4h perfected buy 9 1.7x vs all buy 9 2.2x at major lows).
- **13s come before the turn** (2h buy 13 at major lows: 21 before / 1 in / 1 after; 4h sell 13: 10 / 3 / 1).
- **Forward returns ≈ drift** (median ±0–2 %): the turns are small. Exception: 2h buy 13, up after 30–90 candles in
  61–62 % vs 53–54 % average.
- Use: timing for entries / exits in the direction of the higher-timeframe trend, not a standalone signal.

**ETH** (Binance ETHUSDT, Aug 2017 – Dec 2026; ETH is no steadily rising asset: at ~$1,560 it is about at its Jan 2018
high, so both sides get a fair test; same settings as BTC):
- **Perfected buy 9 is again the best low signal, stronger than on BTC:** daily 25 % at major lows (4.7x chance), up
  after 7 days in 72 % (+4.7 %) and after 90 days in 71 % (+19.7 %) vs 51 / 54 % average. 3D: 57 % at major lows (9.5x,
  n=7). Weekly: 40 % (n=5). Plain buy 9s are weaker and come after the low (3D plain: down after 90 days, −26 %).
- **The sell side works on ETH on weekly and daily 9s:** weekly perfected sell 9 at major highs 38 % (6.3x, 3 of 8),
  ETH lower after 7 days in 75 % and median −32 % after 90 days. Daily plain sell 9: 25 % at major highs (5.7x, n=12),
  ETH lower after 90 days in 58 % (median −19 %). Daily perfected sell 9 is weak (1.8x), 3D sell signals don't work.
- **13s don't work on ETH daily / 3D / weekly:** 0 of 11 major lows and 0 of 9 major highs had a 13 nearby
  (daily buy 13 n=6, sell 13 n=9, weekly sell 13: 2 cases, both wrong, ETH +27 % after 30 days).
  Opposite to BTC, where the daily buy 13 was a good early warning.
- **4h / 2h / 1h like BTC:** lift 1.3–2.9x at major turns on both sides (best: 4h buy 13 2.9x, n=54), 13s mostly
  before the turn, forward returns ≈ drift.
- **13 followed by a perfected 9:** too few ETH cases to judge (1–3 per timeframe).

**BTC vs ETH in short:** perfected buy 9 (daily / 3D) works on both. Sell signals only work where the asset is not in a
long uptrend (ETH weekly / daily 9s; BTC only intraday and the rare weekly sell 13). The daily buy 13 worked on BTC, not
on ETH.

**Ten more coins** (2026-12-22; daily data from `history/` – SOL, XRP, LINK, ADA, TAO, SUI, NEAR, TIA, FET, EIGEN – and
Binance futures 30m from Jun 2025 for the 4h / 2h / 1h test; fixed grade rule of `--grades`). Grades D / 3D / W:

| Signal | strong (★) | warning (⚠) | weak |
|---|---|---|---|
| D perfected buy 9 | BTC, ETH, LINK, NEAR, EIGEN | – | – |
| 3D perfected buy 9 | BTC, ETH, XRP, ADA, SUI | NEAR | EIGEN |
| D buy 13 | SOL, LINK, FET | BTC | SUI, EIGEN |
| D plain sell 9 | ETH, XRP, ADA, NEAR | – | LINK, FET |
| D perfected sell 9 | SOL, LINK, TAO, TIA, EIGEN | NEAR | BTC, ADA |
| W perfected sell 9 | ETH, LINK, NEAR | FET | BTC |
| D sell 13 | – | FET | BTC, ETH, SOL, LINK |

- **Most reliable everywhere: perfected buy 9 on D and 3D** – strong on 5 coins each, almost never weak.
- **Daily sell 13 never works** (weak on 4 coins, a warning on FET, strong nowhere).
- **Sell signals work on many altcoins** (daily 9s, weekly perfected sell 9), not on BTC: the BTC finding (no sell side)
  is about BTC's long uptrend, not the indicator.
- **Everything else is coin specific**: use each coin's own grades, not a general rule.
- Data notes: TIA only from 2025-03-09 (the Yahoo series is another token before that); TAO, SUI, EIGEN, TIA have
  2 years of data or less, so many cells have fewer than 4 signals; no intraday data for TIA, FET, EIGEN.

**Monthly update / new coin:** `python3 run_stats.py sequential --symbol BTCUSD --source bitstamp --grades` (same for
`--symbol ETHUSDT` or any other coin) prints the findings of all six timeframes in one compact table, graded by a fixed
rule, plus the grade block for FL Sequential 9/13 Exhaustion (paste over the coin's block in the script).

**At FL Key Levels** (`sequential --at-levels`, tested on BTC Bitstamp 2016–2026 and ETH Binance 2017–2026,
zone = a key level within 0.3 % of the signal's 9-candle extreme, levels known at that time):
- **A 9 / 13 at a key level finds turns better than a 9 / 13 in open space**, measured against any candle in the same
  situation. Intraday (4h / 1h, 20–470 signals per row) the lift in a zone is mostly 1.8–2.7x, in a box (levels of 2+
  groups) up to 3–8x, in open space 1.2–2x. Strongest: perfected buy 9 and buy 13 in a box (BTC 1h buy 13: 4.5x
  major, ETH 4h perfected buy 9: 8.0x major).
- **Raw hit rates are lower in zones**: big turns are new extremes, so they often lie beyond all known levels. A level
  alone (any candle) finds turns less often than open space; the signal lifts it the most.
- Daily / 3D / weekly: too few signals per zone (2–15) for a conclusion. BTC daily perfected sell 9 in a zone: 50 %
  swing hits (n=12) vs 16 % in open space (n=45), the only clear daily difference.
- **All 18 coins** (website run 25 Dec 2026, Binance archive / Bitstamp, 4h and 1h): a 9 / 13 at a key level beats one in
  open space on almost every coin (4h zone 1.9–11x vs open space 1.6–2.6x; 1h zone 1.6–3.3x vs 1.5–2.1x).
- **In the FL Key Levels confluence box** (exact Pine rule: levels within 0.25 daily ATR, an HTF level and 2+ kinds;
  lift vs any candle in a box, median of the coins):
  - **4h sell signals: 3.8x in a box vs 2.0x outside**, better on 13 of 17 coins (worse on XRP, SEI, BONK).
  - 4h buy signals: 2.9x vs 2.05x, better on 10 of 18 coins (worse on LINK, NEAR, AVAX).
  - 1h: hardly a difference (buy 1.95x vs 1.9x, sell 2.35x vs 1.9x); the box matters on 4h, not on 1h.
  - Raw hit rates: any candle in a box finds fewer major turns than one outside (BTC 4h 3.9 % vs 6.2 %), so a box
    alone is no reversal signal; a 9 / 13 inside it is.

## Key Levels boxes as support / resistance

`run_stats.py boxes`, website run 25 Dec 2026, 18 coins, 30m candles. Box = the confluence box of FL Key Levels (Pine
rule, levels known at the start of the day). First touch per day; hold = 1 % bounce from the near edge before a 30m close
0.3 % beyond the far edge, within 24 h; rate = hold / (hold + break).
- **Boxes hold 76–88 % of the time, single levels only 39–47 %** - but most of that is the width of the box: a placebo
  zone of exactly the same width at the same distance from the price, away from every level, holds 62–100 %.
- **Against the placebo the box adds a little**: support 84 % vs 79 % (median of the coins, better by 8+ points on 7 of 18
  coins, worse on 2), resistance 81 % vs 73.5 % (better on 9 of 18, worse on none). Slightly stronger as resistance.
- Box touches end undecided (no 1 % bounce, no break) far more often than placebo touches: price tends to stall in a
  box. Placebo samples are small (29–384 tests per coin and side).
- Takeaway: treat a box as a zone where price slows down, not as a reliable turn by itself; the turn signal is a
  9 / 13 inside it (see Sequential).

## Take-profit rules for a 9 / 13 in a box

`run_stats.py tptest`, website run 25 Dec 2026, 18 coins pooled, no fees. Entry at the close of the signal candle, stop
beyond the box and the signal's 9-candle extreme + 0.1 daily ATR, time stop after 48 candles, stop first when stop and
target fall into one 30m candle. Rules: next level (with / without 1R minimum), 1–3R, 0.5–1.5 daily ATR, 2 / 4 %, half at
the next level + break-even + rest at 1.5 ATR, time stop only.
- **No take-profit rule makes this entry profitable**: 4h sell 13 (129 trades) -0.17 to 0.00 R per trade, 4h perfected
  sell 9 (479) -0.09 to 0.00 R, 1h sell 13 (849) +0.01 to +0.07 R (positive on 10–12 of 18 coins, but fees of ~0.1 %
  per round trip cost about the same). Buy signals in a box lose with every rule (1h buy 13 -0.11 to -0.18 R).
- The take-profit choice hardly matters (spread 0.1–0.2 R): the problem is the entry and the stop, not the exit.
- Why the high reversal lift does not turn into trades: 13s come early (see BTC: 1–8 days early on daily), so price often
  runs through the box and the stop first and turns afterwards; the turn counts for the lift, the trade is already out.
- Next to test: entry after a confirmation (close back below the box / below the signal candle's low), or a stop wider
  than the box (e.g. + 1 daily ATR), instead of entering at the signal close.
- **Entry variants** (website run 25 Dec 2026, 18 coins pooled, same 12 take-profit rules): close back out of the box
  on the far side within 12 candles, stop order at the signal candle's low / high, stop 1 daily ATR beyond the box.
  - **No entry makes it a clear edge**; every combination stays between about -0.2 and +0.2 R per trade, before fees.
  - The confirmation close lifts the weakest setups to around zero: 4h sell 13 from -0.17…0.00 to -0.07…+0.20 R (89
    trades; best: time stop only +0.20 R), 4h buy 13 to -0.07…+0.06, 1h buy 13 from about -0.15 to about -0.08 R.
    It does not help the 1h sell 13 (+0.01…+0.07 at the signal close, about 0 confirmed) or the perfected sell 9.
  - The wide stop only shrinks everything towards zero R (more risk per trade, same move).
  - 4h perfected buy 9 with 'time stop only' is +0.12…+0.21 R (459–669 trades): holding a long for 8 days mostly picks
    up the up-drift of crypto, not a box effect.
- Takeaway: the 9 / 13 in a box marks where a turn is likely, but none of these mechanical entries extracts money from
  it. Next candidates: an order-flow trigger (trapped longs / shorts from FL Volume CVD) as the entry.
- **Trapped-traders entry** (FL Volume CVD Dashboard rule: 30m swing failure of the last 20 columns, Delta % of the volume
  beyond the level >= 20 % in the breakout direction; delta from 5m candles, the indicator uses 1m; within 12 candles after
  the signal, stop above / below the trap column; website run 25 Dec 2026, 18 coins):
  - **Sell side improves, buy side gets worse.** 1h sell 13: +0.01 to +0.11 R with every take-profit rule (380 trades,
    positive on 10 of 18 coins); 4h perfected sell 9: -0.01 to +0.40 R (320 trades), but the best (+0.40, time stop only)
    wins only 13 % of trades with a -56 R drawdown, i.e. a few big drops carry it; 4h sell 13 mixed (-0.19 to +0.10).
  - Buy signals with trapped sellers: -0.06 to -0.34 R, worse than entering at the signal close.
  - After fees the sell-side gains are small; the trap is the best trigger so far for shorts, not yet a robust edge.

## SFPs at FL Auto Ranges levels (18 coins, website run 26 Dec 2026)

- Ranges from overlapping daily value areas (FL Auto Ranges v2 rule: 2 days outside, at least 4 days). Signal: a 4h / 1h
  candle wicks beyond a range level and opens and closes back inside; entry at its close, stop beyond the wick + 0.1 daily
  ATR, time stop 48 candles, no fees. Control: SFPs of the 20-candle high / low away from range levels.
- **4h short at the range VAH / VAL is the best group:** +0.03 to +0.09 R with every target (6,898 trades, positive on
  12-14 of 18 coins), where the control SFPs are around 0. Range high / low and previous range levels: about 0 to +0.04 R.
- 1h shorts: VAH / VAL +0.00 to +0.06 R, but the plain swing SFPs do as well, so the range adds nothing on 1h.
- Longs lose with every fixed target (-0.01 to -0.07 R); only the time stop is positive, which is the crypto up-drift
  (the control longs show the same).
- The edge is smaller than the fees of ~0.05-0.15 R per trade. The range VAH / VAL is a better place for a short SFP than
  a random swing, but an SFP alone is not enough: it needs a filter (trapped traders, 9 / 13, the range's position).
- **4h short at the range VAH, filters** (one signal per day, entry at the 4h close, stop above the wick + 0.1 ATR):
  - all 3,633 VAH SFPs: +0.03 to +0.13 R depending on the target (positive on 11-16 of 18 coins; best fixed target
    1 daily ATR +0.10)
  - + trapped buyers above the VAH (CVD rule with the VAH as level, 1,547 trades): +0.04 to +0.13 R, about the same
  - + sell 9 / 13 in the last 4 candles (315): -0.02 to +0.08 R, no help alone
  - + both (133 trades): +0.06 to +0.26 R (1 ATR target), the best average but only 8 of 17 coins positive: small sample
  - 30m candle with SFP + trapped buyers at the VAH, entry at its close (3,531): +0.04 to +0.18 R, the best broad
    variant (12-14 of 18 coins, opposite VA +0.15, time stop +0.18)
  - Gross edge 0.1-0.15 R against ~0.05-0.15 R fees: a candidate, not yet a system.
- **Failed breakouts vs retests, FL Auto Ranges v8 rules** (new range starts when price balances again, SFPs only in a
  range with 4+ days, previous range levels only outside the current range; website run 26 Dec 2026, 18 coins):
  - Failed breakout back into the range: works only at the VAH (4h short +0.04 to +0.11 R, 13 of 18 coins; 1h +0.03
    to +0.08). At the range high / low it does not work (-0.07 to +0.03 R), at the VAL as a long neither.
  - Retest that holds outside (RT, momentum) is as good or better: 4h long above the range high +0.09 R at 1R (12/18),
    +0.12 at 3R, +0.40 with the time stop (10/18, a few trends carry it); 4h short below the VAL +0.05 at 1R (15/18);
    retests of the previous range levels +0.13 to +0.22 R (only ~220 trades each).
  - Range extremes: price that leaves the range tends to continue, not to come back. The VAH is the one level where the
    failed breakout pays.
  - With the new start rule the 4h VAH short + trapped buyers lost its edge (+0.04 to +0.08); the 30m trapped entry
    +0.06 to +0.11. All edges stay at about the size of the fees.
- **Update rate of the value area** (website run 27 Dec 2026, 18 coins): VAH / VAL / POC from completed days only (1D,
  as the Pine script) or developing every 4h / 1h (current day included). The results differ by only 0.01-0.04 R in
  every group, without a pattern; on 4h signals 4h and 1h updates are identical. Keep the daily update.
- **SFPs at the AVWAPs of FL Auto Ranges** (current range start, previous range start, previous range extreme), long and
  short, direction filters by AVWAP slope (vs 1 day earlier) and Supertrend (BTC sweep: 3D ATR 21 / F 3 up, W ATR 10 / F 5
  down, used for all coins):
  - no filter: about 0 R with fixed targets (-0.02 to +0.03); with the trend (slope or Supertrend): 0 to -0.04 R
  - against the AVWAP slope is the best: 4h current range AVWAP +0.08 to +0.11 R (2,728 trades, 14-16 of 18 coins),
    previous range start +0.02 to +0.10; on 1h only +0.02 to +0.04
  - Supertrend direction makes no difference (-0.04 to +0.09, mixed)
  - the time-stop column is positive everywhere (+0.13 to +0.41), also without a filter: crypto drift plus wide
    swings, not an AVWAP effect
  - Inside a range the AVWAP works as a mean-reversion level: an SFP against its slope pays a little, one with it
    does not. Still about the size of the fees.
- **AVWAP setups A / B / C** (= Test trades of FL Auto Ranges v9; website run 27 Dec 2026, 18 coins, 4h):
  - A, range AVWAP against its slope: +0.07 to +0.11 R with every target (2,658 trades, 11-15 of 18 coins), best
    the opposite VA edge +0.11; on 1h +0.02 to +0.05
  - B, previous range extreme AVWAP with the range order (resistance in a downtrend, support in an uptrend):
    -0.03 to +0.02 R (2,669 trades, 5-10 of 18 coins); the idea does not hold as a mechanical rule
  - C, AVWAP from the range extreme in the leading direction, reversal side: -0.03 to +0.02 R (5,413 trades)
  - the time stop stays positive everywhere (drift). A remains the only AVWAP setup with a small edge, below or at
    the fees. Next: compare the test trades on the chart with the manual take-profit.
- **Stop buffer 0.1 / 0.25 / 0.5 / 0.8 / 1.0 daily ATR beyond the SFP wick** (website run 27 Dec 2026, 18 coins, R
  measured with the actual stop):
  - a wider stop does not raise the average R: setup A falls from +0.11 (0.1 ATR, opposite VA) to +0.02-0.04 (0.5-1.0);
    B stays at 0 to +0.06, C at -0.03 to +0.03 for every stop (C, 0.8 ATR, opposite VA: -0.01, 5 of 18 coins)
  - 4h failed breakout at the VAH: +0.04 to +0.11 with 0.1-0.25 ATR, about 0 with 0.8-1.0
  - exception: the failed breakout at the range high / low turns from about -0.04 (0.1 ATR) to +0.04 to +0.07 with
    0.25-0.8 ATR (sweeps beyond the extreme need room)
  - more room means more winners but smaller R per winner; the net effect is about zero. The tight stop is the
    better default for the AVWAP and VAH setups.
- **First retest of the current range value area from outside** (run_stats.py retest, website run 27 Dec 2026, 18
  coins; entry at the retest candle close, stop beyond its wick + 0.1 daily ATR, trades up to 30 days, no fees):
  - the first edge in the range tests that is clearly larger than the fees, and it grows with trend-sized exits
  - 4h with the range order (1,993 trades): +0.06 (2R) / +0.25 (10R) / +0.46 (4h close back in value) / +0.51 R
    (daily close back in value), positive on 12-14 of 18 coins
  - + Supertrend (BTC sweep settings, 971 trades): +0.29 (10R) / +0.62 / +0.72 R (back in value 4h / 1D), 13-14 of 18
  - 1h with the range order + Supertrend (1,944 trades): +0.31 (10R) / +1.07 / +1.20 R (back in value 4h / 1D)
  - CVD divergence works as a warning: with divergence -0.08 to +0.31 R (199 trades on 4h), without +0.06 to +0.54
  - AVWAP right side changes nothing (almost all retests are on the right side); AVWAP touched: only 44 / 27 trades
  - MFE 4h: median 1.1 R, 35 % reach 2R, 18 % reach 5R, 10 % reach 10R: many small losses, few big trend runs,
    so fixed 2R / 3R targets cut the edge; exits on a close back inside the value area work best
  - fees: with the tight stop 1R is small (about 0.5-1 % of price), so ~0.1 % fees cost ~0.1-0.2 R per trade
- **Acceptance entry and exits at older ranges** (website run 27 Dec 2026, 18 coins, same stop / exits):
  - acceptance = the first 4h / daily candle that opens and closes outside the value area after a close inside;
    about as good as the retest and with more trades: 4h with the range order + Supertrend 1,531 trades, +0.40 (10R) /
    +0.77 / +0.81 R (back in value 4h / 1D); daily candle 715 trades, +0.56 / +0.62 / +0.66 R, 11-13 of 18 coins
  - exit at the next old VA edge (older ranges, at least 0.5R away): weaker, +0.28 to +0.43 R (4h, range order)
  - exit at the next old AVWAP: about like 'back in value' (+0.45 to +0.71 R); the previous range AVWAP is rarely in
    front of the trade, so that column mostly equals 'back in value 1D'
  - CVD divergence is a warning only for the retest; for the acceptance entry divergence trades did as well or better
  - conclusion: let the trend run; old levels as targets cut the edge. Correction: 'back in value' only stops failed
    breakouts (its exit is below the entry), the profits of that column come from the 30-day time cap
- **Trend exits that take the profit at a market level** (website run 27 Dec 2026, 18 coins):
  - Range trail (exit at the first 4h / daily candle that opens and closes beyond the opposite value edge of the newest
    range in the trend direction): acceptance 4h, range order + Supertrend: +0.71 R (4h) / +0.70 R (1D), 13 of 18
    coins; retest 4h: +0.60 / +0.68; acceptance 1D: +0.65 / +0.57
  - the time cap matters little: range trail 1D with a 10 / 30 / 60 day cap: +0.61 / +0.70 / +0.68 (acceptance 4h)
  - Supertrend flip +0.82 and a 4h close beyond the entry range AVWAP +0.71 are about as good
  - so the edge does not depend on an arbitrary holding time; the range trail is the exit that matches the picture of a
    trend that moves from range to range
- **Countertrend range breakouts and Supertrend exits** (website run 27 Dec 2026, 18 coins):
  - the same retest / acceptance entries against the range order (and against the higher Supertrend) are about
    break-even: acceptance 4h countertrend +0.08 R (next old AVWAP) .. +0.25 R (coin Supertrend 1D 10/3), retest 4h
    -0.15 .. +0.09; with the trend the same entries earn +0.6 .. +0.8 R. BTC countertrend: -0.4 R
  - 40 % at the next old range AVWAP + the rest on the coin's 1D Supertrend: countertrend acceptance 4h +0.15 .. +0.18,
    acceptance 1D +0.29 .. +0.32; with the trend +0.75, so the partial take profit costs a little
  - the 4h Supertrend exits too early (with the trend +0.4 .. +0.57, countertrend about 0); the 1D one is as good as
    the range trail. The three 1D settings (ATR 10/2, 10/3, 21/3) differ by only a few hundredths per coin; 4h vs 1D
    matters much more than the setting
  - conclusion: trade the breakouts with the trend; countertrend breakouts at most to the next old AVWAP, small size
- **Old countertrend ranges as order blocks** (website run 27 Dec 2026, 18 coins): countertrend breakout only when the
  current range is direction changing (its POC steps the other way than the step before) and overlaps the most recent
  older direction-changing range of the same step direction
  - the overlap helps: acceptance 4h +0.39 R (next old AVWAP) vs +0.08 for all countertrend breakouts, retest 1h +0.59
    vs +0.10; positive on about half to 13 of 18 coins only
  - a 1D Supertrend flip between the two ranges changes little (acceptance 4h +0.42, retest 4h weaker); a 3D flip
    makes it worse (+0.18 / -0.22)
- **Direct trades at old countertrend ranges** (order blocks: a range that stepped down after an up step = support,
  longs; mirrored = resistance, shorts; first reaction candle per VAH / POC / VAL after the block ended, block ends on a
  daily close beyond its far side; website run 27 Dec 2026, 18 coins, about 15 trades per coin and level):
  - only the far edge works (VAL of a support block, VAH of a resistance block): 4h trigger +0.39 R (next old AVWAP) /
    +0.45 (1D Supertrend), 10-11 of 18 coins; 1h trigger +1.48 (1D Supertrend / range trail, 13 of 18, small stops)
  - the near edge (first touch) is about 0 or negative, the POC in between
  - big trend exits are needed, fixed 1R-5R targets are about 0
  - a Supertrend flip since the block mostly hurts; the higher trend agreeing helps at the far edge (4h +0.84, 1h +2.24,
    few trades)
- **Overlap options for the countertrend breakouts** (website run 27 Dec 2026, 18 coins):
  - old countertrend range at most 180 days old is the best single option: acceptance 4h +0.51 R (next old AVWAP) /
    +0.61 (1D Supertrend), 10-11 of 18 coins; acceptance 1D +0.37 / +0.45 (11-12 coins); retest 1h +0.80 / +1.01
  - overlap at least 30 % of the smaller range helps a little (acceptance 4h +0.49 / +0.44)
  - value area overlap helps the retests (4h +0.35 / +0.47) but hurts the acceptance entries (4h +0.22 / +0.10)
  - a Supertrend flip between the ranges (nearest or any old range) adds nothing; the 3D flip hurts
  - direct trades at the far edge: the 180-day limit changes little (most blocks are younger anyway)
- **Two range steps in a row / higher high + higher low** (website run 28 Dec 2026, 18 coins, with Supertrend):
  - two POC steps in a row cost about 35 % of the trades and do not improve the average (acceptance 4h +0.73 R vs +0.78
    with one step, 1D Supertrend exit); no need to wait for a second step
  - higher high + higher low (lower high + lower low for shorts) instead of the POC step: slightly better on 4h / 1h
    (acceptance 4h +0.84, Supertrend flip +0.90, retest 1h +1.24), weaker on the 1D acceptance (+0.56 vs +0.67)
- **SMA sides** (long only above, short only below; website run 28 Dec 2026, 18 coins, range order + Supertrend):
  - only about 8-9 % of the trades break a rule, the Supertrend already filters most
  - weekly SMA 50: useful; the trades against it are about 0 R (acceptance 4h -0.08, 1 of 13 coins positive); with
    the rule acceptance 4h +0.86 R (1D Supertrend exit) vs +0.78
  - daily SMA 200: removes some of the best trades (against it acceptance 4h +1.50 R, 1D +3.2 R on 35 trades): early
    trend trades before price is back above the D200; weekly SMA 200 and all three together are slightly worse
- **Trades removed by the weekly SMA 50 rule** (breakdown, website run 28 Dec 2026, range order + Supertrend):
  - mostly longs below the W50 (acceptance 4h: 92 of 132), i.e. rallies inside a bear market; 2023 alone 51 trades,
    nearly all stopped out (-1 R); exception 2019 (BTC, start of the bull market, +3 R)
  - distance matters: removed trades within 5 % of the W50 were good (acceptance 4h +0.99 R, retest 4h +2.5,
    acceptance 1D +1.3), those 5-30 % away lost (-0.5 .. -1.0); price close to the W50 is often just crossing it
  - removed shorts above the W50: mixed, few trades
  - idea: block only when price is more than about 5 % on the wrong side of the W50
- **Weekly SMA 50 with 5 % tolerance** (website run 28 Dec 2026, 18 coins, range order + Supertrend): the best W50 rule
  - kept trades: acceptance 4h +0.86 R (1D Supertrend exit) / +0.91 (Supertrend flip), retest 4h +0.79, retest 1h
    +1.24, acceptance 1D +0.70; equal or better than the strict W50 side on every entry, with more trades
  - the trades more than 5 % on the wrong side lose on every entry (acceptance 4h -0.75 R, 0 of 18 coins positive;
    retests -0.4 .. -0.5)
  - best combination: higher high + higher low + Supertrend + W50 (5 %): acceptance 4h +0.94 / +1.00, retest 1h
    +1.36 / +1.42 (weaker on the 1D acceptance: +0.59)
  - used in FL Auto Ranges v15+ (box colours, trade check, test trade F)
- **BTC vs the other coins** (range order + Supertrend + W50 5 %, 1D Supertrend exit): BTC +3.2 R (acceptance 4h),
  the 17 other coins pooled +0.48 (11 of 17 positive, median coin +0.39); weak: TAO, TIA, NEAR, SUI, AAVE, BONK
- **Coin's own Supertrend as trend filter** (website run 28 Dec 2026, 18 coins, acceptance 4h, same setting both sides):
  - BTC sweep settings (3D 21/3 long, W 10/5 short) +0.86 R remain the best; W 10/5 +0.80, 1D 10/3 +0.73, 3D +0.64
  - faster settings do not fix the weak coins: TIA, AAVE, SUI negative with every setting; TAO, NEAR, BONK change sign
    between settings (noise)
  - own setting picked per coin in the first half, tested in the second half: +0.31 R vs +0.59 with the BTC settings over
    the same period; per-coin picks do not hold up out of sample
- **Early reversal** (website run 28 Dec 2026, 18 coins): entry against the range order (long while the range stepped
  down) whose candle also opens and closes beyond the AVWAP from the previous range's extreme (its high for longs, its
  low for shorts)
  - alone: acceptance 4h +0.49 R (next old AVWAP) / +0.53 (1D Supertrend exit) vs +0.25 / +0.34 for all entries against
    the range order
  - + the coin's 1D Supertrend 10/3 agrees: acceptance 4h +0.74 / +0.67 (558 trades, 12-13 of 18 coins), acceptance 1D
    +0.65 / +0.57, retest 1h +0.51 / +0.40; not driven by BTC (BTC +0.25), works on weak coins too (TIA +0.76, AAVE +1.23)
  - + W50 (5 %) makes it worse (+0.23): reversals start on the wrong side of the W50

**Not tested yet:** other assets, other lookbacks (`--lb`, `--cd-lb`), intraday signal filtered by the HTF trend.

---

## RSI at range starts (website run 33, 29 Dec 2026)

- **BTC weekly RSI 14 at the range start:** ranges that started below 40 cluster in the bottom phases (2018-19,
  Mar 2020, 2022-23, Nov 2025 - 2026), but their range low held for 180 days only 21 % of the time; below 30 there
  are only 2 ranges (data from 2017). A low weekly RSI marks a bottom zone, not the bottom range.
- **Divergence between consecutive ranges** (lower range low with a higher RSI at the start = bullish, higher range
  high with a lower RSI = bearish; weekly RSI 14 / 7 and daily RSI 14): **no edge**. Pooled 18 coins, weekly RSI 14:
  after a bullish divergence the next range stepped up 45 % (227 pairs) vs 48 % without; after a bearish divergence
  it stepped down 48 % (251) vs 45 %. Weekly RSI 7 and daily RSI 14 look the same.
- BTC alone: bullish weekly divergence 60 % up (30) vs 52 %, bearish 33 % down (36) vs 40 %, small and partly the
  wrong way. Per coin the results flip from coin to coin with 5 - 30 pairs each, so it is noise; a shorter RSI does
  not fix the fast-oscillating coins.

## Daily / weekly extreme passed (website run 34, 29 Dec 2026)

- Extreme before the range start: highest high (longs) / lowest low (shorts) of the last 10 / 30 days (D10, D30),
  4 / 12 weeks (W4, W12), or the latest unbroken daily / weekly 2/2 pivot. Acceptance passes it when it opens and
  closes beyond it, a retest when it closes beyond it.
- **Main setup (range order + Supertrend + W50 5 %) + passes D10**, exit ST 1D 10/3, 18 coins pooled:
  retest 4h +0.79 -> **+1.18 R** (615 of 912 trades, 13/18 coins), not passed -0.03;
  retest 1h +1.24 -> **+1.56** (1,188 of 1,834), not passed +0.65;
  acceptance 4h +0.86 -> **+1.09** (997 of 1,453), not passed +0.35.
- D30 is about the same as D10. The pivots and W12 give the highest averages (W pivot retest 1h +2.15) but with a
  third of the trades and fewer positive coins (8-9/18): less robust. W4 adds the least.
- With the 2R exit the gain is small (+0.1 to +0.17 vs +0.07 to +0.11): the extreme filter mainly helps the
  runners, the trades that pass the old extreme trend further.

## Range statistics by session (website run 35, 30 Dec 2026)

- Sessions: Asia 00-07 UTC, London 07 UTC - NY open, NY first hour 9:30-10:30 New York time, NY rest 10:30-16:00
  (Mon - Fri, with US daylight saving), Late NY close - 24 UTC. Signals counted in the session of the 30m candle with
  the wick extreme (acceptance: the close). 18 coins pooled.
- **Daily high / low:** against the random-walk share (arcsine law, first / last hours get most extremes by chance) the
  **NY first hour makes 1.9x its share of daily highs and lows** (3.7 % vs 1.9 % expected, z +35), NY rest 1.28x,
  London 1.00, Asia 1.03, Late 0.80. The turn at the NY open is real (part of it is higher NY volatility).
- **Range level touches:** price turns 0.5 ATR away about equally often in every session (VAH / VAL ~35 %,
  high / low ~40 %): the NY open does not make range levels hold better.
- **SFPs at VAH / VAL (4h, opposite VA exit):** no clear session effect (best: 4h long in NY rest +0.20 R, t 2.0).
- **Retest 1h, main setup, exit ST 1D 10/3:** wick in the **NY first hour -0.53 R** (107 trades, t -5.7) against
  Asia +1.83, London +1.55, NY rest +0.89, Late +0.83. With 2R exit flat (+0.01): the runners fail, the retest at
  the NY open is often the start of the reversal. Retest 4h shows no such effect (42 trades in that hour).
  Acceptance 4h is best when it closes in NY rest (+1.15 R).
- Candidate rule: skip 1h retests made in the first NY hour (or wait for one after 10:30 New York time).

## Volume order blocks (website run 36, 30 Dec 2026)

- Block = 4h reversal candle: 4h swing pivot 2/2, or the extreme of a direction-changing range. Volume spike = at
  least 3x the median of the 20 4h candles before. Limit at the near edge on every touch (re-armed by a 4h close
  outside), stop beyond the candle + 0.1 ATR, block ends on a 4h close through it. 18 coins pooled, no fees.
- **The volume spike adds nothing.** 4h pivot longs, first touch: with spike +0.04 / +0.08 / +0.40 R (1R / 2R /
  ST 1D, 1,848 trades), without spike -0.03 / -0.03 / **+0.55** (21,269). Shorts about 0 either way; later touches
  with spike are negative for shorts (-0.10 at 1R).
- **At direction-changing ranges the spike is clearly worse:** longs first touch with spike -0.32 to -0.40 R
  (102 trades, 1-4 of 17 coins positive), without spike +0.56 at the ST 1D exit (167). Shorts at these blocks
  lose everywhere (-0.2 to -0.7).
- The positive ST 1D results of the long blocks are mostly the long drift of crypto (any long held with a trend
  exit gains), not the block. Short targets (1R / 2R) are about 0: no reaction edge at the zone.
- Reading: a volume spike at the turn is often a climax that gets revisited and broken, not a level that holds.

## TAO with 8h ranges (website run 37, 30 Dec 2026)

**Test asset:** TAO (Binance), ranges from 8h profiles instead of daily, SFP / retest / acceptance still on 1h and 4h ·
**Tool:** range_retest.py --range-hours 8 · **Page:** retest, tab "TAO 8h ranges" · **Date:** 2026-12-30

- About three times as many signals (retest 4h 74 → 212, retest 1h 151 → 411, acceptance 4h 100 → 354).
- **All signals:** daily ranges lose with the Supertrend exits (−0.27 to −0.38 R); 8h ranges are about break-even
  (retest 1h +0.28 R with ST 1D 10/3). 2R exits stay near zero either way.
- **Trend setup (range order + ST + W50) stays negative** on 8h ranges (−0.42 to −0.59 R with ST exits). TAO stays
  skipped for trend breakouts.
- **Early reversal + coin ST 1D 10/3:** retest 4h +1.65 R (15 trades), retest 1h +1.37 R (28), acceptance 4h +0.24 R
  (32) with the ST 1D 10/3 exit; on daily ranges the same filter lost −1.00 R (6–13 trades).
- Small samples and overlapping trades (1h and 4h retests of the same range). A candidate for the early-reversal list,
  not proven. Not tested on other coins.
## TAO, SUI, AVAX with 4h and 8h ranges (website run 38, 31 Dec 2026)

**Test asset:** the three coins of the old skip list, ranges from 4h / 8h profiles, entries unchanged ·
**Page:** retest, tabs "8h ranges" / "4h ranges" · **Exit:** ST 1D 10/3 · **Date:** 2026-12-31

| Coin, ranges | Trend R4h / R1h / A4h | Early reversal R4h / R1h / A4h |
|---|---|---|
| TAO daily | −0.43 / −0.20 / −0.30 | −1.00 / −1.00 / −1.00 (6–13 trades) |
| TAO 4h | −0.38 / −0.37 / −0.74 | −0.73 / −0.76 / +0.08 |
| TAO 8h | −0.44 / −0.42 / −0.59 | **+1.65 / +1.37 / +0.24** (15 / 28 / 32) |
| SUI daily | −0.09 / −0.43 / −0.61 | −0.00 / +1.01 / −0.23 |
| SUI 4h | +0.38 / −0.02 / +0.01 | −1.00 / −1.00 / −1.00 |
| SUI 8h | +0.21 / +0.67 / −0.13 | −0.70 / −0.80 / −0.74 |
| AVAX daily | −0.60 / −0.41 / +0.10 | −1.00 / −0.61 / −0.74 |
| AVAX 4h | −0.28 / −0.07 / +2.55 | +1.61 / +0.29 / +0.66 |
| AVAX 8h | **+0.23 / +0.28 / +3.80** (43 / 89 / 76) | **+1.21 / +0.56 / +0.51** (36 / 66 / 72) |

- **AVAX 8h** is the only variant positive in all six cells. The big acceptance values come from a few long trend
  trades (the 2025–26 decline), so the median trade is much smaller.
- **TAO 8h:** only the early reversal works; the trend setup loses with every range length.
- **SUI:** no clear winner. 8h trend slightly positive, early reversal negative with 4h / 8h ranges.
- 4h ranges are mostly worse than 8h (more ranges, more noise), except AVAX early reversal.
- Many combinations tested (3 coins x 3 range lengths x 2 setups x 3 entries): some positive cells are luck.
  All variants run in the open-trades report "on test".
## Cycle DCA (FL BTC Cycle DCA)

**Test asset:** BTC (Bitstamp BTCUSD daily, 2016 – Dec 2026) and ETH (Binance ETHUSDT from 2017) · **Tool:**
`run_stats.py dca` · **Strategy:** FL BTC Cycle DCA v4 · **Date:** 2026-12-21

- Rules: weekly DCA in the bear-market buy zone (expected drawdown learned only from finished cycles), all-in when the
  3D Supertrend turns up, sell in the top window after the halving, short 1x with idle cash while 3D + weekly
  Supertrend are down.
- **BTC:** from Feb 2018 74x (max DD −63 %), from 2023 7.1x (−28 %); buy & hold 4.6x / 2.8x.
- **Drawdown −63 %** comes from holding through 2019–2020 incl. COVID; no tested rule removes it.
- **ETH must use the BTC cycle:** with its own cycles it treats the May 2021 crash as a bear market and fails
  (0.3–0.6x since 2023). On the BTC cycle: 44.9x from 2018 (DD −90 % in the 2018 cycle), 2.8x from 2023 (B&H 1.3x).
  Most of the ETH gain comes from the daily short. It missed the Aug 2025 ETH top (sold Jun 2025 at $2,228).

## Risk regime (FL Risk Matrix) in the Cycle DCA

**Test asset:** BTC and ETH as above · **Score:** Gold/Silver below, BTC/Gold and Copper/Gold above their 20-week
average, 0–3 of 3 · **Date:** 2026-12-21

- **BTC: all three rules help**, together 74x → 91x (from 2018) and 7.1x → 9.7x (from 2023), same max drawdown:
  a) slower DCA in risk-off, b) all-in at full risk-on (3/3), c) short only in risk-off.
- Few decisions drive it (all-in at $19,576 in Oct 2022, earlier short exit in 2026): a filter, not a proven edge.
- **ETH: only rule b helps** (2.5x → 2.8x from 2023). Rule c halves the result (44.9x → 23.2x): ETH falls hard while
  the macro ratios still look fine. Rule a does nothing.
- BTC bottoms came during risk-off, so use the score for the pace, not as a hard buy filter.
- Yahoo futures reproduce the TradingView score in most weeks, sometimes one week later.

## Supertrend (FL Supertrend vs Structure Backtest)

**Test asset:** BTC and ETH, 2017 / 2020 – Dec 2026 · **Tool:** `run_stats.py supertrend --sweep` · **Date:** Dec 2026

- **BTC best:** 3D ATR ~21 / factor 3 long; own short on weekly 10/5 (+57 %/yr, −40 % DD since 2017; with short
  +70 %/−49 %, only 4 shorts).
- **ETH best:** 3D 15/1.5 long + daily 10/1.5 short (+89 %/yr, −56 %); long and short need different settings.
- Simple take-profit and RSI take-profit hurt in the long run. Taking 50 % at +50 % costs almost nothing on BTC.
  A stop at the Supertrend line avoids liquidations but is expensive.

## Leverage

**Test asset:** BTC and ETH with the Supertrend setups above, fixed size per trade · **Date:** Dec 2026

- BTC 3D setups were never liquidated, even at 10x. ETH was liquidated at 5x on 10 Oct 2025 (the daily close itself
  fell −12 %, so cutting the wick does not help).
- Suggested maximum: BTC ≤ 2x, ETH ≤ 1.5–2x.
