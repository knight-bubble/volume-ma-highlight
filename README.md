# Volume + MA Highlight

A cleaner take on the TradingView volume histogram: it plots volume with a selectable moving average and visually separates above-average bars from the rest, so genuine spikes stand out instead of getting lost in the noise. It also lets you handle pre-market, regular, and post-market sessions independently — something the built-in volume tool doesn't do.

Written in **Pine Script v6**.

<!-- Add a screenshot here once you have one, e.g.: -->
<!-- ![Volume + MA Highlight on SPY daily](docs/screenshot.png) -->

## What it does

Bars above the volume MA (by an adjustable multiple) are drawn at full brightness; everything below is dimmed. The result is a histogram where your eye lands on the bars that actually matter. Coloring is green/red by candle direction, with bright and dimmed variants of each.

## Features

- **Five MA types** for the volume average: SMA, EMA, WMA, RMA, and VWMA.
- **Adjustable highlight threshold** — flag everything above average (`1.0×`), or only real spikes (try `1.5–2.0×`).
- **Reset average each session** — builds the average from the current trading day only, so yesterday's volume never drags today's baseline. Intraday only.
- **Extended-hours handling** with three modes:
  - *Include in average* — pre/post bars count toward the MA (default).
  - *Exclude from average* — pre/post bars are still drawn, but the MA is built from regular-hours bars only, so an extended-hours print is measured against a real session baseline.
  - *Hide entirely* — pre/post bars are removed from both the bars and the average.
- **Per-session bar coloring** (optional) — pre-market and post-market bars get their own colors; regular-hours bars stay green/red.
- **Background highlight** (optional) on high-volume bars.
- **Built-in alert** that fires when a bar closes above its MA × threshold.

## Installation

1. Open TradingView and click **Pine Editor** at the bottom of the chart.
2. Copy the contents of [`volume-ma-highlight.pine`](volume-ma-highlight.pine) into the editor.
3. Click **Add to chart**. It appears in its own pane below price.

## How to use

For the session features to do anything, enable **Extended Trading Hours** on your chart (the session toggle in the symbol settings / the "ext" button). Without it, TradingView only feeds regular-session data, so there are no pre/post bars to color or exclude — the toggles simply no-op.

## Settings reference

| Setting | What it does |
| --- | --- |
| MA Type | SMA / EMA / WMA / RMA / VWMA |
| MA Length | Lookback for the volume average |
| Highlight Threshold (× MA) | Multiple of the MA a bar must exceed to count as "high volume" |
| Show MA line | Toggle the MA plot |
| Reset average each session | Restart the average each trading day (intraday only) |
| Extended hours | Include / exclude / hide pre- and post-market bars |
| Color bars by session | Separate colors for pre- and post-market bars |
| Colors | Bright/dimmed up/down, session colors, MA, background |

## Notes & limitations

- The **session reset** and **extended-hours** options apply on **intraday timeframes only**. On daily and higher, each bar is already a full session, so these settings have no effect.
- When session reset or extended-hours filtering is active, **EMA and RMA are computed as a windowed average** restarted/filtered at the session boundary, rather than their usual infinite-tail recursive form. This is intentional — cutting that tail at the boundary is the whole point of those modes. **SMA, WMA, and VWMA are exact in all modes.**

## License

[MIT](LICENSE)
