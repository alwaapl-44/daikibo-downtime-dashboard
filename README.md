# Daikibo Down-Time Analytics Dashboard

A modern, dark + gold themed analytics dashboard built on top of the Daikibo Industrial telemetry dataset (May 2021). It answers two operations questions:

1. **In which factory did machines break the most?**
2. **Which machines broke most often in that factory?**

![Dashboard preview](screenshots/dashboard_hi.png)

## Dataset

- 4 factories — Meiyo (Tokyo), Seiko (Osaka), Berlin, Shenzhen
- 9 machine types per factory
- 1 message every 10 minutes for the whole month of May 2021
- 160,704 telemetry messages in total

Each unhealthy message represents **10 minutes of downtime** since the previous message. This is encoded as the `Unhealthy` measure used everywhere in the dashboard.

## Findings

| Factory | Down Time | Top Driver |
|---------|----------:|------------|
| **Seiko (Osaka)** | **480 min** | LaserWelder (480) |
| Shenzhen | 420 min | LaserCutter (390) |
| Meiyo (Tokyo) | 110 min | HeavyDutyDrill (70), LaserCutter (40) |
| Berlin | 20 min | Furnace (20) |

- Total fleet downtime: **1,030 min (17.2 hrs)** over the month
- Fleet uptime: **99.94%**
- Worst factory: **Seiko (Osaka)** — every minute of its downtime came from a single LaserWelder

## Project layout

```
.
├── daikibo-telemetry-data.json   # Raw telemetry (61 MB, May 2021)
├── process_data.py               # Aggregation pipeline → data.json
├── data.json                     # Pre-aggregated metrics consumed by the dashboard
├── dashboard.html                # Self-contained dashboard (open in any browser)
└── screenshots/
    ├── dashboard.png             # 1x screenshot
    └── dashboard_hi.png          # 2x screenshot
```

## Run it

### 1. Re-generate the aggregated metrics (optional)

```bash
python process_data.py
```

This reads `daikibo-telemetry-data.json`, computes downtime per factory and per device type, and writes `data.json`.

### 2. Open the dashboard

Just open `dashboard.html` in any modern browser. No build step, no server.

The left chart is a filter — click any factory bar and the right chart updates to show only the machines that broke in that factory.

## Tech

- Vanilla HTML / CSS / JS
- [Chart.js 4.4](https://www.chartjs.org/) for the charts
- Inter + Playfair Display from Google Fonts
- Python 3 standard library for the aggregation pipeline (no third-party deps)

## License

MIT
