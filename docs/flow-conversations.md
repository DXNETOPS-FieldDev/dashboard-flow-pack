# Flow Conversations

*Contributed by Espinosa (SE).*

## Purpose

> **Purpose:** Filters individual conversations.
>
> **Value:** Identify individual conversations and their contribution to the bandwidth consumption

## What this answers

"Show me the individual conversations matching these criteria" — the most detailed of the
six dashboards, with eight independent filters (host, source/destination IP and port,
protocol, ToS, device) and a drill-down into one conversation's latency/loss/jitter history.

## Value to a customer

Where the other five dashboards answer "what's the pattern," this one answers "show me the
actual rows" — the tool you reach for once you know roughly what you're looking for and need
the specific conversation(s).

## What's in it

| Panel | Shows |
|---|---|
| Top Protocols / Top Talkers (pie) | Byte volume, scoped by the current filter selection |
| Top Conversations by volume (table) | Individual conversations, filterable, sortable |
| Conversation detail (latency/loss/jitter) | Time series for one selected conversation |

## ⚠️ Known limitation — read before relying on the top 3 panels

**The 8 filters are ANDed together, and each defaults to "All."** In practice this means all
eight need to be pinned to specific values simultaneously before the Top Protocols / Top
Talkers / Top Conversations panels show anything — leaving even one on "All" (the default)
returns an empty result, not "everything." This is *not* a crash and *not* garbage data — you
will see an honest, empty "No data," never an error — but it means these three panels don't
work as "narrow one filter at a time," which is the natural way to use them.

**The conversation-detail panel at the bottom is unaffected** and works as expected once you
have a specific conversation's identifiers (typically reached by clicking through from one of
this dashboard's own tables, or from Flow Overview/Top Talkers).

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-conversations`
- file: `dashboards/flow-conversations.json`
