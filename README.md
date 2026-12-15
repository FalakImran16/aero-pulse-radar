# AERO-PULSE // Live Global Flight & Airspace Radar

A real-time aviation telemetry and airspace monitoring dashboard built with **HTML5**, **Tailwind CSS**, **JavaScript (ES6+)**, **Leaflet.js**, and **Chart.js**, powered by the **OpenSky Network Public ADS-B API**.

## Features
- **Continuous Live Data Retrieval:** Automatically sweeps live aircraft state vectors every 15 seconds using `fetch()` and `async/await` (no API key required).
- **Interactive Radar Map:** Displays real-time aircraft coordinates, directional heading rotation, and altitude color-coding across 5 global airspace sectors.
- **Target Telemetry Inspector:** Click any aircraft on the map or table to inspect its ICAO24 hex code, origin country, barometric altitude, ground speed, heading, and vertical climb/descent rate.
- **Multi-Criteria Filtering:** Filter flights by airspace sector, flight phase (`Airborne`, `Climbing`, `Descending`, `On Ground`), altitude band, or live search by Callsign/ICAO/Country.
- **Live Analytics:** Real-time bar and doughnut charts visualizing top origin countries and flight level distributions.