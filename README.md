# iPlayBreakers Entry Checklist (Development)

TradingView Pine Script v5 indicator implementing an ICT/Smart Money entry checklist on intraday charts.

## What it tracks

The script gates a long/short setup behind a sequence of conditions and renders a status table plus chart annotations for:

- Liquidity sweep (Asia / London / H1 / HTF / PDH/PDL)
- Breaker block (swing-anchored, with retest + close-through trigger)
- Fair Value Gap (FVG) post-displacement
- Inverse FVG (IFVG)
- Change in State of Delivery (CISD)
- 4H draw on liquidity
- Equal highs / lows
- Risk / reward gating

## Files

- `entry_checklist.pine` — current development version (v3.3.13, Option A latched-gate promotion).

## Usage

Open the file in the TradingView Pine Editor, paste the contents, save, and add to chart. Tested on `CME_MINI:NQ1!` and `CME_MINI:MNQ1!` 1m.
