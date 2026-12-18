---
title: "Helius Alternatives for Solana RPC and gRPC: A Migration Guide"
slug: "helius-alternatives-solana-rpc"
canonical_url: "https://supanode.xyz/blog/helius-alternatives-solana-rpc"
date: "2026-12-12"
description: "Compare Helius alternatives for Solana RPC and gRPC, see which Helius features migrate, and plan a safer switch for your workload."
author: "Ilya Sekretarev"
authorImage: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/images/Ilya%20Sekretarev_logo.png"
cover: "https://bvkmqlnhnryztqknjjah.supabase.co/storage/v1/object/public/content/news/HTW%20Beyond%20Helius.png"
coverAlt: "Helius Alternatives for Solana RPC and gRPC: A Migration Guide"
tags: ["Solana","RPC","gRPC","Providers"]
---
Replacing Helius depends on which of its services an application uses: standard RPC, LaserStream gRPC, indexed APIs such as DAS, shred delivery or transaction sending through Sender.

Standard JSON-RPC is usually the easiest part to migrate, provided the new provider supports the methods, rate limits and history your application needs. LaserStream replay, Helius-specific APIs and Sender take more work, because other providers implement them differently or don't offer them.

This guide compares six Helius alternatives (Supanode, Triton One, QuickNode, Alchemy, Chainstack and Shyft) on RPC compatibility, Yellowstone gRPC, replay, specialized APIs and pricing, and then walks through a stream migration.

## Which Helius alternative fits your workload?

Migration requirements differ across three types of workloads.

### Standard RPC reads

