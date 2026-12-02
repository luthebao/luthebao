---
title: "MMStock — A trading terminal for the Vietnamese stock-futures market, native and in the browser"
date: 2026-05-20
tags: [odin, go, wasm, trading]
summary: >-
  A trading terminal for the Vietnamese stock-futures market, written in Odin —
  charts, order-flow indicators and a live feed, as a native desktop app and as
  a WebAssembly web app, backed by a Go actor server.
---

**MMStock** is a trading terminal for the Vietnamese stock-futures market (VN30F1M and friends). It draws candlestick charts with a live price stream, order-flow indicators such as Volume Footprint and CVD, and a full set of drawing tools.

The terminal is written in [Odin](https://odin-lang.org/) on top of [Sokol](https://github.com/floooh/sokol), [Dear ImGui](https://github.com/ocornut/imgui) and [ImPlot](https://github.com/epezent/implot). The same code builds two ways: a native desktop app for macOS and Windows, and a WebAssembly build that renders through WebGL2 in the browser — the whole terminal, not a cut-down version.

[**Open MMStock in your browser →**](https://mmstock-c3q.pages.dev)

<figure>
  <img src="{{ '/assets/img/posts/mmstock/terminal.png' | relative_url }}" alt="MMStock terminal showing two side-by-side chart panels with candlesticks, VPVR volume-by-price overlays, BLT-MACD and BLT-RSI indicator subpanels, and a multi-timeframe table">
  <figcaption>MMStock — two chart panels with VPVR overlays and the BLT-MACD/RSI indicators</figcaption>
</figure>

## Get it

- **Web** — [mmstock-c3q.pages.dev](https://mmstock-c3q.pages.dev). Nothing to install; works on desktop and on a phone.
- **Desktop** — [download page](https://github.com/luthebao/luthebao/releases/tag/mmstock) with macOS and Windows builds, or one line:

**macOS / Linux:**

```sh
curl -fsSL https://github.com/luthebao/luthebao/releases/download/mmstock/install.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://github.com/luthebao/luthebao/releases/download/mmstock/install.ps1 | iex
```

## What it does

- **Charts** — candlestick, line and Heiken Ashi on 1m, 5m, 15m, 30m, 1H, 4H, 8H, 1D, 1W and 1M, in dockable panels. Scrolling back pages in older history sized to the view, so a zoomed-out 1m chart fills in one request rather than in strips. Weekends, holidays and halts are dropped from the time axis instead of leaving gaps.
- **Live stream** — matched orders arrive over a WebSocket and update the forming bar tick by tick.
- **Indicators** — MA, Bollinger Bands, Ichimoku, VWAP, RSI, MACD, Stochastic, ATR, ADX, Zig Zag, VPVR (volume profile), TPO, CVD and CVD divergence, plus my own:
  - **BLT RSI** and **BLT MACD** — Pine Script ports with regular and hidden divergence detection, buy/sell signals and a configurable multi-timeframe table.
  - **BLT Cipher Pro** — WaveTrend, money flow and a double stochastic with signal markers.
  - **BLT CVD** — a cumulative-volume-delta divergence filter.
  - **Volume Footprint** — bid/ask volume per price level inside each bar, with point of control, imbalance cells and stacked-imbalance zones that stay on screen until price breaks them, plus **VFV** (footprint voids).
- **Drawing tools** — horizontal, vertical and trend lines, rays, rectangles, ellipses, arrows, text, brush, parallel channels, Fibonacci retracement / extension / channel / fan / time zones, pitchfork, ruler, long/short position, anchored VWAP and fixed-range volume profile. A floating toolbar for the selected drawing, undo/redo, lock and hide, Shift for a 45° lock, and per-tool saved defaults.
- **Alerts** — a BLT MACD divergence that meets its confirmation count raises an in-app toast and a system notification, once, once per bar close, or on every tick.
- **Replay and lesson mode** — replay the market bar by bar, or let the terminal pick a random point in history, hide what comes next, and ask for an entry, stop and target before animating the rest; a result card shows the P/L and the reward-to-risk reached.
- **Phones and tablets** — below 820 px the layout switches to a compact tier with larger tap targets and an overflow menu. Touch gets its own gesture layer: one finger pans, two fingers zoom each axis independently, a long press opens the context menu, and the price and time scales are widened to finger size.
- **Claude integration (desktop)** — an embedded MCP server lets Claude open charts, read candles, add indicators, place drawings and take screenshots of the live terminal. A Claude Code plugin with matching skills ships alongside it.
- **Accounts and a cloud workspace** — builds with accounts enabled ask for a GitHub or Google sign-in (through Supabase) and keep your charts, indicators and dock layout in the cloud, so they follow you between browsers and devices.

## Architecture

The first version of MMStock was a single binary that talked to the VPS data feed directly and cached bars in a local SQLite file. That design hit three walls: VPS serves matched orders for the current session only, so a footprint could never be rebuilt for a day the app wasn't running; every new data source meant new client code; and a browser can't open raw TCP or TLS sockets at all.

So MMStock is now two parts.

**A Go actor server** is the only thing that talks to the market. Consumer actors ingest the feed — VPS, with DNSE added as a second, independent source — and publish normalised events over NATS JetStream. Processor and store actors build 1-minute candles and footprints and write them, along with the raw trade tape, to ClickHouse, so any past session's footprint and order history can be served on demand. A server actor fans live trades out to every connected client and answers range and symbol-search requests over one WebSocket protocol.

**The Odin client** is server-only and stateless. It never contacts VPS, keeps no candle store, and holds history only in memory for the session. The only things it persists are the user config, the dock layout and the sign-in session, through a small key-value seam: files under `~/.mmstock/` on desktop, `localStorage` (or the cloud workspace) in the browser.

## One codebase, two targets

The web build compiles the same Odin packages with `-target:js_wasm32` into an object file, and emscripten links it with ImGui, ImPlot and Sokol built for wasm. Getting there meant working through the places where a browser differs from a desktop:

- **No blocking.** A WebSocket reply only arrives on a later frame, so every history, footprint and search request has an async variant that delivers its result from the frame loop — exactly once, whether by reply, error, socket close or timeout.
- **No threads.** Background work goes through a small seam that is a thread on desktop and a deferred callback on the web.
- **One heap.** Odin's own wasm allocator grew memory behind emscripten's back, which detached emscripten's views of memory and broke WebGL. Every Odin allocation now goes through emscripten's allocator.
- **Calling conventions matter.** Any Odin procedure handed to C as a callback must use the C convention; native code tolerated the mismatch, but wasm's typed indirect calls trap on it.
- **Throttled tabs.** Browsers slow `requestAnimationFrame` to about once a second in a hidden window, so connection timers are wall-clock deadlines rather than frame counts, and the page forces a reconnect step when the tab becomes visible again.

The web build is deployed to Cloudflare Pages by a GitHub Actions workflow.

## A terminal that heals itself

For a while, a chart opened before the 09:00 open — or left open over the lunch break — would sit silent once trading resumed, with the connection still showing green. The root cause was on the server: the shared NATS consumer used the default five-second inactivity threshold, so any brief stall let NATS delete it, and the error that followed looked like "no messages" rather than a failure. The subject stayed dead until the process restarted.

The server now sets an explicit threshold, runs a watchdog that rebuilds missing consumers, and reports every subscription's last delivery on a health endpoint. The client got its own safety net: it knows the Vietnamese trading calendar, forces a reconnect at each session open and whenever the market is open but no tick has arrived for two minutes, and then merges the missing bars in without touching your zoom, pan or loaded history.

## Why native rendering

Rendering tens of thousands of bars at 60 fps with smooth pan and zoom is straightforward with ImPlot, and indicators are written to do per-frame work proportional to the visible bars only, with full-series results cached and live ticks patching the tail. Building that UI once in Odin and compiling it for both the desktop and the browser costs much less than maintaining a separate web front end.

## Status

MMStock is under active development. The Vietnamese stock-futures market is a specialised audience, so the product is shaped mainly around my own trading workflow, with the aim of making it just as useful to anyone with similar needs.
