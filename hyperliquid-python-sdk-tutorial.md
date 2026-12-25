---
title: "Hyperliquid Python SDK: Market Data and WebSocket Guide"
slug: "hyperliquid-python-sdk-tutorial"
canonical_url: "https://supanode.xyz/blog/hyperliquid-python-sdk-tutorial"
date: "2026-12-19"
description: "Install the Hyperliquid Python SDK, fetch market data, and subscribe to WebSocket updates with a tested, read-only example."
author: "Ilya Sekretarev"
authorImage: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/images/Ilya%20Sekretarev_logo.png"
cover: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/news/HTW%20Hyperliquid%20Python%20SDK.png"
coverAlt: "Hyperliquid Python SDK: Market Data and WebSocket Guide"
tags: ["Hyperliquid","Python","WebSocket","Market Data"]
---

The official Hyperliquid Python SDK provides REST access to market snapshots and WebSocket subscriptions for live mid prices, order books and trades. Fetching a snapshot takes only a few lines of Python. A client that stays up for hours also has to notice when data stops arriving and recover from dropped connections.

SDK 0.24.1 leaves WebSocket reconnection and resubscription to the application. After a disconnect, a fresh snapshot restores the current market state, while trades missed during the interruption may require a separate data source.

We’ll start with a BTC market snapshot and a minimal WebSocket subscription. Then we’ll build a read-only client for allMids, l2Book and trades with a watchdog, reconnect logic and clean shutdown.

## **What you need before you start**

