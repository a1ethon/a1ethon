<img src="assets/trading.webp" alt="Illustrated price chart with a stop line held at the exchange" width="100%">

# AGC: event-driven trading infrastructure

Asynchronous intraday execution for Indian equities, from market data to order reconciliation. The system has traded live through a broker API.

**[Event engine](#event-engine)** • **[Market data](#market-data)** • **[Order state machine](#order-state-machine)** • **[Stop-loss tiers](#three-tier-stop-loss)** • **[Recovery](#recovery-and-reconciliation)** • **[Research](#quantitative-research)** • **[Decisions](#design-decisions)**

## Why

A strategy is only as good as its execution. Feeds go silent, orders fill in parts, and processes restart while money is at risk. AGC treats those events as normal conditions to design for.

## Highlights

- **Event-driven core.** Typed pub/sub bus with per-instrument, per-order and broadcast topics.
- **Redundant market data.** Sharded WebSocket feeds with automatic REST failover.
- **Defence in depth.** Three stop-loss tiers, a daily loss circuit breaker and fat-finger validation.
- **Crash-safe.** Position state persists, and an open trade resumes after a restart.
- **Self-healing.** Continuous reconciliation detects orphan positions, ghost orders and silent feed hangs.
- **Hot reload.** Trade configurations are added and removed from PostgreSQL while the engine runs.

## Evolution

| Generation | Architecture |
|---|---|
| **AGC v15** | Concurrent polling engine: one coroutine per trade, PostgreSQL watchlist |
| **AGC v16** | Full pub/sub rewrite: watchers block on queues and never poll |
| **Multi-strategy engine** | Concurrent strategies over one capital pool, with unified order handling |

## Event engine

<img src="assets/trading-system-1.webp" alt="Event engine architecture" width="100%">

Inputs become immutable events carrying monotonic and wall-clock timestamps. Watchers wait on `queue.get()`, so work happens only when something changes.

```python
@dataclass(frozen=True)
class Event:
    type:    EventType      # TICK_UPDATE, ORDER_UPDATE, POSITION_SYNC, SYSTEM_HALT, ...
    ts_mono: float
    ts_wall: float
    payload: dict
    source:  str

class EventBus:
    def publish_tick(self, instrument: str, payload: dict) -> None:
        """Called from feed threads. Hands off safely to the event loop."""
        ev = Event(EventType.TICK_UPDATE, time.monotonic(), time.time(), payload, "ws")
        self._loop.call_soon_threadsafe(self._dispatch_tick, instrument, ev)

    def _dispatch_tick(self, instrument: str, ev: Event) -> None:
        for q in self._tick_topics.get(instrument, []):
            self._put_drop_oldest(q, ev)
```

**Backpressure by semantics.** Tick queues are bounded and drop the oldest entry, because only the latest price matters. Order events travel on their own topics, so a burst of ticks can't displace a fill.

## Market data

| Layer | Role |
|---|---|
| **WebSocket shards** | One OS thread per shard of instruments, which stays within broker subscription limits |
| **REST failover** | Takes over when a cached price goes stale |
| **Order stream** | Pushes fills and status changes in real time, backed by a slower REST poll |

A warm-up gate holds trading until enough instruments have live prices. A health monitor detects feeds that stay connected but stop sending, then forces a reconnect. Market deadlines come from a clock corrected for skew.

## Order state machine

<img src="assets/trading-system-2.webp" alt="Order state machine" width="100%">

Each trade is an isolated finite state machine. Trailing stops follow a ladder of R-multiples computed before entry, so no exit logic is improvised while a position is open.

API calls pass through separate rate-limit buckets for orders, quotes and data, so a burst of quote requests can't delay a cancellation.

## Three-tier stop-loss

| Tier | Location | Behaviour |
|---|---|---|
| **1. Exchange** | Broker and exchange | Resting stop order, active even if the engine is offline |
| **2. Pre-emptive** | Engine | Intercepts just before the trigger and exits under local control |
| **3. Failsafe** | Engine | Emergency immediate-or-cancel exit when price gaps through the stop |

Above these sit an end-of-day square-off, a daily loss limit that halts new orders, margin checks before entry, and a halt on repeated authentication failures.

## Recovery and reconciliation

- **State persistence.** State changes are queued to a dedicated writer, which keeps disk I/O off the trading path.
- **Boot takeover.** On start, saved state is matched with live broker positions, and open trades resume in the correct phase.
- **Orphan detection.** Positions that no watcher owns are found and reported.
- **Ghost order cleanup.** Remaining order legs are cancelled and verified before a trade is marked closed.

<img src="assets/trading-system-3.webp" alt="Crash recovery sequence" width="100%">

## Position sizing

```python
by_risk   = floor(equity * RISK_PER_TRADE / stop_distance)
by_margin = floor((equity * MARGIN_CAP - margin_in_use) / margin_per_share)
quantity  = max(0, min(by_risk, by_margin))
```

Risk is constant per trade and size is derived from it. All strategies draw on one capital pool, with margin tracked in fill order.

## Quantitative research

- **Backtesting.** Multi-timeframe engine with brokerage, statutory charges and slippage modelled on every trade.
- **Validation.** In-sample and out-of-sample splits, look-ahead audits, filter isolation tests and parameter sensitivity sweeps.
- **Parallel search.** Parameter grids distributed across CPU cores with `multiprocessing`.
- **Features.** Market structure, volume profile, volatility percentiles, trend strength and options-derived signals.
- **Modelling.** Calibrated logistic regression with scikit-learn, and statistical testing with SciPy.
- **Metrics.** Sharpe, Calmar, expectancy, profit factor and drawdown.

## Design decisions

| Decision | Reasoning |
|---|---|
| **Pub/sub over polling** | Latency follows the market instead of a timer, and idle trades cost nothing |
| **Drop oldest tick, protect orders** | An old price is worthless, but a lost fill is dangerous |
| **Immutable events** | Safe to share between consumers without copying or locking |
| **Stop at the exchange first** | Protection must outlive the process |
| **Threads for feeds, asyncio for logic** | A blocking client library can't stall the event loop |
| **Exits computed before entry** | Decisions are made before a position creates pressure |

## Stack

| Layer | Technology |
|---|---|
| Runtime | Python, asyncio, aiohttp, threads for blocking feeds |
| Persistence | PostgreSQL with asyncpg, atomic state files, Parquet |
| Research | pandas, NumPy, SciPy, scikit-learn |
| Observability | FastAPI dashboard, structured JSON logs, heartbeats and phone alerts |
| Deployment | Linux, systemd, nginx |
| Tests | 100+ test cases on the live order engine |

<sub>Strategy rules, parameters and performance are proprietary and not published. Nothing here is investment advice.</sub>

**[Back to profile](README.md)**
