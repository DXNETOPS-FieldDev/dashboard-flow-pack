# Dashboard Gallery — NetOps Flow Analytics Pack

Every dashboard in this pack, as it renders. Linked from the table in [`README.md`](../README.md).

<a id="flow-overview"></a>
## Flow Overview

![Flow Overview screenshot](screenshots/flow-overview.png)

Entry point to the flow set: traffic over time with the filter chain the other five share.

**Answers:** Ranks protocols, ToS and talkers by volume — spot high consumption

`dp-flow-overview` · folder *NetOps Flow* · [dashboard JSON](../dashboards/flow-overview.json) · [guide](flow-overview.md)

---

<a id="flow-top-talkers"></a>
## Flow Top Talkers

![Flow Top Talkers screenshot](screenshots/flow-top-talkers.png)

Who is using the bandwidth, by source and destination.

**Answers:** Splits talkers into clients and servers — sources vs overloaded targets

`dp-flow-top-talkers` · folder *Analysis* · [dashboard JSON](../dashboards/flow-top-talkers.json) · [guide](flow-top-talkers.md)

---

<a id="flow-protocol-analysis"></a>
## Flow Protocol Analysis

![Flow Protocol Analysis screenshot](screenshots/flow-protocol-analysis.png)

Traffic split by protocol and port.

**Answers:** Heat map of volume and flows per protocol — traffic patterns and peak hours

`dp-flow-protocol-analysis` · folder *Analysis* · [dashboard JSON](../dashboards/flow-protocol-analysis.json) · [guide](flow-protocol-analysis.md)

---

<a id="flow-conversations"></a>
## Flow Conversations

![Flow Conversations screenshot](screenshots/flow-conversations.png)

Source/destination/protocol conversation detail.

**Answers:** Filters individual conversations — each one's contribution to bandwidth

`dp-flow-conversations` · folder *Analysis* · [dashboard JSON](../dashboards/flow-conversations.json) · [guide](flow-conversations.md)

---

<a id="flow-device-statistics"></a>
## Flow Device Statistics

![Flow Device Statistics screenshot](screenshots/flow-device-statistics.png)

Per-device flow volumes, with a Portal drill-down.

**Answers:** Ranks flow exporters by number of flows — top exporters, and sizing the solution

`dp-flow-device-statistics` · folder *Devices & Interfaces* · [dashboard JSON](../dashboards/flow-device-statistics.json) · [guide](flow-device-statistics.md)

---

<a id="flow-interface"></a>
## Flow Interface

![Flow Interface screenshot](screenshots/flow-interface.png)

Inbound and outbound protocol trends for one interface, scoped by a chained Device → Interface pair. Asymmetry between the two directions is the point.

`dp-flow-interface` · folder *Devices & Interfaces* · [dashboard JSON](../dashboards/flow-interface.json) · [guide](flow-interface.md)

---
