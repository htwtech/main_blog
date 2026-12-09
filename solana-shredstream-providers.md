---
title: "Solana ShredStream Providers: Raw vs Decoded Feeds, Regions, and Access"
slug: "solana-shredstream-providers"
canonical_url: "https://supanode.xyz/blog/solana-shredstream-providers"
date: "2026-11-28"
description: "Compare Solana ShredStream providers by raw and decoded feeds, pricing, regions, and access to find the right fit for your workload."
author: "Ilya Sekretarev"
authorImage: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/images/Ilya%20Sekretarev_logo.png"
cover: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/news/HTW%20Solana%20ShredStream%20Providers.png"
coverAlt: "Solana ShredStream Providers: Raw vs Decoded Feeds, Regions, and Access"
tags: ["Solana","ShredStream","Data Streaming","Infrastructure"]
---
Which Solana ShredStream provider is the fastest? We get that question regularly in our support chat, and more often since Jito announced its ShredStream shutdown. The answer depends on where you measure latency, because these products expose different stages of the [Solana data pipeline](/blog/solana-data-streaming-guide).

Some forward raw Solana shreds to a UDP port and leave reception, recovery and decoding to the receiving host. Others reconstruct transactions on the provider side, apply account filters, and deliver pre-execution transaction data. The two groups deliver different data, need different receivers and use different pricing models, so we compare them separately. Supanode publishes this comparison and is one of the providers included.

## **How to choose a Solana shred feed**

Start with the decoder. Does the application already run a production decoder for raw Solana shreds? A raw feed exposes shreds before any provider-side decoding, so the receiver controls reconstruction and everything downstream. That control comes with work: receiver tuning, FEC recovery, deshredding and monitoring. A decoded feed moves reconstruction and delivery processing to the provider. Either way, the time to usable transaction data depends on the network path, shred reception, recovery and decoder performance, as well as on the delivery format.

ShredStream regions are the second filter. Frankfurt has the most published raw options in this comparison. New York, Tokyo and Singapore have fewer, and decoded feeds have fewer still.

Then count your receivers. Extra receivers and regions can change the total subscription cost, especially when each destination is billed separately. On Supanode, for example, a second Frankfurt IP is a second standalone subscription. On Raiden, a second region is a second regional subscription.

## **Solana ShredStream providers compared**

Prices checked 27 November 2026 and may change. Each price is shown with its billing unit: per IP, machine, region, stream or message, or as an add-on to another plan.

### **Raw shred feeds**

| Product | Delivery | Regions | Price | Trial | Best for |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Supanode ShredStream Raw | UDP to your IP:port | FRA | \$200/month per destination IP | 24h self-serve in portal | a Frankfurt receiver with your own decoder |
| Triton Shred Streaming | UDP to your IP:port | FRA, AMS, LON, NY, TYO | \$900–1,500/mo per IP per DC | Not published | raw delivery in several listed hubs |
| DoubleZero Edge | Multicast over the DoubleZero network | Multiple metros incl. FRA, AMS, LON, NY, SIN, TYO | \$450–1,500/mo per machine per metro | Ex-Jito users (check eligibility) | raw delivery across a wider set of metros |
| Helius Shred Delivery | UDP | FRA, AMS, TYO, EWR \+ others | \$800–1,000/mo per IP, plus a paid plan | 2 days | raw added to an existing Helius plan |
| GetBlock Shred Streams | UDP | FRA ingest; delivery location to confirm | \$200/month or \$2,000/year | 2h free | a fixed monthly raw price, after confirming the delivery location |
| Raiden Surge | UDP | FRA, AMS, LDN, NYC, TKY | \$499 / 30 days per region | 3h per region | independently priced regional subscriptions |
| ShredStream.com Raw | UDP | One region per stream (FRA, AMS, NY, TYO and others) | \$499 / 30 days per stream (\$199 / 7 days) | 3h | short 7- or 30-day periods per receiver |

### **Decoded (pre-execution) feeds**

