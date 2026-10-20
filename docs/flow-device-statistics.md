# Flow Device Statistics

*Contributed by Espinosa (SE).*

## Purpose

> **Purpose:** Ranks flow exporters by the number of flows.
>
> **Value:** Identify top exporters and help size the solution.

## What this answers

"Which devices are generating the most flow records?" A device-centric ranking, complementary
to Flow Overview's protocol/talker view — useful when you already suspect a specific box
rather than a specific traffic pattern.

## Value to a customer

Flow record volume per device is a cheap proxy for "how busy is this box's flow export,"
useful both for capacity conversations and for spotting a device that's suddenly exporting
far more (or far less) than normal.

## What's in it

| Panel | Shows |
|---|---|
| Top devices by flow count (pie) | Top 10 devices, by total flow count |
| Top devices by flow count (table) | Top N (configurable) devices, sortable |

A **Device** filter (multi-select, defaults to "All") narrows either panel to specific
devices.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-device-statistics`
- file: `dashboards/flow-device-statistics.json`
