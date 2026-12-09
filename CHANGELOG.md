# Changelog

## 2.0.5 — 2026-12-09

- The dashboards' top-level folder is now named with a "(Pack)" suffix (for example "NetOps Flow2 (Pack)"), so pack dashboards are easy to tell from other dashboards in Grafana. The LICENSE file is now the plain MIT text, so GitHub recognizes it, and the README notes that the bundled importer is not covered by it. Nothing else changed. If you installed the previous version, the installer creates the new folder; you can delete the old, now unused folder.
- Built from netops-dashboard-studio `9b70f54`.
- Dashboards: flow-overview, flow-top-talkers, flow-protocol-analysis, flow-conversations, flow-device-statistics, flow-interface.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-12-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-12-09).

## 2.0.4 — 2026-12-09

- The pack now carries the MIT License (the license file was a placeholder). Nothing else changed: the dashboards and the installers are the same as in the previous version.
- Built from netops-dashboard-studio `9b70f54`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-12-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-12-09).

## 2.0.3 — 2026-12-08

- The README now has a "Create the datasource" section, with the settings to enter, and tells you to keep every dashboard's UID unchanged (links between dashboards depend on it).
- Installer update: the Enterprise installer never reuses a datasource that already serves another input, and supports optional datasources (this pack has none).
- Built from netops-dashboard-studio `9b70f54`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-12-08).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-12-08).

## 2.0.2 — 2026-11-09

- Enterprise install is one command, `python3 deploy/deploy.py`, which asks for the Grafana address and a token (or user and password).
- The Grafana address can be just the host: the `/grafana` sub-path is found automatically.
- Failed checks (wrong credentials, unreachable host, TLS) now say what to do instead of showing a traceback.
- Built from netops-dashboard-studio `9b70f54`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-11-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-11-09).

## 2.0.1 — 2026-11-09

- Portal install: the importer (netops-dashboard-util) is now bundled in deploy/portal/, with step-by-step instructions that need nothing from an internal server.
- Built from netops-dashboard-studio `9b70f54`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-11-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-11-09).

## 2.0.0 — 2026-11-09

- Built from netops-dashboard-studio `9b70f54`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-11-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-11-09).

## 1.1.3 — 2026-10-20

- Enterprise install needs no options when the Grafana has one matching Performance Center datasource: deploy.py picks it and points drill-downs at its host. Use --datasource or --pc-url to override.
- deploy.py refuses a datasource whose URL does not end at /pc/odata4/api, with instructions, instead of installing dashboards that error.
- Built from netops-dashboard-studio `fc4187b`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-10-20).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.1.2 — 2026-10-20

- Verified on Enterprise Grafana as well as NetOps Portal; "Verified with" lists both.
- deploy/deploy.py accepts GRAFANA_USER / GRAFANA_PASSWORD as an alternative to a service-account token.
- Built from netops-dashboard-studio `fc4187b`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, Infinity 4.1.1 (2026-10-20).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.1.1 — 2026-10-20

- Flow Conversations guide: describes the new filters, conversation names and trend panel; removes the outdated "Known limitation".
- Built from netops-dashboard-studio `fc4187b`.
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.1.0 — 2026-10-20

- Flow Conversations: conversations are shown by name (source → destination:port (protocol)) instead of an internal ID.
- Flow Conversations: "All" in a filter now means no filter, so drill-downs (e.g. a protocol from Flow Overview) show all matching traffic.
- Flow Conversations: the trend panel opens on the busiest conversation and says so; click a conversation to show it, and use "Back to busiest conversation" on the panel to reset.
- Links between dashboards keep the time range you are looking at.
- Built from netops-dashboard-studio `fc4187b`.
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.0.3 — 2026-10-20

- Dashboards table links each dashboard to its guide.
- Built from netops-dashboard-studio `fc4187b`.
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.0.2 — 2026-10-20

- Dashboards table in the README now shows each dashboard with a screenshot link and description.
- New dashboard gallery (docs/Dashboard-Gallery.md) with a screenshot of every dashboard.
- Built from netops-dashboard-studio `fc4187b`.
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.0.1 — 2026-10-20

- Fix the NetOps Portal install instructions: netops-dashboard-util cannot import a GitHub tag tarball URL. Use the release zip (this version) or the repository URL (latest).
- Built from netops-dashboard-studio `fc4187b`.
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).

## 1.0.0 — 2026-10-20

- Built from netops-dashboard-studio `fc4187b`.
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, Infinity 3.6.0 (2026-10-20).
