---
title: "Best Hyperliquid Market Data Providers: Order Book Feeds Compared"
slug: "hyperliquid-order-book-data-providers"
canonical_url: "https://supanode.xyz/blog/hyperliquid-order-book-data-providers"
date: "2026-12-05"
description: "Compare Hyperliquid market data providers for live order book feeds: L2 and L4 depth, WebSocket and gRPC delivery, pricing and trials."
author: "Ilya Sekretarev"
authorImage: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/images/Ilya%20Sekretarev_logo.png"
cover: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/news/HTW%20Hyperliquid%20Data%20Providers.png"
coverAlt: "Best Hyperliquid Market Data Providers: Order Book Feeds Compared"
tags: ["Hyperliquid","Market Data","Order Book","Infrastructure"]
---

*Disclosure: Supanode publishes this article and is one of the providers compared below. Competitor terms come from each vendor's public pricing and documentation pages, checked on December 4, 2026. Supanode figures come from our own team and are labeled that way.*

## How Hyperliquid order book feeds differ

A Hyperliquid order book feed can deliver full L2 snapshots, incremental depth changes or individual order events. Each format puts different demands on bandwidth, local book reconstruction and recovery after a disconnect, and each limits what a trading system can measure from the data. Providers also bill these feeds by different units: connections, streamed messages, delivered bytes, the number of books, or stream-minutes plus gigabytes.

We compared six Hyperliquid market data providers on book depth, delivery format, subscription limits, pricing and recovery: QuickNode, Supanode, Dwellir, Hydromancer, CoinAPI and Bitquery. Among providers that publish a limit, maximum L2 depth ranges from 100 to 1,000 levels per side.

The relevant options depend on the workload:

- **L2 trading bot:** compare the depth your strategy needs and how each provider charges for the selected markets.
- **Terminal with several internal consumers:** check whether one upstream feed can serve all of them and how usage affects the bill.
- **Order-level (L4) data or dedicated infrastructure:** compare the fields each payload carries and the dedicated pricing.

This page covers live order books only. For backtesting and archives, see our [Hyperliquid historical data guide](/blog/hyperliquid-historical-data).

## Hyperliquid order book API providers compared

