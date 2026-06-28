# 🛡️ Cyber Threat Chronicle

**An immersive, scroll‑driven editorial landing page that visualizes global cyber threat intelligence.**  
Built with pure HTML, CSS, and JavaScript — no frameworks, no dark panels, no ordinary dashboards.

<img width="1351" height="768" alt="CS1" src="https://github.com/user-attachments/assets/fabb462a-f441-4d46-8337-ade47e702a48" />
<img width="1351" height="552" alt="CS2" src="https://github.com/user-attachments/assets/08cfa045-c263-44c9-9c30-1183a8e83281" />
<img width="1343" height="765" alt="CS3" src="https://github.com/user-attachments/assets/77eaaf20-1b4c-4979-b8d5-31c37b662ecf" />
<img width="1350" height="768" alt="CS4" src="https://github.com/user-attachments/assets/df85c3da-ded8-4c90-82a3-3c3a9a7b8f32" />
<img width="1348" height="762" alt="CS5" src="https://github.com/user-attachments/assets/720f095d-eff9-4df6-95ac-b8f5fb6da117" />
<img width="1344" height="765" alt="CS6" src="https://github.com/user-attachments/assets/96b82a78-43f8-4beb-b49d-eaee49ace61d" />
<img width="1345" height="694" alt="CS7" src="https://github.com/user-attachments/assets/5e5b28ce-9477-4480-b9b2-b3fb2deb60d4" />

---

## 🌐 Live Demo

https://github.com/user-attachments/assets/08caba5f-d283-4558-b770-72bc01a3bf3c

---

## ✨ Features

- **Animated global attack counter** — live ticker in the hero section.
- **The Scale** — 4 large animated stats (attacks, countries, vectors, downtime).
- **Interactive Threat Map** — Leaflet map with pulsing origin points, curved lines, and hover tooltips (no blue tiles).
- **Attack Type Breakdown** — Asymmetric donut + bar chart powered by Chart.js.
- **Real‑Time Threat Feed** — 25 simulated attack cards with staggered scroll animations and detailed modal views.
- **Security Score Gauge** — SVG circular gauge with gradient animation.
- **Fake Terminal Widget** — Typewriter effect simulating threat scans.
- **Easter Egg** — Press `T` to toggle "Threat Mode" (red palette + shake).
- **Responsive** — Optimised for tablet and desktop.

---

## 🧩 Technologies Used

- **HTML5** (semantic structure)
- **CSS3** (custom properties, `clip-path`, `skew()`, asymmetric grids, no blue/black/neon palette)
- **Vanilla JavaScript** (Intersection Observer, requestAnimationFrame, Chart.js, Leaflet.js)
- **CDN Libraries**  
  - [Chart.js](https://www.chartjs.org/) – data visualisation  
  - [Leaflet.js](https://leafletjs.com/) – interactive maps  
  - [Font Awesome](https://fontawesome.com/) – icons

---

## 🚀 How to Run Locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. No build step, no server required.

---

## 📂 Project Structure

cyber-threat-chronicle/
|
├── index.html # Complete application (HTML + CSS + JS)
|
└── README.md

---

## 🎨 Design Philosophy

This project is **not a dashboard**. It is an **editorial‑style narrative** that walks users through the scale, origin, and impact of global cyber threats.  
Strict design constraints were followed:

- No pure black, no blue, no neon.
- Only warm cream backgrounds (`#FFFBF5`) with coral, peach, and teal accents.
- No rectangles — all sections use `clip-path: polygon()` for slanted edges.
- Typography hierarchy: Bebas Neue (headlines), Playfair Display (subheadings), Space Grotesk (body), JetBrains Mono (code).

---

## 🗺️ Data Source

All attack data is **client‑side simulated** — generated from 25 realistic objects with random IPs, timestamps, severity levels, and global city coordinates.

---

## 📜 License

MIT License — feel free to use, modify, and share.

---

## 🙌 Acknowledgements

- Built as part of the **GTU SBTP - 2026** program.
- Inspiration from cybersecurity threat maps and editorial magazine layouts.