Wallets and dApps mostly call standard [Solana RPC methods](https://solana.com/docs/rpc): `getBalance`, `getAccountInfo`, `getTokenAccountsByOwner`, `getProgramAccounts`, `getTransaction` and similar.

These methods are part of the Solana JSON-RPC spec, but providers differ in rate limits, history coverage and how they bill each call. Supanode weights calls by method, others charge credits per call or per response size. Run your real method mix through each pricing model before you compare plans.

### gRPC streams with recovery

Yellowstone compatibility covers the subscription interface. Replay depth, filter support and recovery behavior vary between providers.

Helius LaserStream speaks Yellowstone and adds replay of up to 48 hours, SDK reconnect with automatic replay, and its own filters `tokenAccounts` and `matchMints`. Most alternatives keep shorter replay windows and accept only standard Yellowstone filters.

If your stream uses standard Yellowstone filters, [Supanode Yellowstone gRPC](https://supanode.xyz/services/solana/grpc) runs it on a flat 30-day plan with unmetered stream data and a 3,000-slot replay window.

### Trading: shreds and transaction sending

Helius sells four separate layers here: raw shreds over UDP, decoded pre-execution transactions, post-execution data through LaserStream, and Sender for submitting transactions.

Each layer needs its own replacement. Raw shreds still have to be deshredded on your side. Decoded pre-execution transactions skip that step but carry no logs, balance changes or errors. Sender adds multi-path routing and tip handling on top of a standard `sendTransaction` submission. Dedicated senders such as [Supanode TPU Sender](https://supanode.xyz/services/solana/tpu-sender) cover the same layer.

## Helius alternatives at a glance

| Provider | Good fit for | gRPC pricing | Replay | Region |
|---|---|---|---|---|
| **[Supanode](https://supanode.xyz/services/solana/grpc)** | RPC, gRPC and TPU Sender from one provider | From $99 / 30 days, unmetered | 3,000 slots | Frankfurt |
| **Triton One** | Long recovery, DAS, pre-execution data | $0.08 / GB | ~1,000 slots | NA, EU, APAC |
| **QuickNode** | Multi-chain teams | From $499 / mo, credits | 3,000 slots | US, EU, Asia |
| **Alchemy** | Pay-as-you-go streams | From $75 / TB | Confirm with provider | US, EU, Asia |
| **Chainstack** | A few low-cost streams | $49 plan + $49 add-on | ~100 slots | — |
| **Shyft** | Flat price, many regions | From $199 / mo, unmetered | 150 slots / 15 h | US, EU, Asia |

<small>Sources: Supanode, Triton, QuickNode, Alchemy, Chainstack, Shyft. Replay values are for shared endpoints; Triton's ~1,000 slots refer to Dragon's Mouth, and Triton's regions refer to its dedicated nodes. Shyft's page lists both a 150-slot reconnect backfill and a 15-hour replay window.</small>

If you rely on long replay, DAS or parsed transaction data, Helius is much harder to replace, whichever provider you pick. For standard RPC and filtered streams, all six providers are real options, and the profiles below show where each one fits.

## Helius alternatives compared

### Supanode

Supanode runs Solana RPC, WebSocket and Yellowstone gRPC on shared infrastructure in Frankfurt, with dedicated nodes for other regions. The FOCUS plan includes one gRPC subscription and 100 watched addresses for $99 per 30 days, and streamed data isn't metered on any plan. Larger plans go up to 50 subscriptions and 100,000 addresses.

As a LaserStream replacement, Supanode covers standard Yellowstone filters with a 3,000-slot replay window. Some system programs, including the System Program and Associated Token Account program, are blocked as filter targets on shared plans. Supanode doesn't offer DAS, Parsed Events or 48-hour replay, so those Helius features need another source.

For standard reads, [Supanode Solana RPC](https://supanode.xyz/services/solana/rpc) runs in Frankfurt with a per-method request budget, starting at $40 per 30 days.

For transaction submission, [Supanode TPU Sender](https://supanode.xyz/services/solana/tpu-sender) forwards signed transactions through parallel channels, including staked SWQoS connections, to current and upcoming leaders. It has no monthly subscription, runs in six regions (Amsterdam, Frankfurt, Los Angeles, London, New York and Tokyo), and uses an on-chain tip of 0.001 SOL by default, paid only on successfully landed transactions. Solana network fees are separate and can apply even when execution fails. That makes it a direct alternative to Helius Sender. [Supanode ShredStream Raw](https://supanode.xyz/services/solana/shredstream) in Frankfurt is temporarily unavailable while delivery is reconfigured.

### Triton One

Triton built Yellowstone gRPC, and its catalog covers several Helius layers beyond the standard stream. [Dragon's Mouth](https://docs.triton.one/solana/real-time-streaming/dragon-s-mouth-grpc.md) is the standard Yellowstone stream with about 1,000 slots of replay on shared mainnet.

For longer recovery, [Fumarole](https://docs.triton.one/project-yellowstone/fumarole) resumes from a server-side cursor and backfills missed data from a 4-day rolling cache. Triton also lists Deshred for pre-execution transactions, shred streaming and a Metaplex DAS API. Streaming costs $0.08 per GB, and the Metaplex DAS API adds $50 per million calls. Shred streaming is priced per IP per data centre, from $900 per month in London, New York and Tokyo and $1,500 in Frankfurt and Amsterdam. All services draw on a prepaid balance with a $50 minimum deposit.

### QuickNode

QuickNode includes Yellowstone gRPC in its Scale ($499 per month) and Business ($999 per month) plans. gRPC traffic is billed from the plan's API credits at 15 credits per 0.1 MB, and QuickNode meters the compressed size when the client negotiates compression. A stream can watch up to 10 accounts on Scale and 50 on Business; compressed (cuckoo) filters let one subscription track far more accounts.

The replay window is 3,000 slots via `fromSlot`, the same depth as Supanode's shared gRPC. For applications already using QuickNode on other chains, keeping Solana gRPC under the same account and billing model simplifies provider management. For a Solana-only stream, the entry price is high compared with flat-rate options.

### Alchemy

Alchemy sells Yellowstone gRPC on its Pay as You Go plan from $75 per TB, with no monthly plan fee. That suits bursty or low-volume streams, where flat plans would leave capacity unused.

Mainnet endpoints are available globally and in Newark, Salt Lake City, Frankfurt and Tokyo. Alchemy's [overview](https://www.alchemy.com/docs/reference/yellowstone-grpc-overview) describes several Solana nodes feeding the gRPC service at once. Replay depth is unclear: the overview lists 6,000 slots, while the [historical replay page](https://www.alchemy.com/docs/reference/yellowstone-grpc-historical-replay) lists 432,000. Confirm the window with Alchemy before relying on it as a LaserStream replay replacement.

### Chainstack

Chainstack offers Yellowstone gRPC as a paid add-on to its Growth plan ($49 per month): $49 for 2 concurrent streams, $149 for 7 and $449 for 25. For one or two streams, that's a low fixed monthly entry point.

On Global Nodes, the [replay buffer](https://docs.chainstack.com/docs/yellowstone-grpc-geyser-plugin) holds about 100 slots and is meant for reconnection, not historical backfill. Dedicated Nodes can be configured with a larger buffer. Chainstack has also published a guide to [replacing Helius `getTokenAccounts`](https://docs.chainstack.com/docs/migrating-from-helius-gettokenaccounts-to-standard-solana-rpc-methods) with standard RPC methods, which helps if you use that Helius API.

### Shyft

Shyft prices Yellowstone gRPC as flat monthly plans: Build at $199 with 10 connections, Grow at $349 with 20 and Accelerate at $649 with 50. According to Shyft, there's no credit system and no metering on bandwidth.

Its main differentiator is location: shared gRPC runs in New York, Ashburn, London, Amsterdam, Frankfurt and Singapore. Shyft's page describes slot replay of up to 150 slots on reconnect and, separately, a 15-hour replay window, so confirm which applies to your plan. Shyft fits teams that need several connections in more than one region, with predictable monthly costs.

## Which Helius features can you replace?

| Helius feature | Alternatives | Watch out for |
|---|---|---|
| JSON-RPC | [Supanode RPC](https://supanode.xyz/services/solana/rpc), any Solana RPC | Rate limits, history depth |
| LaserStream gRPC | [Supanode gRPC](https://supanode.xyz/services/solana/grpc), other Yellowstone providers | Replay window, custom filters |
| 48-hour replay | Triton Fumarole, own collector with backfill | Gap detection, cost |
| Raw shreds | Triton, Supanode ShredStream (paused) | Deshredding, receiver location |
| Decoded shreds | Triton Deshred | No execution data |
| Sender | [Supanode TPU Sender](https://supanode.xyz/services/solana/tpu-sender), Jito, other senders | Landing rate, routing, tips |
| DAS API | Triton DAS, other DAS providers | Compressed asset coverage |
| `getTransactionsForAddress` | Standard RPC calls, indexers | More calls, own indexing |
| Enhanced Transactions | Helius Parsed Events | Legacy, in maintenance mode |

Standard interfaces move between providers with little rework. Indexing, parsing, replay and routing are work Helius currently does for you, and after a switch some of it lands back in your application.

`getTransactionsForAddress` is a good example. Standard RPC can retrieve signatures and transaction details through [`getSignaturesForAddress`](https://solana.com/docs/rpc/http/getsignaturesforaddress) and `getTransaction`, but reproducing Helius-specific filtering and token account coverage requires your own indexing logic.

Enhanced Transactions is a special case. Helius has moved it to maintenance mode and recommends Parsed Events, so teams using it will change their parser whether they leave Helius or not.

## Replay windows and pricing

### Compare replay in slots

Replay depth is most useful in slots, since Yellowstone consumers resume from a stored slot. Converting to minutes depends on slot time, which changed this year: Solana mainnet moved to a [200 ms slot time](https://solana.com/upgrades/reduced-slot-times) on October 9, 2026.

At the 200 ms target, rough equivalents look like this:

- 100 slots: about 20 seconds
- 1,000 slots: about 3.3 minutes
- 3,000 slots: about 10 minutes
- 48 hours (Helius LaserStream): about 864,000 slots, our conversion, since Helius states its window in hours

Observed slot times vary, so treat these as estimates. Some provider pages still use the old 400 ms rate: Alchemy describes 432,000 slots as about 48 hours, which is closer to 24 hours at the current target.

A 100–150-slot window gives limited recovery headroom. For anything longer, you need a second recovery path:

- **Historical backfill over RPC.** RPC history lets you refetch blocks and transactions after an outage. Supanode's RPC provides approximately 3,000 historical blocks for backfill, while its Yellowstone gRPC service has a separate 3,000-slot replay window. Backfill returns historical chain data rather than the original stream events, so intermediate account updates between slots are not recovered.
- **Persistent streaming.** Triton Fumarole keeps a server-side cursor and a 4-day cache.
- **Your own storage.** Persisted events and checkpoints show exactly where the gap starts, but storage can't fill the gap by itself. It works together with replay or backfill.
- **A long-replay provider kept as fallback.** Helius itself, for example.

Replay can also resend data. [Triton's docs](https://docs.triton.one/solana/real-time-streaming/dragon-s-mouth-grpc.md) note that restarting at a slot boundary may repeat updates from the last processed slot, so consumers need deduplication with any provider.

### Pricing example: 1 stream, 2 TB a month

This is an illustration: providers measure data volume differently, so the totals aren't directly comparable. Assumptions: one gRPC stream, 10 watched accounts with standard filters, 2 TB of data per month on each provider's own meter, no shreds or dedicated nodes.

| Provider | Plan price | 2 TB data cost | Limit to check |
|---|---|---|---|
| Supanode | $99 / 30 days | Included | 1 subscription, 100 addresses |
| Chainstack | $49 + $49 add-on | Included | 2 streams, ~100-slot replay |
| Alchemy | No plan fee | ~$150 | "Starting at" rate |
| Triton | $50 min. deposit | ~$160 | Prepaid balance |
| Shyft | $199 / mo | Included | 10 connections |
| Helius | $499 / mo | ~40M of 100M credits | Credits shared with RPC |
| QuickNode | $499 / mo | ~300M of 950M credits | Credits shared with RPC |

<small>Sources: provider pricing pages above and Helius pricing.</small>

The meters differ: Helius bills uncompressed data, QuickNode bills compressed size when compression is on, and flat plans don't meter stream traffic. On Helius and QuickNode, stream credits come out of the same allowance as RPC calls, so your RPC volume decides whether 2 TB fits in the plan.

For workloads within their filter and connection limits, flat-rate plans keep costs predictable as stream traffic grows. At the published rates, usage charges reach $99 at about 1.32 TB for Alchemy and 1.24 TB for Triton.

Region and network latency deserve the same attention as price, especially for latency-sensitive consumers. A consumer in Virginia receiving a stream from Frankfurt adds transatlantic latency to every delivered update, even over an established gRPC connection.

## How to migrate a Solana gRPC stream from Helius

Moving a stream safely means proving that the new provider delivers the same events, including after a disconnect. The sequence below assumes a typical setup: a backend streaming transactions for two programs at `confirmed` commitment into Postgres.

1. **Record your current setup.** Save the protobuf and client versions, the full `SubscribeRequest`, commitment and filters. Replace Helius-only filters such as `tokenAccounts` and `matchMints`.
2. **Make checkpoints and deduplication bank-aware.** Store the checkpoint in the same database transaction as the events it covers. Group buffered events by `(slot, bank_id)`, and deduplicate inside each bank on an event key such as the transaction signature. Have an engineer review the checkpoint schema and fork handling before cutover.
3. **Run both streams in parallel.** Point a shadow consumer at the new provider with identical filters and commitment. Compare confirmed transactions per slot, not message counts, because replay can produce duplicates.
4. **Test recovery under deliberate disconnects.** Stop the shadow consumer for 30 seconds, restart from the saved slot and compare the result with Helius. Repeat with an outage near the replay limit and one beyond it.
5. **Cut over stream consumers gradually.** Move a non-critical consumer first, verify event completeness and recovery, then migrate the rest while keeping the Helius stream available for rollback.
6. **Agree on rollback in advance.** Roll back if confirmed events go missing, reconnect takes longer than your recovery goal or the provider rejects your production filters.

At the 200 ms target, a 30-second outage covers about 150 slots. That fits inside a 3,000-slot window and runs past a 100-slot one. Slot times vary, so step 4 measures this directly, and the run beyond the limit shows whether backfill or persistent storage closes the gap.

### Bank-aware processing under Alpenglow

Solana's [Alpenglow fast leader handover](https://solana.com/upgrades/alpenglow-fast-leader-handover) lets one slot carry more than one bank. The feature is still in development, but Agave 4.3 already adds `bank_id` to Geyser and gRPC events.

For stream consumers, this changes checkpoints and deduplication:

- Buffer events per `(slot, bank_id)` and keep only the bank that reaches Confirmed. A pipeline keyed on slot alone can merge two banks into one block without raising an error. The pair identifies a bank, not an event, so deduplication still needs a per-event key.
- `bank_id` is local to one validator. When you compare Helius and a new provider in parallel, buffer per connection and reconcile on the blockhash, never on `bank_id`.

Yellowstone's block reconstruction code (`block_reconstruction_v2.rs`) shows a working approach. Check that your client and provider run a version that exposes `bank_id`.

Keep transaction sending out of this migration. Moving the stream and moving the send path are two separate changes, and a Sender replacement needs its own test based on confirmed transactions.

For a step-by-step checklist and a side-by-side comparison of the two providers, see [Supanode vs Helius](https://supanode.xyz/compare/helius#migration-checklist).

## When to keep Helius

Keeping Helius for some functions makes sense when:

- you need hours of stream recovery and don't want to build backfill or add a persistent streaming service;
- your app depends on DAS, `getTransactionsForAddress` or Parsed Events;
- Sender is already tuned into your trading stack;
- Helius regions are a better fit for your servers.

A split setup is another option: standard RPC with one provider, the main gRPC stream with another, and Helius kept for long replay or Sender. It adds separate keys, limits and monitoring, and a fallback only helps if you test it regularly.

## FAQ

**Can any Solana RPC provider replace Helius?**
For standard JSON-RPC methods, usually yes, within each provider's rate limits and history coverage. Helius-specific APIs such as DAS, `getTransactionsForAddress` and Parsed Events need a provider with an equivalent API or your own indexing.

**Does Yellowstone compatibility include historical replay?**
Yellowstone defines how replay is requested (`from_slot`). Each provider sets the window size, which ranges from about 100 slots to 48 hours in this comparison. Triton Fumarole adds a separate 4-day persistent cache.

**How do I avoid missing events during a migration?**
Run the new stream in parallel, store checkpoints together with events, group events by `(slot, bank_id)`, deduplicate on an event key such as the transaction signature and test reconnects with a deliberate outage before switching.

## Next steps

For workloads involving replay, parsing, shred delivery or transaction routing, compare the engineering effort alongside each provider's subscription cost. For standard RPC and compatible Yellowstone subscriptions, migration generally involves endpoint configuration, filter compatibility and testing.

- For standard Solana reads: [Explore Supanode Solana RPC](https://supanode.xyz/services/solana/rpc)
- For filtered streams: [Explore Supanode Yellowstone gRPC](https://supanode.xyz/services/solana/grpc)
- For transaction submission: [Explore Supanode TPU Sender](https://supanode.xyz/services/solana/tpu-sender)

More comparisons: [Solana RPC infrastructure guide](/blog/solana-rpc-infrastructure-guide), [best Solana RPC providers](/blog/best-solana-rpc-providers), [best Solana gRPC providers](/blog/best-solana-grpc-providers), [Solana ShredStream providers](/blog/solana-shredstream-providers).