| Provider | Book data | Delivery | Billed by | Starts at | Trial |
|---|---|---|---|---|---|
| [QuickNode](https://www.quicknode.com/docs/hyperliquid/pricing) | L2 (100 levels), L2 diffs, L4, BBO | gRPC (listed feeds); WebSocket (separate stream) | Delivered MB | \$49/mo | Not for order book streams |
| [Supanode](https://supanode.xyz/services/hyperliquid/websocket) | L2 (1,000 levels), L2 diffs, BBO, L4 (1 to 100 coins by plan, all coins on dedicated) | WebSocket | Flat price; limits on coins, wallets and connections | \$49/mo | 24 hours, no card |
| [Dwellir](https://www.dwellir.com/docs/hyperliquid) | L2 (100 levels), L4, BBO | WebSocket, gRPC | Messages | \$199/mo add-on + plan from \$49/mo | Not stated |
| [Hydromancer](https://hydromancer.xyz/pricing) | L2, L2 diffs, L4, BBO | WebSocket, REST | Number of books | \$300/mo | Not stated |
| [CoinAPI](https://www.coinapi.io/products/hyperliquid) | L4 with owner addresses | WebSocket | Not public | On request | Not public |
| [Bitquery](https://bitquery.io/products/hyperliquid) | Order-level updates (labeled L3) | GraphQL WebSocket, Kafka | Stream-minutes + GB | \$99/mo (\$69/mo billed annually) | 7 days, no card |

Depth figures are the published maximum per side. Plan limits, metering details and recovery features are in the profiles below. Latency isn't in the table: vendors measure it in their own regions, against their own timestamps and with their own matching rules, so the figures can't be ranked against each other.

## Hyperliquid order book data feeds by provider

### QuickNode

QuickNode bills order-book streams by the bytes delivered after server-side filters, and its gRPC service offers both full snapshots and incremental streams. [`StreamL2Book`](https://www.quicknode.com/docs/hyperliquid/grpc-api/StreamL2Book) sends a full L2 snapshot at each block, 20 levels by default and up to 100 per side, with the block number and block timestamp in every message. [`StreamL4Book`](https://www.quicknode.com/docs/hyperliquid/grpc-api/StreamL4Book) starts with a full order-level snapshot and then sends per-block diffs. The same service includes `StreamL2BookDiff`, `StreamL4BookUpdates` and `StreamBboBook`, so a client can receive complete state or maintain a local book from updates.

The order-book methods listed above are gRPC-only; QuickNode also offers a separate WebSocket stream for other data. HyperCore WebSocket and gRPC streaming require the Build plan or higher. Both protocols count toward one concurrent stream limit: 5 on Build, 10 on Accelerate, 15 on Scale and 50 on Business.

Most gRPC order-book methods cost 10 API credits per 0.0165 MB delivered; `StreamBboBook` has a separate rate. Spent entirely on order-book streaming, Build's 80M credits cover about 132 GB a month, or roughly 51 KB/s of sustained traffic. Usage beyond that is billed as additional credits at the plan's overage rate.

Server-side filtering and the choice of snapshot or diff streams in one API can simplify integration for applications already running on QuickNode.

### Supanode

Supanode serves L2 books up to 1,000 levels per side from a node in Tokyo (Equinix), with `l2Diff` and `bbo` streams alongside full books. Shared plans have a fixed monthly price with no message or byte counters: Single costs \$49/month for 1 coin with 3 to 5 connections, Starter costs \$149/month for 15 coins with 50 connections, and Pro costs \$499/month for all markets with 200 connections. L4 covers 1 coin on Single, 15 on Starter and 100 on Pro, and trades are included on every plan. Dedicated starts at \$1,199/month with no connection limit. Historical data is a separate product, the Hyperliquid Historical Indexer.

Our team's data shows the book updating every block, roughly every 60–70 ms. That is the refresh interval. End-to-end delivery time is a separate measurement.

In one workload our team measured, `l2Diff` averaged about 13 KB/s, and full snapshots of the same book at 1,000 levels per side averaged about 888 KB/s. Over 30 days of continuous streaming, that comes to roughly 34 GB against 2.3 TB. Other markets and depths will produce different numbers.

In paired tests against QuickNode, our feed delivered blocks first 71–79% of the time. The figure measures first-arrival share in the Supanode–QuickNode comparison; the time gap between arrivals is a separate metric.

### Dwellir

Dwellir publishes the add-on fee, credit allowances, overage rates and its per-pair message rate, so a workload can be priced from public pages before signing up. Its [Order Book WebSocket](https://www.dwellir.com/hyperliquid-orderbook) is a \$199/month add-on on top of an API plan, and each streamed message costs one API credit. A gRPC add-on costs \$299/month.

The WebSocket product offers L2 at a configurable depth of 5 to 100 levels per side, plus L4 with user addresses and order IDs. Dwellir states that L2 updates arrive at about 13 per second per pair, one per block. Edge servers run in Tokyo and Singapore. The gRPC add-on adds `StreamL2BookDiff`, raw book diffs and order-status streams, which gives teams a path from managed books to node-level data.

[Shared plans](https://www.dwellir.com/docs/getting-started/pricing) include 25M credits on Developer (\$49/month), 150M on Growth (\$299/month) and 500M on Scale (\$999/month). Extra credits cost \$5, \$3 and \$2 per million on those plans. A Dedicated Node Cluster starts at \$4,000/month, includes order book and gRPC access, and has no usage charges.

### Hydromancer

[Hydromancer](https://hydromancer.xyz/docs) works only with Hyperliquid and prices its plans by the number of order books streamed. The WebSocket API includes `l2Book`, `l2BookDiff`, `bbo` and `l4BookUpdates`, and the L4 stream carries the address of each resting order's owner.

Starter costs \$300/month for up to 10 order books, with [limits](https://hydromancer.xyz/docs/websocket/rate-limits-user-limits-and-heartbeats) of 50 connections and 500 subscriptions. Growth costs \$1,200/month for 50 books, and Scale \$2,500/month for 100. Plan tokens cover REST calls, and the documentation lists no per-message charge for WebSocket streams. Feeds that cover every market, such as `l2BookAll` and `l4BookUpdatesAll`, are separate permission-gated add-ons.

Hydromancer supports session recovery through `sessionId` and `cursor`, so a client that reconnects gets missed data replayed. Replay covers up to 15 minutes on most channels and 3 minutes on L4 updates, and each live message carries a `seq` for gap detection.

The pricing page doesn't publish L2 depth or trial terms.

### CoinAPI

CoinAPI concentrates on attributed order-level data. It runs its own Hyperliquid non-validating nodes in Tokyo, and its [L4 WS-DS feed](https://www.coinapi.io/products/market-data-api/docs/websocket-ds/hyperliquid) starts with a full `book_l4` snapshot and then sends incremental updates. Each order carries its ID, price, size, user address, order type, time-in-force and trigger fields.

The same endpoint carries attributed L4 trades, oracle and mark prices, TWAP statuses and raw node events. Historical L4 data is sold separately as hourly flat files on S3.

We found no published price for the live L4 feed, so pricing goes through CoinAPI's sales team. The advertised \$0.67-per-hour HyperPeering rate applies to a separate service and can't be used to estimate the feed's cost.

### Bitquery

Bitquery models Hyperliquid order flow as an L3 market-by-order dataset. `BookUpdates` records every order placed, resized or removed, with its order ID and the trader's address. Other providers label similar payloads L4, so it's safer to compare fields than labels.

The same schema covers fills with realized PnL, liquidations, funding, open positions and TWAPs for perps, spot and HIP-3 markets. GraphQL queries reach back over a rolling window of about 30 days, and [Bitquery's documentation](https://docs.bitquery.io/docs/perpetuals/hyperliquid/) notes that one stream can carry several markets through a list filter.

WebSocket streaming starts on the [Pro plan](https://bitquery.io/pricing), which costs \$99/month month-to-month or \$69/month billed annually. Pro includes 100k stream-minutes, 5 GB of streamed data and 100 concurrent streams. Scale costs \$199/month billed annually for 2M stream-minutes and 50 GB. One stream connected for 30 days uses 43,200 stream-minutes. Kafka is part of Enterprise and is sold at a flat fee.

Bitquery is built for pipelines that combine order flow with wallet-level analytics. It's a less direct match for a team that wants one dedicated book socket.

## How to choose a Hyperliquid order book data provider

### L2 trading bot

Strategies built around the spread, near-mid imbalance and a few depth bands may need only shallow L2 data. The required depth depends on how far from the mid the strategy measures liquidity and how densely price levels are populated. Supanode's 1,000 levels per side help with liquidity modeling further from the mid, or with estimating the cost of large orders.

Before choosing, check:

1. How many levels the strategy actually reads.
2. Whether the bot needs full snapshots or can maintain a book from diffs.
3. The plan's limit on upstream streams, connections or books, and how many markets each one carries. Build allows 5 concurrent streams, Supanode Starter 15 coins and 50 connections, and Hydromancer Starter 10 order books.
4. The unit the bill follows, and how it grows as you add markets.

Connection and reconnect logic is covered in our [Hyperliquid WebSocket API guide](/blog/hyperliquid-websocket-api).

### Terminal with several internal consumers

Charts, alerts, strategy processes, storage and risk checks often read the same books. A common setup runs one ingest process per upstream feed and republishes internally over a message bus, so the provider sees a single consumer. The fan-out design can materially change the number of upstream subscriptions and the resulting bill.

With internal consumers sharing one upstream feed, the cost depends on how the provider meters subscriptions, messages or delivered data. Message-metered bills rise with each market, and byte-metered bills also rise with depth. Connection-based and book-count tiers stay flat until you hit the next limit. Diff streams reduce both bandwidth and internal republishing load, but your ingest then has to keep book state correct.

### L4 order book data and dedicated infrastructure

L4 carries individual resting orders with IDs and owners. It supports queue-position estimates, order lifecycle analysis and tracking specific makers. For strategies that use only aggregated price-level depth, an order-level feed adds reconstruction work and bandwidth without changing the strategy's inputs.

Published dedicated options start at \$1,199/month for Supanode and \$4,000/month for a Dwellir cluster, which includes unmetered order books and gRPC. Shared L4 is available from QuickNode and Dwellir with metered usage, from Hydromancer within its book-count limits, and from Supanode within its plan limits of 1, 15 or 100 coins.

For the structure behind L2 and L4 data, see [how Hyperliquid's on-chain order book works](/blog/hyperliquid-on-chain-order-book).

## Hyperliquid order book feed pricing: five L2 markets, 24/7

Consider an application streaming five L2 markets continuously for 30 days (2,592,000 seconds), with one ingest process and internal fan-out not counted. The providers deliver different data at different depths, so the calculation shows how each billing model behaves under the same load rather than pricing identical products. Plan limits also count different units, and five markets don't always mean five streams or five connections.

**Dwellir.** At 13 messages per second per pair: 5 × 13 × 2,592,000 ≈ 168.5M messages per month.

| Dwellir plan | Included credits | Overage | Monthly total |
|---|---:|---:|---:|
| Developer + Order Book add-on | 25M | 143.5M × \$5/M ≈ \$717 | ≈ \$965 |
| Growth + Order Book add-on | 150M | 18.5M × \$3/M ≈ \$55 | ≈ \$553 |

At this message volume, Growth's larger credit allowance more than offsets its higher base price.

**Supanode.** Starter costs \$149/month with no usage charges. It covers 15 coins and 50 connections, so five markets fit even if each one runs on a separate connection.

**Hydromancer.** Five L2 books fit within Starter's 10-book limit, so the plan costs \$300/month.

**QuickNode.** Build's 80M credits cover about 132 GB a month for most gRPC order-book methods, or roughly 51 KB/s sustained, and usage beyond that is billed at the overage rate. The total depends on bytes per message at your depth and filters, which you measure during a test run. If each stream carries one market, five markets also use all five of Build's concurrent streams.

**Bitquery.** One subscription can carry all five markets, so a single always-on stream uses 43,200 stream-minutes over 30 days, within Pro's 100k allowance. The data allowance is the tighter limit: Pro includes 5 GB, and extra data costs \$50 per 5 GB month-to-month. The order-level volume for five markets isn't published and has to be measured. Bitquery's stream also carries order-level updates rather than L2 snapshots.

CoinAPI isn't included in this calculation because its live L4 feed has no published price.

## Test a Hyperliquid order book feed before committing

Run each candidate on the same market, depth, region and machine class, over the same observation window. Then check:

1. **Freshness.** Compare source timestamps to receive times, but only when both feeds define their timestamps the same way.
2. **Completeness.** Count gaps, duplicates, reset snapshots and diffs that don't apply cleanly to the local book. Sequence numbers make this check much easier where a feed provides them.
3. **Recovery.** Force disconnects and time how long it takes to get back to a correct book. Replay windows, where offered, shorten this step.
4. **Tail behavior.** Track p95, p99 and maximum delay as well as the median. A feed that occasionally stalls for seconds can do more damage to a strategy than a slightly higher median.
5. **Real traffic.** Log bytes and messages per market, then replace the estimates above with your own numbers.

If one feed will back up another, put both through the same recovery test. The [WebSocket API guide](/blog/hyperliquid-websocket-api) covers reconnect and resync handling in detail.

## Which Hyperliquid market data provider fits your setup?

Estimating the monthly bill takes a measured message rate for Dwellir, delivered bandwidth for QuickNode, stream-minutes and data volume for Bitquery, coin and connection limits for Supanode, and book counts for Hydromancer. CoinAPI prices its feed on request. The totals in the five-market example show how these billing models respond to the same load; they aren't prices for identical services, since depth and data differ between providers.

If your workload needs deep L2 data, diff delivery and predictable monthly pricing, Supanode's 24-hour trial lets you test feed performance and traffic on your own markets.

**[Test Supanode's Hyperliquid order book feed](https://supanode.xyz/services/hyperliquid/websocket)**: 24-hour trial, no card required.
