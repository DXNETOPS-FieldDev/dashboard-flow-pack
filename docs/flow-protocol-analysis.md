# Flow Protocol Analysis

*Contributed by Espinosa (SE).*

## Purpose

> **Purpose:** Represents a heat map of traffic volume and flows per protocol(s).
>
> **Value:** Identify traffic patterns and peak hours

## What this answers

"For one specific protocol, what does its traffic and flow-count pattern look like over
time?" A drill-down, not an overview — pick a protocol, see when it spikes.

## Value to a customer

Once Flow Overview or Top Talkers points at a suspicious protocol, this is where you
confirm it: two heatmaps (byte traffic, and flow count) over time, at whatever resolution
the time range implies. Useful for "is this a steady background hum or a burst," which a
single Top-N number can't show.

## What's in it

| Panel | Shows |
|---|---|
| Traffic pattern for protocol X | Byte-volume heatmap over time, for the selected protocol |
| Flow pattern for protocol X | Flow-count heatmap over time, for the same protocol |

The **Protocol** picker is a live, query-resolved dropdown — populated from your own
instance's actual traffic, not a fixed list.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-protocol-analysis`
- file: `dashboards/flow-protocol-analysis.json`