| Product | Delivery | Regions | Price | Trial | Best for |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Triton SubscribeDeshred | gRPC (Dragon's Mouth) | Via Triton gRPC plan | Included in gRPC plans, no separate price | — | decoded transactions inside a Triton gRPC plan |
| Helius Preprocessed Transactions | WebSocket | Not sold per region | 0.1 credits per message | — | per-message billing on a paid Helius plan |
| Raiden Pulse | gRPC with account filters | FRA, AMS, NYC | \$700 / 30 days per region; promotional \$350, check availability | 3h per region | server-side account filters with published limits |
| ShredStream.com Decoded | UDP or gRPC (account filters on gRPC) | One region per stream | \$699 / 30 days per stream | 3h | decoded over UDP or gRPC, in 7- or 30-day periods |

Jito announced that ShredStream was scheduled to shut down on 5 September 2026 and recommended migration to DoubleZero Edge. We have not independently verified the shutdown.

## **Raw vs decoded: what reaches your application?**

Solana splits blocks into shreds and propagates them through [Turbine](https://docs.anza.xyz/consensus/turbine-block-propagation), a stake-weighted tree. Shreds can be lost in transit, and coding shreds carry the redundancy used to recover them. Our [ShredStream architecture guide](/blog/solana-shredstream) walks through the whole pipeline.

With a raw feed, the receiving infrastructure handles shred reception, recovery and transaction reconstruction. A pre-execution decoded feed delivers the reconstructed transaction data instead. Parsing program-specific instructions and tracking execution results are still the application's job.

Transport and payload format are independent of each other. A UDP feed can carry reconstructed transactions as well as raw shreds: ShredStream.com, for example, delivers its decoded product over either UDP or gRPC.

Pre-execution decoded data describes a transaction as the leader included it in the block, before execution. Logs, balance changes and execution status come from post-execution data, such as a Yellowstone gRPC stream.

## **Provider profiles**

### **Supanode**

[Supanode](https://supanode.xyz/services/solana/shredstream) delivers raw native shreds over UDP in Frankfurt, with one destination IP per standalone subscription (\$200/month) and no server-side filtering. The GROW (\$259/30 days) and PROFESSIONAL (\$459/30 days) bundles add RPC, WebSocket and gRPC, and include the Frankfurt raw feed without the standalone fee. Supanode's ShredStream offering is raw UDP delivery only. For server-side transaction filtering, Supanode offers Yellowstone gRPC, which streams executed transactions.

### **Triton**

[Triton](https://www.triton.one/products/triton-shred-streaming) publishes raw shred delivery over UDP in Frankfurt, Amsterdam, London, New York and Tokyo, priced per IP per data centre: \$1,500/month in FRA and AMS, \$900 in the other three. The decoded path, SubscribeDeshred, is part of Triton's Dragon's Mouth gRPC. Triton says it's available on all plans and doesn't publish a separate price for it.

### **DoubleZero Edge**

[DoubleZero Edge](https://docs.doublezero.xyz/solana/edge/subscribe/) delivers raw shreds by IP multicast over DoubleZero's own fiber network. The receiving machine connects through the DoubleZero client (a tunnel plus a DoubleZero ID held on that host), and access can move between IPs within the chosen metros. Seats are billed per machine per month, by metro: \$1,500 in Frankfurt and Amsterdam, \$900 in London, New York, Singapore and Tokyo, and \$450 in the remaining metros. The feed combines leader shreds that participating validators publish directly with a regional redistribution feed. According to DoubleZero, the redistribution feed extends coverage to validators that have yet to publish directly.

### **Helius**

[Helius](https://www.helius.dev/shreds) Shred Delivery runs over UDP and is billed per destination IP (\$1,000/month on Developer and Business, \$800 on Professional), on top of the underlying paid plan. Listed locations include Frankfurt, Amsterdam, Tokyo and Newark. Preprocessed Transactions are decoded pre-execution messages over WebSocket, at 0.1 credits per delivered message. The older LaserStream Preprocessed gRPC mode is being deprecated.

### **GetBlock**

[GetBlock](https://getblock.io/shred-streams/) publishes raw shreds over UDP at \$200/month (\$2,000 billed yearly) and describes Frankfurt as the ingest point. It also advertises a "deserialized" option, but that option's exact payload format, delivery protocol and destination region are still to be confirmed.

### **Raiden**

[Raiden](https://docs.raiden.wtf/shred-streaming-raw-surge/overview) sells raw Surge (UDP: FRA, AMS, LDN, NYC, TKY) and filtered, decoded Pulse (gRPC: FRA, AMS, NYC) as separate products, priced by region and paid in USDC. Every additional region is another paid subscription. For Pulse, Raiden publishes limits of 10 connections, 35 named filters per connection and 5,000 accounts per filter.

### **ShredStream.com**

[ShredStream.com](https://www.shredstream.com/en/docs/getting-started) sells raw (UDP) and decoded (UDP, or gRPC with account filtering) as separate streams, priced for 7 or 30 days and paid in SOL. Each stream covers one region and one connection: one destination for UDP, or one active connection per token for gRPC. A second receiver therefore needs a second stream.

## **Three example workloads**

### **A. Frankfurt receiver with its own raw decoder**

If you run your own decoder on a Frankfurt-based receiver, Supanode Raw delivers native shreds over UDP to a registered IP:port, with no receiver-side API token. It costs \$200 per month per destination IP, among the lowest published monthly prices in this comparison; billing units and conditions differ. Subscriptions run from 7 to 90 days. The same Frankfurt feed is also included in the GROW (\$259 / 30 days) and PROFESSIONAL (\$459 / 30 days) bundles, alongside RPC, WebSocket and Yellowstone gRPC, so a team that needs all of these can run them under one subscription.

A Supanode Raw Shreds trial sends data straight to the intended production receiver, so shred coverage, packet loss and decoder performance get measured on that receiver.

### **B. Filtered transactions without a local decoder**

Filtered transaction workloads have two delivery options: pre-execution decoded feeds for early transaction data, and post-execution streams for transaction outcomes and metadata.

[Supanode's Yellowstone gRPC](https://supanode.xyz/services/solana/grpc) covers the post-execution side with server-side filters. Plans range from the FOCUS bundle (\$99 / 30 days, 1 gRPC subscription, 100 watched addresses) to PROFESSIONAL (50 subscriptions, 100,000 addresses). GROW and PROFESSIONAL also include the Frankfurt raw feed, which helps if the team adds its own decoder later.

If the strategy acts on transactions before execution, the decoded shred feeds from the second table are the relevant options. They differ mostly in filtering, delivery and billing:

* Raiden Pulse: gRPC with server-side account filters and published limits (10 connections, 35 named filters per connection, 5,000 accounts per filter) in FRA, AMS and NYC, billed per region.  
* ShredStream.com Decoded: reconstructed transactions over UDP or gRPC, with account filtering on gRPC. One region and one connection per stream.  
* Helius Preprocessed Transactions: WebSocket delivery with server-side account include, exclude and required filters; billed in credits per message on a paid Helius plan.  
* Triton SubscribeDeshred: reconstructed transactions over gRPC with server-side account and vote filters; available on Triton's plans in paid beta, with no separate published price.

### **C. Two receivers for redundancy**

With two receiving IPs, the billing unit decides how the subscription cost scales. For two receivers on two machines in Frankfurt, the published raw-feed prices add up like this:

* Supanode: two standalone subscriptions, 2 × \$200 \= \$400/month (the team confirms multi-receiver setups).  
* ShredStream.com Raw: two streams, 2 × \$499 \= \$998 per 30 days.  
* Helius: 2 × \$800–1,000 \= \$1,600–2,000/month, plus the paid plan.  
* Triton and DoubleZero Edge: 2 × \$1,500 \= \$3,000/month each.

Two Frankfurt receivers give you receiver redundancy within one location. Multi-region failover is a different setup.

For a backup region, Supanode covers Frankfurt and the second location comes from a provider that delivers there: Triton (AMS, LON, NY, TYO, per IP per data centre), Raiden Surge (AMS, LDN, NYC, TKY, per region), ShredStream.com Raw (one region per stream), Helius (location chosen at setup) or DoubleZero Edge (multiple metros, per machine).

Before you connect, check a few things with the second provider. Is the listed city a delivery point or an ingest point? How many destination IPs does one subscription cover? Is delivery UDP to an IP:port, or multicast through a client and tunnel on the host, as with DoubleZero? Also expect duplicates when shreds arrive from two sources: the receiver needs to deduplicate by slot, shred index and shred type before decoding. Measure shred coverage and packet loss separately at each receiver.

## **Solana ShredStream pricing: total cost beyond the subscription**

Total cost covers the feed subscription, the receiving infrastructure, decoder maintenance, and any additional destinations or regions. These items vary most across the products above:

* Billing unit: per IP, per machine, per region, per stream, per message, or on top of a plan.  
* Raw-feed operations: receiver servers, kernel and socket buffer tuning (receive-buffer exhaustion can drop packets without any application-level error), recovery and decoding, plus ongoing maintenance and monitoring.  
* Additional destinations: at Supanode, Triton and Helius a second IP is a second charge, and at ShredStream.com it's a second stream. DoubleZero charges per machine and lets you move access between IPs within the chosen metros.  
* Region semantics: a listed city can be the ingest point, the delivery point, or both. GetBlock describes Frankfurt as its ingest point.  
* Trials: several providers list 2–3 hours, while Supanode offers a 24-hour self-serve trial in the portal. A short trial can show whether basic delivery and integration work. Peak-hour coverage, packet loss and latency need measurements under representative load.  
* Payment and usage terms: prepaid crypto for Supanode standalone, USDC at Raiden, SOL at ShredStream.com, card or USDC at DoubleZero. Redistributing the Supanode feed requires a separate B2B agreement.

## **How to test before committing**

Latency numbers are only comparable when every feed is measured the same way: same receiver location, network path, event definition and timestamp method. For a controlled comparison, use the conditions below:

1. Send every feed to the same host, NIC and region, and timestamp everything with one monotonic clock.  
2. Define the measured event for each feed: packet arrival for raw shreds, transaction arrival for decoded feeds. Raw and decoded results are comparable only when you state the measured stage, for example raw shred → own decoder → transaction against a provider-decoded transaction.  
3. Measure feed completeness alongside latency. Percentiles calculated only from delivered events can hide missing or delayed data.  
4. Report median, p95/p99 latency, packet and kernel drops, and completeness for each feed.  
5. Repeat the benchmark in quiet and high-volume windows to capture how load and tail latency change.

## **Next step**

Supanode Raw Shreds delivers native shreds over UDP to a Frankfurt-based receiver, at \$200 per destination IP on a standalone subscription. Start a [24-hour self-serve trial](https://supanode.xyz/services/solana/shredstream) in the portal with a reachable IP:port and a working decoder. Confirm your IP:port using the 6-digit code sent in a UDP packet; the trial timer starts when the first shreds are confirmed.

