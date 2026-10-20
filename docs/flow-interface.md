# Flow Interface

*Contributed by Espinosa (SE).*

## Purpose

> **Purpose:** Show inbound and outbound protocol trends.
>
> **Value:** Identify protocols consuming interface bandwidth.

## What this answers

"What is actually filling this link, and in which direction?" Two stacked timeseries over
`flowconversationmfs`, grouped by `(Protocol, Timestamp)` and summed on `Bytes`, split by
direction: inbound filters `flowinboundinterface/ID`, outbound `flowoutboundinterface/ID`.
Asymmetry between the two is the point — a link saturated one way and idle the other reads
very differently from one loaded both ways.

Scoped by a chained **Device → Interface** pair, so it answers the question per link rather
than per device.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-interface`
- file: `dashboards/flow-interface.json`
