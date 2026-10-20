# Flow Overview

*Contributed by Espinosa (SE).*

## Purpose

> **Purpose:** Ranks protocols, ToS and talkers by traffic volume.
>
> **Value:** Identify situations of high consumption in your network

## What this answers

"What's actually moving on the network right now — which protocols, which hosts, which
traffic class?" A single-glance traffic overview: no filters to set, no entity to pick first.

## Value to a customer

This is the dashboard you open first, before drilling into anything specific. It answers
"is anything unusual happening" without requiring the viewer to already know what device or
conversation to look at — six panels (3 pie charts + their matching tables) covering Top
Protocols, Top Talkers, and Top Type-of-Service, each over a configurable Top-N and a
standard Grafana time-range picker.

## What's in it

| Panel | Shows |
|---|---|
| Top Protocols (pie + table) | Byte volume by protocol (`UDP-6881`, `ICMP`, `https`, ...) |
| Top Talkers (pie + table) | Byte volume by source IP |
| Top ToS (pie + table) | Byte volume by Type-of-Service marking |

Two Top-N constants (`_TopPieCharts`, `_Top`) control how many slices/rows show — editable
in the dashboard, no code change needed.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-overview`
- file: `dashboards/flow-overview.json`
