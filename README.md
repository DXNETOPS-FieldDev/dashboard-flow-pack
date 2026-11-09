# NetOps Flow Analytics Pack

NetFlow/IPFIX traffic analysis dashboards for DX NetOps Performance Center flow data (OData4), via the Infinity datasource.

> **Generated repository.** This repo is built by [netops-dashboard-factory](https://github.com/DXNETOPS-FieldDev/netops-dashboard-factory) from curated dashboards in netops-dashboard-studio. Do not edit it directly — changes are overwritten on the next release. Open an issue instead.

**Version:** 2.0.1 · **Targets:** enterprise, portal · **Technologies:** netflow, pc-odata4

## Dashboards

| Dashboard | Screenshot | Description |
|---|---|---|
| [Overview](docs/flow-overview.md) | [View](docs/Dashboard-Gallery.md#flow-overview) | Ranks protocols, ToS and talkers by volume — spot high consumption |
| [Top Talkers](docs/flow-top-talkers.md) | [View](docs/Dashboard-Gallery.md#flow-top-talkers) | Splits talkers into clients and servers — sources vs overloaded targets |
| [Protocol analysis](docs/flow-protocol-analysis.md) | [View](docs/Dashboard-Gallery.md#flow-protocol-analysis) | Heat map of volume and flows per protocol — traffic patterns and peak hours |
| [Conversations](docs/flow-conversations.md) | [View](docs/Dashboard-Gallery.md#flow-conversations) | Filters individual conversations — each one's contribution to bandwidth |
| [Flow statistics](docs/flow-device-statistics.md) | [View](docs/Dashboard-Gallery.md#flow-device-statistics) | Ranks flow exporters by number of flows — top exporters, and sizing the solution |
| [Interface](docs/flow-interface.md) | [View](docs/Dashboard-Gallery.md#flow-interface) | Which protocols fill one interface, inbound and outbound, over time |

Each dashboard links to its guide in [`docs/`](docs/); the importable JSON is in [`dashboards/`](dashboards/).

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Verified with

| Component | NetOps Portal (embedded Grafana) | Enterprise Grafana |
|---|---|---|
| Pack | 2.0.1 | 2.0.1 |
| DX NetOps | 25.4.12 | 25.4.12 |
| Grafana | 12.4.2 | 12.4.12 |
| Infinity plugin (`yesoreyeram-infinity-datasource`) | 3.6.0 | 4.1.1 |

Verified:

- **NetOps Portal (embedded Grafana)** (2026-11-09): install, rendering, data, links between dashboards, drill-down to Performance Center, embedded view and re-install.
- **Enterprise Grafana** (2026-11-09): install with deploy.py, rendering, data, links between dashboards, drill-down to Performance Center and re-install.

## Known limitations

- Flow byte totals are summed as `Bytes mul 1.0 with sum`. The OData4 `Bytes` property is a 32-bit integer, so a plain sum wraps negative above 2 GiB; the dashboards avoid that, but any other client of the API can still get wrong totals.
- Performance Center keeps only about one hour of raw flow history (`defaultRateTimeIntervalSecs`, default 3600), so a time range wider than that shows only the last hour.
- Tested on DX NetOps 25.4.12 (NetOps Portal Grafana 12.4.2, Enterprise Grafana 12.4.12). Other versions are untested.

## Install

Download the latest release zip (or clone this repo), then pick your target.

Both targets use the same datasource map: each `${DS_*}` input mapped to a datasource **name**
(or uid) that exists on the target Grafana. Start from the example:

```sh
cp deploy/datasource-map.example.json datasource-map.json   # edit the values (NetOps Portal only)
```

### Enterprise Grafana

Needs the Infinity plugin, an Infinity datasource for Performance Center whose URL ends at
`/pc/odata4/api`, and a Grafana user or service-account token with Editor (or Admin) rights.
Python 3.9+, no extra packages.

```sh
export GRAFANA_URL=https://grafana.example.com/grafana   # include any sub-path
export GRAFANA_SERVICE_ACCOUNT_TOKEN=glsa_...           # or GRAFANA_USER + GRAFANA_PASSWORD
python3 deploy/deploy.py --check      # preflight: Grafana, plugin, datasource — changes nothing
python3 deploy/deploy.py              # install
```

That's all when the Grafana has exactly one matching datasource. The installer picks it, and points
drill-downs to Performance Center at the same host. Options:

- `--datasource "<name>"`: use this datasource when there is more than one.
- `--pc-url https://<portal-host>[:port]`: send drill-downs to a different Portal address than the
  datasource's host, e.g. when the datasource uses an internal hostname.
- `--dry-run`: print the plan without changing anything.

Re-running is safe: folders are reused and dashboards are overwritten by uid. The folder tree comes
from `deploy/folder-map.json`.

Manual alternative: Grafana UI → Dashboards → New → Import → upload a file from `dashboards/`. Grafana
prompts for each `${DS_*}` input. With a manual import, drill-downs to Performance Center only work
after you set the hidden `pc_url` variable (Dashboard settings → Variables) to your Portal base URL.

### NetOps Portal (Grafana on NODE)

The installer is included in this repository: `deploy/portal/netops-dashboard-util.sh`. It needs `bash`, `curl`
and `python3`, and network access to the Portal. Run everything from the folder you unzipped (or cloned):

```sh
# 1. The Portal connection. Edit the new file: set TARGET_TYPE=netops-grafana, PORTAL_HOST, PORTAL_USER and
#    PORTAL_PASSWORD (and PORTAL_PORT / SSO_PORT if your Portal doesn't use 8182 / 8382).
cp deploy/portal/dashboard-connection.properties.example dashboard-connection.properties

# 2. The datasource map (the same file the Enterprise steps use): name the Portal datasource to map to.
cp deploy/datasource-map.example.json datasource-map.json    # edit the value

# 3. Check the connection, then install.
deploy/portal/netops-dashboard-util.sh --batch list
DATASOURCE_MAP_FILE=datasource-map.json deploy/portal/netops-dashboard-util.sh --batch import \
  deploy/folder-map.json dashboards

# 4. When you are done, end the session.
deploy/portal/netops-dashboard-util.sh logout
```

The installer reads `deploy/folder-map.json` + `dashboards/` and remaps `"${DS_PC_ODATA4}"` using your map.
NetOps Portal's built-in "NetOps OData for Default Tenant" datasource is the one to map to. Re-running is safe:
dashboards are updated in place. `dashboard-connection.properties` holds your password; it is git-ignored.
Edit the existing lines of that file (don't add a second copy of a setting), and don't also export the same
`PORTAL_*` variables in your shell: the installer then stops with exit code 1 and prints nothing.
The installer's own manual is `deploy/portal/README.md`.

## Repository layout

```
pack.json                           resolved manifest (dashboards, requirements, source commit)
dashboards/<slug>.json              dashboard JSON with ${DS_*} inputs
deploy/folder-map.json              folder tree (used by deploy.py and the Portal installer)
deploy/datasource-map.example.json  datasource map template
deploy/deploy.py                    Enterprise Grafana installer
deploy/portal/                      NetOps Portal installer (netops-dashboard-util.sh), config example and manual
docs/<slug>.md                      per-dashboard guide
docs/Dashboard-Gallery.md           screenshots and descriptions
docs/screenshots/<slug>.png         dashboard screenshots
```

## License

See [LICENSE](LICENSE).

## Support

Open an issue on this repository.
