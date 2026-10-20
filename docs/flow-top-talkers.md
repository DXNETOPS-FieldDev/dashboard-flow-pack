# Flow Top Talkers

*Contributed by Espinosa (SE).*

## Purpose

> **Purpose:** Classifies top talkers as clients or servers.
>
> **Value:** Identify source of high consumptions (clients) and overloaded targets (servers)

## What this answers

"Who's using the most bandwidth, on both ends of the conversation?" Splits the question in
two: which internal clients are sending the most, and which servers are receiving the most —
so a client-side flood and a hot server show up as two different symptoms, not one blur.

## Value to a customer

Bandwidth-hog investigations usually start as "someone said the network is slow." This
dashboard turns that into two ranked lists in one screen — no need to already know which
device to look at.

## What's in it

| Panel | Shows |
|---|---|
| Top Clients (pie + table) | Byte volume by client IP, sent to servers |
| Top Servers (pie + table) | Byte volume by server IP:port, received from clients |

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `dp-flow-top-talkers`
- file: `dashboards/flow-top-talkers.json`
