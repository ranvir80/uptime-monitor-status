<div align="center">

# 📡 Ranvir Status — Public Status Snapshot

**Live automated status feed powering [status.ranvirdev.dpdns.org](https://status.ranvirdev.dpdns.org) • Built by [Ranvir Pardeshi](https://ranvirpardeshi.vercel.app)**

![System Status](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Franvir80%2Fuptime-monitor-status%2Fmain%2Fstatus.json&query=%24.status&label=System%20Status&style=for-the-badge&color=10B981)
![24h Uptime](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Franvir80%2Fuptime-monitor-status%2Fmain%2Fstatus.json&query=%24.overall_uptime.h24&suffix=%25&label=24h%20Uptime&style=for-the-badge&color=3B82F6)
![Monitors Up](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Franvir80%2Fuptime-monitor-status%2Fmain%2Fstatus.json&query=%24.counts.up&label=Monitors%20Up&style=for-the-badge&color=22C55E)
![Active Incidents](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Franvir80%2Fuptime-monitor-status%2Fmain%2Fstatus.json&query=%24.counts.active_incidents&label=Active%20Incidents&style=for-the-badge&color=F59E0B)

<br />

[![Live Status Page](https://img.shields.io/badge/🌐%20Status%20Page-status.ranvirdev.dpdns.org-10B981?style=flat-square)](https://status.ranvirdev.dpdns.org)
[![Portfolio](https://img.shields.io/badge/👨‍💻%20Portfolio-ranvirpardeshi.vercel.app-6366F1?style=flat-square)](https://ranvirpardeshi.vercel.app)
[![Raw JSON](https://img.shields.io/badge/📄%20Feed-status.json-111827?style=flat-square)](https://raw.githubusercontent.com/ranvir80/uptime-monitor-status/main/status.json)
[![jsDelivr CDN](https://img.shields.io/badge/⚡%20CDN-jsDelivr-FF5627?style=flat-square)](https://cdn.jsdelivr.net/gh/ranvir80/uptime-monitor-status@main/status.json)

</div>

---

## ✨ About This Repository

This repository holds **`status.json`** (`schema_version: 2`) — the event-driven public status snapshot that powers **[status.ranvirdev.dpdns.org](https://status.ranvirdev.dpdns.org)**.

- 📊 **Live Badges Above** — Dynamically read `status.json` in real time.
- 🔒 **Privacy-First** — Private endpoints keep `"url": null` and omit internal hostnames from public incident logs.
- ⚡ **Event-Driven Commits** — Updates automatically whenever service state changes, incidents open/resolve, or maintenance windows change.

---

## 🏗️ How It Works

```mermaid
flowchart LR
    MON["⏱️ Automated Checks<br/>(Every 5 min)"] --> ENGINE["⚡ Status Engine"]
    ENGINE -->|State Change / Incident| JSON["📦 status.json<br/>(This Repo)"]
    JSON --> PAGE["🌐 Live Status Page<br/>status.ranvirdev.dpdns.org"]
```

---

## 🖥️ Publicly Tracked Services

| Service | Group | Status Page | Endpoint Visibility |
| :--- | :--- | :--- | :--- |
| **Portfolio Website** | `Web & Portfolio` | [View Live →](https://status.ranvirdev.dpdns.org) | 🌐 Public ([ranvirpardeshi.vercel.app](https://ranvirpardeshi.vercel.app)) |
| **Deploy Engine** | `Core Infrastructure` | [View Live →](https://status.ranvirdev.dpdns.org) | 🔒 Hidden (`url: null`) |
| **Vajra Discord Bot** | `Bots & Services` | [View Live →](https://status.ranvirdev.dpdns.org) | 🔒 Hidden (`url: null`) |

---

## 🔌 Using `status.json`

<details>
<summary><b>⚡ JavaScript / TypeScript</b></summary>

```ts
const res = await fetch(
  "https://raw.githubusercontent.com/ranvir80/uptime-monitor-status/main/status.json",
  { cache: "no-cache" }
);
const data = await res.json();

console.log(data.status, data.overall_uptime.h24);
```

</details>

<details>
<summary><b>🐚 cURL / Terminal</b></summary>

```bash
curl -s https://raw.githubusercontent.com/ranvir80/uptime-monitor-status/main/status.json | jq '{status, counts, overall_uptime}'
```

</details>

<details>
<summary><b>📦 Snapshot Structure (<code>schema_version: 2</code>)</b></summary>

| Field | Contents |
| :--- | :--- |
| `status` | `operational` · `degraded` · `major_outage` · `maintenance` |
| `counts` | Counts of `up`, `down`, `maintenance`, `unknown`, `active_incidents` |
| `overall_uptime` | Global uptime % for `h24`, `d7`, `d30`, `d90`, `y365`, `all_time` |
| `monitors[]` | Per-service status, `uptime`, `latency_summary`, `bars` (`d90`, `y365`), and `series` charts |
| `active_incidents[]` | Currently open public incidents with `updates[]` timelines |
| `recent_incidents[]` | 90-day incident history with duration & resolution notes |
| `recent_events[]` | Derived timeline of `down`, `recovery`, `incident_update`, and `maintenance` events |
| `active_maintenances[]` | Active & upcoming scheduled maintenance windows |

</details>

---

<div align="center">

**[🌐 Visit Live Status Page](https://status.ranvirdev.dpdns.org)** • **[👨‍💻 Ranvir Pardeshi](https://ranvirpardeshi.vercel.app)**

</div>