* Python 3.10 or newer.  
* [hyperliquid-python-sdk 0.24.1](https://pypi.org/project/hyperliquid-python-sdk/0.24.1/), the latest release on December 18, 2026\.  
* Outbound HTTPS and WSS access to api.hyperliquid.xyz.  
* The client reads public market data only, so a private key and the Exchange class aren’t needed.

The examples use the BTC perpetual on mainnet. To switch to testnet, replace constants.MAINNET\_API\_URL with constants.TESTNET\_API\_URL. The SDK derives the WebSocket endpoints, wss://api.hyperliquid.xyz/ws and wss://api.hyperliquid-testnet.xyz/ws, from the HTTP base URL.

## **Install the Hyperliquid Python SDK**

```sh
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install "hyperliquid-python-sdk==0.24.1"
python -m pip show hyperliquid-python-sdk websocket-client
```

The package installs websocket-client, requests, msgpack, eth-utils and eth-account as dependencies.

### **Version compatibility note**

* The examples target [SDK 0.24.1](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/releases/tag/0.24.1), released November 25, 2026 at commit 4e43627. The disconnect behavior described below is tied to this release.  
* The package metadata allows Python 3.9. Python 3.9 has reached end of life, though, and [websocket-client 1.9.x](https://pypi.org/project/websocket-client/) requires 3.10, so on 3.9 pip installs an older websocket-client. The listings use 3.9-compatible syntax.  
* Hyperliquid’s docs mark allMids as deprecated in favor of fastAssetCtxs. SDK 0.24.1 has no fastAssetCtxs subscription type and no routing for that channel, so the examples keep allMids.

## **Fetch market data with the Info client**

For REST-only scripts, create Info with skip\_ws=True:

```py
from hyperliquid.info import Info
from hyperliquid.utils import constants

info = Info(constants.MAINNET_API_URL, skip_ws=True, timeout=10)

mids = info.all_mids()             # {"BTC": "<mid>", "ETH": "<mid>", ...}
book = info.l2_snapshot("BTC")     # {"coin": ..., "levels": [bids, asks], "time": ...}

bids, asks = book["levels"]
print("BTC mid:", mids.get("BTC"))
print("book time:", book["time"])
print("best bid:", bids[0]["px"] if bids else None)
print("best ask:", asks[0]["px"] if asks else None)
```

Prices and sizes arrive as strings. Converting them with Decimal keeps them exact.

The REST book returns at most 20 levels per side. The [Info endpoint docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint) also note that allMids falls back to the last trade price when a book is empty, so a midpoint isn’t always a live two-sided quote.

[Creating an Info object](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/0.24.1/hyperliquid/info.py) has two side effects:

* A WebsocketManager thread starts, unless skip\_ws=True is set.  
* Spot and perp metadata are fetched over REST to build the SDK’s name-to-coin map, unless you pass them in.

The metadata requests also count toward the REST rate limit. The [rate-limit page](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits) gives allMids and l2Book a weight of 2\. Most other documented info requests, including the metadata calls, cost 20\. The constructor accepts meta and spot\_meta arguments, and the complete client below fetches metadata once and passes it to every Info instance it creates.

The snapshot from l2\_snapshot() serves as a baseline: it describes the book at `book["time"]`. After a disconnect, the same call replaces a stale book with a current one.

The Exchange client and the overall API structure are covered in our [Hyperliquid API guide](/blog/hyperliquid-api).

## **Subscribe to live market updates**

A WebSocket-enabled Info instance subscribes through info.subscribe(subscription, callback). The callback receives each message as a dict with channel and data keys:

```py
import time

from hyperliquid.info import Info
from hyperliquid.utils import constants


def on_book(message):
    book = message["data"]
    bids, asks = book["levels"]
    best_bid = bids[0]["px"] if bids else None
    best_ask = asks[0]["px"] if asks else None
    print(book["time"], best_bid, best_ask)


info = Info(constants.MAINNET_API_URL)   # starts the SDK's WebSocket thread
try:
    info.subscribe({"type": "l2Book", "coin": "BTC"}, on_book)
    time.sleep(60)
finally:
    info.disconnect_websocket()
```

Either Ctrl+C or the end of the 60-second sleep reaches finally, which closes the socket. At the public feed’s current pace, a minute brings only a handful of books (see Detecting an unhealthy session). This version stops receiving data after a disconnect. The complete client further down handles that case.

An l2Book message has this shape (placeholders shown in place of live values):

```json
{"channel": "l2Book",
 "data": {"coin": "BTC", "time": <unix-ms>,
          "levels": [[{"px": "<bid>", "sz": "<size>", "n": <orders>}, ...],
                     [{"px": "<ask>", "sz": "<size>", "n": <orders>}, ...]]}}
```

The [subscription docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/websocket/subscriptions) define different payloads for the three feeds used here:

| Feed | What data contains | Timing fields | What a fresh message tells you |
| ----- | ----- | ----- | ----- |
| allMids | mids: a map of coin to midpoint string | None in the documented schema | The current midpoint map |
| l2Book | coin, levels (bids, asks; each level has px, sz, n), time | time (ms) | A full current book. The type comment in the docs gives a 0.5 s minimum between pushes; observed intervals are much longer (see Detecting an unhealthy session). |
| trades | A list of trades with coin, side, px, sz, hash, time, tid, users | time and tid per trade | That trades are flowing. The docs give (block\_time, coin, tid) as the globally unique ID. |

None of the three schemas includes a stream sequence number. Timestamps tell you how old the data is, and they can’t show that every message between two points was delivered.

The SDK’s [Trade TypedDict](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/0.24.1/hyperliquid/utils/types.py) omits tid and users and types sz as int. The official schema lists sz as a string and includes tid, so the examples read `t.get("tid")` and treat sizes as strings.

In our mainnet tests, each new trades subscription opened with a batch of 30 recent trades, without an isSnapshot flag. Hyperliquid doesn’t document this batch, so the complete client deduplicates on (time, coin, tid) and does not assume that reconnecting restores the complete trade history.

Five SDK behaviors affect how the application receives messages and handles failures:

* Subscriptions made before the socket opens are queued. WebsocketManager sends them from on\_open, and only on the first open of that manager.  
* Callbacks run synchronously on the SDK’s WebSocket thread. A slow callback delays every message behind it.  
* Exceptions raised inside a callback are caught and logged by websocket-client. Processing of that message stops at the exception, and the message isn’t redelivered. The WebSocket thread keeps running.  
* Subscription acknowledgements are not forwarded to callbacks. The first data message is the first application-visible indication that a channel is active.  
* A trades subscription sends nothing while no trades occur. The SDK’s [basic\_ws.py example](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/0.24.1/examples/basic_ws.py) also notes that some subscriptions produce messages only when the underlying event occurs.  
* For top of book alone, the SDK also supports a bbo subscription. The docs describe it as sent only when the best bid or offer changes on a block.

## **Handle disconnects and check for missed data**

In SDK 0.24.1, reconnecting and checking data are the application’s job. The SDK’s connection loop is websocket-client’s run\_forever(), so that library’s defaults decide what happens when the socket drops:

* [WebsocketManager.run()](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/0.24.1/hyperliquid/websocket_manager.py) calls run\_forever() without a reconnect argument. The module default is RECONNECT \= 0 in both [websocket-client 1.5.1](https://github.com/websocket-client/websocket-client/blob/v1.5.1/websocket/_app.py) and current master. A disconnect therefore tears down the loop, and the manager thread exits.  
* The WebSocketApp registers only the on\_message and on\_open handlers.  
* A separate thread sends `{"method": "ping"}` every 50 seconds. The pong reply is logged at debug level and discarded, and the manager keeps no pong timestamp.  
* Active subscriptions live in a dict inside the manager and are sent over its single connection.  
* After a drop, the old Info object can’t recover. Its ws\_ready flag is still True, so a new subscribe() call tries to send over a closed socket and raises WebSocketConnectionClosedException. Recovery requires closing the old Info instance and creating a new one.

[Hyperliquid’s WebSocket docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/websocket) ask automated clients to handle server-side disconnects and reconnect gracefully, since disconnects can happen without announcement. The same page says missed data appears in the snapshot ack on reconnect and can be queried through the matching info request. For the three feeds here:

* l2Book and allMids: the next message is a full current state.  
* trades: the initial 30-trade batch is the only replay, and it is undocumented.  
* REST: the rate-limit page lists a recentTrades info request, but the Info endpoint page doesn’t document it, and the SDK has no wrapper for it.

### **Detecting an unhealthy session**

The complete client uses these signals:

* The manager thread has exited. info.ws\_manager.is\_alive() returns False. With the SDK’s defaults, this means the connection closed or never opened.  
* l2Book has been silent past a threshold. The type comment in the docs still mentions a 0.5-second minimum between pushes, but the public 20-level book arrives far less often. [Public measurements](https://github.com/michaelshimeles/terminal/pull/34) put the typical BTC gap at roughly 5 to [12 seconds](https://github.com/zadescoxp/order-flow-mcp/issues/6), and in our mainnet tests some gaps came close to 30 seconds. The client therefore treats 60 seconds without a book as a sign of a stalled connection. One example is a half-open TCP path, where the thread is alive and nothing arrives. Silence is still not proof of a broken socket. The threshold is an application policy, and the client responds by rebuilding the session as a precaution.  
* The local queue overflowed. When the consumer falls behind and drops messages inside your process, the in-memory state is incomplete regardless of the socket’s health.  
* The watchdog ignores silence on trades and allMids on purpose. A quiet trade stream is normal market behavior, and the SDK documents no update interval for either feed.

### **What recovery restores**

After a gap, the client marks its state as suspect, closes the old session, opens a new Info instance, resubscribes and pulls a fresh REST baseline. The result differs by feed:

| Question | allMids | l2Book | trades |
| ----- | ----- | ----- | ----- |
| Is the current state restored? | Yes, from the REST baseline and the next message | Yes, the new snapshot replaces the old book | Live trades resume |
| Are events during the gap recovered? | No. Intermediate midpoints are gone. | No. Intermediate book states are gone. | Partly at best: the initial batch holds 30 recent trades |
| How does the client handle it? | Overwrite | Replace if the incoming time is newer | Dedupe by (time, coin, tid) and check whether the first batch reaches back past the gap |

A full record of the outage window is a backfill task with its own data sources. Our [Hyperliquid historical data guide](/blog/hyperliquid-historical-data) covers those options.

## **Complete client with reconnection and recovery**

The complete example combines REST snapshots, three WebSocket subscriptions, a watchdog and session recovery in one read-only client. SDK callbacks only put messages on a queue, and a separate consumer thread processes them.

```py
"""Read-only Hyperliquid market data client.

REST baseline, allMids / l2Book / trades over WebSocket, a watchdog,
reconnect with resubscription, and clean shutdown on Ctrl+C.
Written against hyperliquid-python-sdk==0.24.1; Python 3.10+ recommended.
"""

import logging
import queue
import signal
import threading
import time
from collections import OrderedDict
from typing import Optional

from hyperliquid.api import API
from hyperliquid.info import Info
from hyperliquid.utils import constants

BASE_URL = constants.MAINNET_API_URL
COIN = "BTC"

BOOK_STALE_AFTER_S = 60.0   # l2Book silence that marks the session suspect (our policy)
WATCHDOG_TICK_S = 1.0
BACKOFF_INITIAL_S = 1.0
BACKOFF_MAX_S = 30.0
HTTP_TIMEOUT_S = 10.0
SEEN_TRADES_MAX = 5_000

log = logging.getLogger("hl_market_data")


class MarketDataClient:
    def __init__(self) -> None:
        self.stopping = threading.Event()
        self.events: queue.Queue = queue.Queue(maxsize=10_000)

        # Fetch metadata once and pass it to every Info() so none of them refetches it.
        api = API(BASE_URL, timeout=HTTP_TIMEOUT_S)
        self.meta = api.post("/info", {"type": "meta", "dex": ""})
        self.spot_meta = api.post("/info", {"type": "spotMeta"})
        # REST-only client: no WebSocket thread is started.
        self.rest = Info(BASE_URL, skip_ws=True, meta=self.meta,
                         spot_meta=self.spot_meta, timeout=HTTP_TIMEOUT_S)

        self.ws_info: Optional[Info] = None
        self.generation = 0
        self.session_started = 0.0
        self.last_book_at: Optional[float] = None
        self.dropped = 0
        self.backoff = BACKOFF_INITIAL_S
        self.status = "starting"

        # Owned by the consumer thread.
        self.mid: Optional[str] = None
        self.book: Optional[dict] = None
        self.last_trade_ms: Optional[int] = None
        self.trade_gap_open = False
        self.seen_trades: OrderedDict = OrderedDict()

    # ---- session lifecycle -------------------------------------------------

    def open_session(self) -> None:
        self.generation += 1
        gen = self.generation
        self.dropped = 0
        self.last_book_at = None
        self.session_started = time.monotonic()

        # With meta and spot_meta passed in, this constructor makes no REST calls.
        # It starts the SDK's WebSocket thread immediately.
        info = Info(BASE_URL, meta=self.meta, spot_meta=self.spot_meta, timeout=HTTP_TIMEOUT_S)
        self.ws_info = info

        def callback(message: dict) -> None:
            self.on_ws_message(gen, message)

        # REST rebaseline. This replaces current state; it does not replay
        # anything that happened while the client was disconnected.
        # It is queued before subscribing, so every stream message is processed after it.
        mid = self.rest.all_mids().get(COIN)
        book = self.rest.l2_snapshot(COIN)
        self.enqueue(gen, "baseline", {"mid": mid, "book": book})

        # Subscriptions issued before the socket opens are queued by the SDK
        # and sent from its on_open handler.
        info.subscribe({"type": "allMids"}, callback)
        info.subscribe({"type": "l2Book", "coin": COIN}, callback)
        info.subscribe({"type": "trades", "coin": COIN}, callback)

        log.info("session %d: subscribed, REST baseline queued", gen)

    def close_session(self) -> None:
        info, self.ws_info = self.ws_info, None
        if info is None:
            return
        try:
            info.disconnect_websocket()       # sets stop event, closes socket, joins ping thread
            info.ws_manager.join(timeout=5)   # stop() does not join the manager thread itself
            if info.ws_manager.is_alive():
                log.warning("previous WebSocket thread still running after close")
        except Exception:
            log.exception("error while closing session")

    # ---- SDK callback (runs on the SDK's WebSocket thread) -------------------

    def on_ws_message(self, gen: int, message: dict) -> None:
        if gen != self.generation:
            return
        if message.get("channel") == "l2Book":
            self.last_book_at = time.monotonic()
        self.enqueue(gen, "ws", message)

    def enqueue(self, gen: int, kind: str, payload: dict) -> None:
        try:
            self.events.put_nowait((gen, kind, payload))
        except queue.Full:
            self.dropped += 1

    # ---- watchdog and recovery ---------------------------------------------

    def health_problem(self) -> Optional[str]:
        info = self.ws_info
        if info is None:
            return "no active session"
        if not info.ws_manager.is_alive():
            return "WebSocket thread exited"
        if self.dropped:
            return f"local queue dropped {self.dropped} messages"
        reference = self.last_book_at or self.session_started
        if time.monotonic() - reference > BOOK_STALE_AFTER_S:
            return f"no l2Book message for {BOOK_STALE_AFTER_S:.0f}s"
        return None

    def recover(self, reason: str) -> None:
        log.warning("session %d suspect: %s", self.generation, reason)
        self.status = "suspect"
        if self.last_book_at is not None:
            self.backoff = BACKOFF_INITIAL_S   # the previous session delivered data
        if self.last_trade_ms is not None:
            self.trade_gap_open = True
        self.close_session()

        while not self.stopping.wait(self.backoff):
            self.backoff = min(self.backoff * 2, BACKOFF_MAX_S)
            try:
                self.open_session()
                return
            except Exception as exc:
                log.warning("reconnect failed: %s", exc)
                self.close_session()

    # ---- consumer thread -----------------------------------------------------

    def consume(self) -> None:
        while not self.stopping.is_set():
            try:
                gen, kind, payload = self.events.get(timeout=0.5)
            except queue.Empty:
                continue
            if gen != self.generation:
                continue  # left over from a closed session
            if kind == "baseline":
                self.mid = payload["mid"]
                self.apply_book(payload["book"], from_stream=False)
            else:
                self.handle_ws(payload)

    def handle_ws(self, message: dict) -> None:
        channel, data = message.get("channel"), message.get("data")
        if channel == "allMids":
            self.mid = data["mids"].get(COIN, self.mid)
        elif channel == "l2Book":
            self.apply_book(data, from_stream=True)
        elif channel == "trades":
            self.apply_trades(data)

    def apply_book(self, book: dict, from_stream: bool) -> None:
        # Each l2Book message is a full snapshot: newer replaces older.
        if self.book is not None and book["time"] < self.book["time"]:
            return
        self.book = book
        if from_stream:   # only a stream message proves the session is live
            self.status = "live"
        bids, asks = book["levels"]
        best_bid = bids[0]["px"] if bids else None
        best_ask = asks[0]["px"] if asks else None
        print(f"[{self.status}] book t={book['time']} bid={best_bid} ask={best_ask} mid={self.mid}")

    def report_trade_gap(self, trades: list) -> None:
        earliest = min(t["time"] for t in trades)
        if earliest <= self.last_trade_ms:
            # The first batch reaches back past the last pre-gap trade. Coverage of
            # the gap depends on the batch being contiguous, which is not documented.
            log.info("first trades batch after reconnect starts at t=%s, at or before "
                     "the last pre-gap trade t=%s", earliest, self.last_trade_ms)
        else:
            log.warning("possible trade gap: nothing received between t=%s and t=%s",
                        self.last_trade_ms, earliest)

    def apply_trades(self, trades: list) -> None:
        if not trades:
            return
        if self.trade_gap_open:
            self.report_trade_gap(trades)
            self.trade_gap_open = False
        for t in trades:
            key = (t["time"], t["coin"], t.get("tid"))
            if key in self.seen_trades:
                continue  # replayed trade already processed
            self.seen_trades[key] = None
            if len(self.seen_trades) > SEEN_TRADES_MAX:
                self.seen_trades.popitem(last=False)
            self.last_trade_ms = max(self.last_trade_ms or 0, t["time"])
            print(f"[{self.status}] trade t={t['time']} side={t['side']} px={t['px']} sz={t['sz']}")

    # ---- main loop -------------------------------------------------------------

    def run(self) -> None:
        consumer = threading.Thread(target=self.consume, name="consumer", daemon=True)
        consumer.start()
        try:
            self.open_session()
        except Exception as exc:
            log.warning("initial connect failed: %s", exc)
            self.close_session()
        try:
            while not self.stopping.wait(WATCHDOG_TICK_S):
                problem = self.health_problem()
                if problem:
                    self.recover(problem)
        finally:
            self.close_session()
            log.info("stopped")


def main() -> None:
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")
    client = MarketDataClient()

    def request_stop(signum, _frame):
        log.info("signal %s received, stopping", signum)
        client.stopping.set()

    signal.signal(signal.SIGINT, request_stop)
    signal.signal(signal.SIGTERM, request_stop)
    client.run()


if __name__ == "__main__":
    main()
```

Save it as hyperliquid\_market\_data.py and run python hyperliquid\_market\_data.py. The output has this shape (placeholders shown in place of live values):

```
<ts> INFO hl_market_data: session 1: subscribed, REST baseline queued
[starting] book t=<unix-ms> bid=<px> ask=<px> mid=<px>
[live] book t=<unix-ms> bid=<px> ask=<px> mid=<px>
[live] trade t=<unix-ms> side=<A|B> px=<px> sz=<sz>
<ts> WARNING hl_market_data: session 1 suspect: WebSocket thread exited
<ts> INFO hl_market_data: session 2: subscribed, REST baseline queued
<ts> INFO hl_market_data: first trades batch after reconnect starts at t=<unix-ms>, at or before the last pre-gap trade t=<unix-ms>
```

### **How the listing works**

* Detect. health\_problem() runs once per second.  
* Mark suspect. recover() sets `status = "suspect"`, and printed state keeps that label until a fresh book arrives over the WebSocket.  
* Close and rebuild. The old Info object is closed and joined, and a new one is created from cached metadata.  
* Resubscribe. All three subscriptions are issued again on the new manager.  
* Rebaseline. REST allMids and l2Book replace snapshot-style state. The generation counter drops anything still queued from the old session.  
* Check the trade gap. report\_trade\_gap() compares the first post-recovery batch with the last trade seen before the gap, and seen\_trades filters replayed trades.

Reconnect backoff starts at one second, doubles up to a maximum of 30 seconds, and resets after a session delivers a book. This spaces connection attempts to reduce pressure on Hyperliquid’s limit of 30 new connections per minute.

After reconnecting, the client restores current snapshots and reports possible gaps in trade history. Recovering missing events requires a [separate data source](/blog/hyperliquid-order-book-data-providers).

The recovery path can be exercised by interrupting the network from outside the process: disable the interface, block the API host in a local firewall, or kill the TCP connection. A short interruption usually ends the manager thread. A longer silent block exercises the l2Book staleness check.

For subscription types, heartbeat details and server-side recovery semantics beyond the Python SDK, see the [Hyperliquid WebSocket API guide](/blog/hyperliquid-websocket-api).

## **Stop the client cleanly**

Every WebSocket-enabled Info instance needs Info.disconnect\_websocket() before the process exits. It calls WebsocketManager.stop(), which:

* sets the stop event,  
* closes the socket,  
* joins the ping thread if it’s still running.

The manager thread itself isn’t joined there, so the complete client adds ws\_manager.join(timeout=5) and logs a warning if the thread outlives it.

Both SDK threads are created without daemon=True and inherit non-daemon status from the main thread. Without the disconnect, the interpreter waits for them after your main code returns, and the process can appear to hang after Ctrl+C.

The SDK sets no socket timeout. A connect attempt during a network outage can block for as long as the operating system allows, and the 5-second join bounds only how long the client waits.

The complete client’s SIGINT and SIGTERM handlers only set an event. The watchdog loop wakes up, exits through finally and closes the session. A Ctrl+C that lands during a REST call waits for that call to finish or hit the 10-second timeout.

## **Troubleshoot common SDK errors**

| Symptom | Likely cause | What to do |
| ----- | ----- | ----- |
| RuntimeError: Cannot call subscribe since skip\_ws was used | The Info instance was created with skip\_ws=True | Subscribe from a WebSocket-enabled instance |
| KeyError from subscribe() or l2\_snapshot() | The name isn’t in the SDK’s name\_to\_coin map | Use the perp name from meta (`"BTC"`), `"PURR/USDC"`, or the @index form for other spot pairs |
| WebSocketConnectionClosedException on subscribe() | Subscribing on an Info object whose socket already dropped | Close it and create a new instance |
| Process keeps running after Ctrl+C | disconnect\_websocket() was never called | Call it in finally |
| Messages stop while the process stays up | Dead or half-open connection; the SDK doesn’t detect this | Watch thread liveness and l2Book freshness, then rebuild |
| Exception from your callback appears only in logs | websocket-client catches callback exceptions | Keep callbacks minimal and parse in a consumer thread |
| Websocket message from an unexpected subscription printed | A message arrived for a channel with no active callback, for example after unsubscribe | Expected right after an unsubscribe; otherwise check subscription bookkeeping |
| Traceback from the ping thread after a drop | The 50-second ping raced a closed socket | No effect once the session is rebuilt |
| HTTP 429 on REST calls | The aggregate REST weight per IP was exceeded | Cache metadata and drop polling for data the WebSocket already streams |

## **Hyperliquid API limits and production considerations**

Hyperliquid’s official per-IP limits, as published on December 18, 2026:

* 1,200 aggregate REST weight per minute; allMids and l2Book cost 2, most other info requests 20  
* 10 WebSocket connections  
* 30 new WebSocket connections per minute  
* 1,000 WebSocket subscriptions  
* 2,000 client-sent WebSocket messages per minute  
* 100 simultaneous in-flight post messages

In the complete client, startup costs about 40 weight for metadata. Each recovery after that costs one new connection plus 4 weight for the REST baseline.

The client tracks book freshness, session changes, queue drops and possible trade gaps. Production monitoring can extend this with:

* per-channel freshness  
* queue depth over time  
* reconnect count and reason  
* REST error and 429 rates  
* reconciliation status for each reported trade gap

Building a production application with Hyperliquid market data? Explore [Supanode?s Hyperliquid infrastructure](https://supanode.xyz/services/hyperliquid/websocket) and find the setup that fits your workload.
