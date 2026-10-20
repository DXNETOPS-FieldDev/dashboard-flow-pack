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

## Using the dashboard

- **Filters:** every filter starts at **All**, which means no filter. Narrow by any combination; the
  pie charts and the table follow.
- **Conversations** are listed by name: `source → destination:port (protocol)`. A source or
  destination port is left out when Performance Center reports it as unknown.
- **Conversation trend (bottom panel):** opens on the **busiest conversation** that matches your
  filters, and its title says *Busiest conversation (default)*. Click a conversation name in the
  table to show that one instead (*Selected conversation*). To go back, open the link icon next to
  the panel title and choose **Back to busiest conversation**.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-conversations`
- file: `dashboards/flow-conversations.json`
