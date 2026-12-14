# AquaMind

Water quality management for whiteleg shrimp ponds. Lightweight, offline-capable, and built for the field.

**Platform:** Web PWA + Android (Trusted Web Activity) · **Latest APK:** [Releases](../../releases)

[🇮🇩 Bahasa Indonesia](README.md) · 🇬🇧 English

---

## What is AquaMind?

AquaMind helps shrimp farmers record daily pond measurements, automatically compute water quality and risk indices, track trends, and generate period reports for clients or management.

It is designed for pond-side use: phone screens, bright sunlight, wet hands, and unreliable networks.

---

## Screens

| Summary | Monitoring |
|---|---|
| <img src="docs/screenshots/ringkasan.png" width="320" alt="AquaMind summary screen"> | <img src="docs/screenshots/monitoring.png" width="320" alt="AquaMind monitoring screen"> |

| Data Entry | Reports |
|---|---|
| <img src="docs/screenshots/input-data.png" width="320" alt="AquaMind data entry screen"> | <img src="docs/screenshots/laporan.png" width="320" alt="AquaMind reports screen"> |

### Monitoring & Intelligence visuals

| Monitoring · DOC hero | Monitoring · parameter charts |
|---|---|
| <img src="docs/screenshots/monitoring-hero.png" width="320" alt="Monitoring with DOC selector"> | <img src="docs/screenshots/monitoring-param-charts.png" width="320" alt="Monitoring parameter charts"> |

| Pond comparison | Dual-axis per DOC |
|---|---|
| <img src="docs/screenshots/monitoring-compare.png" width="320" alt="Pond comparison"> | <img src="docs/screenshots/monitoring-dual.png" width="320" alt="Dual-axis per DOC"> |

| Intelligence · Interaction cluster |
|---|
| <img src="docs/screenshots/intelligence-cluster.png" width="320" alt="Interaction cluster and biological constraint"> |

---

## Features

### Daily operations
- Daily reading entry: DO, morning/evening pH, ORP, turbidity, brightness, temperature, salinity, feed, water exchange, and weekly parameters.
- Automatic **WQI**, **PI/RI**, **WE%**, **master alert**, and water-exchange recommendations.
- Early warnings when parameters move toward risky ranges.
- Per-parameter monitoring with trend charts, pond comparison, and anomaly filters.
- Dashboard summary: farm status, attention priorities, risk map, alert timeline.
- Data history with a DOC navigator, filters, and XLSX export.

### Data & reporting
- Excel/CSV import for historical or running cycles, with validation and conflict resolution.
- Client-ready period reports with KPIs, heatmaps, statistics, anomalies, and automatic highlights.
- A4 PDF export (portrait/landscape) with preview, watermark, and signatures.
- Full backup, verification, and restore.

### Access & scale
- Roles: **Admin (full)**, **Latest-cycle input (latest)**, and **View-only (viewer)**.
- Multi-farm: one account can access several farms with different roles.
- Access rules are enforced server-side (Firestore rules), not just in the UI.

### Availability
- Offline-first PWA: after the first load the app keeps working without a network and syncs when online.
- Android APK for direct distribution (no Play Store).

---

## Why AquaMind

- **Offline-first.** Keep entering and reading data when the pond network is weak.
- **Lightweight.** No heavy framework; fast on mid-range phones.
- **Automatic calculations.** No manual WQI/RI/WEI math.
- **Multi-pond & multi-farm.** One account can manage several farms.
- **Report-ready.** A4 PDFs for clients and management.
- **Clear roles.** Viewers cannot change data, and the server enforces it too.
- **Your own data.** Runs on the operator's Firebase, not a third-party platform.

---

## Download the APK

1. Open [Releases](../../releases).
2. Download the latest APK.
3. On the phone, allow **Install unknown apps** for the downloading app.
4. Install and open.

The APK loads the latest web content, so app fixes arrive without reinstalling the APK.

**Verify your download:** the SHA256 of the latest APK is available in `apk/latest.json` inside the running app and in the release notes.

---

## User roles

| Role | Capabilities |
|---|---|
| Full / Admin | Read and write all data, pond & cycle settings, backup/restore |
| Latest | Enter readings for the active cycle; no settings |
| Viewer | Read-only access to permitted farms |

---

## Technology

- Plain HTML, CSS, and JavaScript (no framework)
- Firebase Authentication, Cloud Firestore, Firebase Hosting
- Service worker for app-shell caching and offline mode
- Android Trusted Web Activity (Bubblewrap)
- Lightweight design system with consistent color, typography, and component tokens

---

## Privacy & security notes

- Data is stored in the operator's Cloud Firestore and governed by per-farm access rules.
- The APK is distributed directly. Android still verifies the signature at install time.
- Never share the keystore, service account, or other credentials.

---

## License

Proprietary. All rights reserved. See `LICENSE` in the application repository. Copying, distribution, or reverse engineering without written permission is prohibited.

---

## Contact

- GitHub: [@asahed1](https://github.com/asahed1)
- WhatsApp: [+62 857-5535-9592](https://wa.me/6285755359592)

---

## Disclaimer

AquaMind is a decision-support tool. Its analytics and recommendations do not replace the judgment of technicians, veterinarians, or water-quality specialists.
