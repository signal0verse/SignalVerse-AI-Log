# Native SignalVerse Analysis scenarios and live quote

## Public chart

The native Telegram Analysis chart shows seven illustrative future candle
steps across three selectable paths. The latest supported daily engine
report supplies the levels and the current closed exchange candle supplies
the time anchor. Percentages use Latin digits and describe nonoverlapping
historical windows with comparable engine inputs. The interface identifies
the most and least frequent paths and requires at least 20 qualifying
windows before displaying a percentage. Saved reports keep their own
closed-candle chart.

The asset price and chart overlay use the same selected Binance Spot
trade quote. The quote displays the exchange trade time. A bounded public
recent-trades request can recover a missing stream. Foreign-symbol,
invalid, out-of-order, future and stale trades are rejected. The UI stops
labeling a trade live after 45 seconds.

## Exact release CI and package

The immutable source is
`2a3fbee3af24a6647259a8a2485c7f7e31db4fe8`. The exact main push completed
all 94 official steps, including the original 75 command groups and 87
fragments, the 84 CI selftests, the original chart and source checks, six
appended scenario and CI regressions, all four compiler comparisons and
the final full audit. The earlier two failed attempts remain in the record.
Their failures covered historical source readers and an exact workflow
assertion. The repair preserved their original tests and gate commands and
added an explicit check for the scoped main CI timeout. The final original
runner cleaned up successfully on the server. The local SSH connection
stalled after the server had finished and was closed separately. The actual
local exit status was preserved. [Official full CI](https://github.com/signal0verse/signalverse-main/actions/runs/46924504065)

The official artifact of 8,286,574 bytes passed independent metadata,
SHA-256, provenance and tree verification. All 2,863 exported files and 69
directories matched the committed contents and modes. The only absent
tracked path is the previously documented source-only compressed handoff
archive. Its existing committed export rule and original bytes were both
verified. The local verifier initially counted the source-only document as a
runtime file. The immutable retained bytes were verified again with the
documented rule. [Official retained artifact](https://github.com/signal0verse/signalverse-main/actions/runs/46984748200/artifacts/15661408202)

## Market checks before release

- The public catalog contained 203 assets. A total of 198 assets mapped to
  197 active Binance Spot USDT pairs and returned current closed daily data.
- The actual native analysis engine and the current scenario implementation
  produced all three paths on 191 assets. The percentage sample was
  sufficient for 170 and insufficient for 21.
- Seven assets had fewer than the 200 closed daily bars needed by the
  existing geometry gate. Five catalog entries had no active matching
  pair at test time.
- The 30-second stream sample recorded 4,849 trades for 117 pairs. Observed
  trade-to-client age was 688 ms median and 713 ms at the 95th percentile.
  A separate recent-trades sample for the other 80 pairs found 29 within
  45 seconds and 51 older. Their most recent trade age varies with liquidity.
- The local browser rendered all seven steps in standard and fullscreen
  views, matched selected and chart prices on BTC and SHIB, fit a 375 px
  viewport, and suppressed the live and future overlays on saved history.

## Deployment and shared update

Production activated the exact version on 03 December 2026 at 07:28:01 Malaysia
time. The release workflow passed all 11 actual steps. The independently
verified artifact was delivered under the one exact-SHA, exact-digest Guard.
The Guard recorded one use and its read-only replay check returned
`AUTHORIZATION_CONSUMED`. All three owned containers and their runner
registrations were absent after their jobs. [Official deployment](https://github.com/signal0verse/signalverse-main/actions/runs/46994342250)

The fresh backup restored 149 relations with matching counts and catalog,
two SQLite integrity checks, six constraint-parser checks, four exact
owner ACL checks and both full-row hash passes for seven relations. The
40-minute observer timed out during hashing. The original isolated unit
continued, completed cleanly, and removed its temporary cluster and
socket. The final backup proof independently verified the original bytes
and checksums. An earlier readiness check detected the previously
documented removal of two obsolete environment keys. The current approved
fingerprint was verified against the completed retirement receipts.

The app and admin health checks passed twice 68.6 seconds apart with
identical PID, start time and restart observations. The deployed tree and
all four shared public assets matched the release. The shared HTML uses
`no-cache` and references versioned immutable assets. Existing native
users receive the same release when reopening the app, under their
existing account permissions. The release preserved the database schema,
22 control fingerprints, 17 job gates and inactive Profit Protection
worker. It did not change Forex or CrossVerse.

## Production chart readback and open issue

The shared public Analysis entry returned two current BTC/USDT quotes.
The numeric price at the top of the page matched the chart quote each
time. An independent Binance Spot aggregate trade readback verified
both exact prices and millisecond trade times. Age on observation was
1,315 ms and 1,037 ms. The full-screen BTC candle plot rendered with a
426 px pane. Price and time used Latin digits.

The post-deployment check found a layout regression in the inline
price-only chart for users without a current analysis report. Its
container measured 28 px and its plot pane 2 px even while displaying
a fresh quote. The release is active, with the inline fallback correction
pending. The public browser session had no saved report. Inside Telegram,
launching the authenticated mini app presented a terms dialog. The
existing report, production scenario display and saved-history readback
still require an opened authenticated session. The scenario and history
behaviors described above were verified in official CI and the local
browser. No production analysis or user credit was used for this check.

