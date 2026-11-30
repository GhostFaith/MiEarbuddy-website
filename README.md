<div align="center">

  <img src="assets/images/app-icon.png" alt="MiEarbuddy Logo" width="80" height="80" style="border-radius: 18px;" />

  # MiEarbuddy — Official Website

  **The official presentation website for MiEarbuddy: the premium Windows desktop companion for Xiaomi and Redmi earbuds.**

  [![Live Demo](https://img.shields.io/badge/Live-miearbuddy.onrender.com-000000?style=for-the-badge&logo=render&logoColor=white)](https://miearbuddy.onrender.com)
  [![GitHub Repository](https://img.shields.io/badge/Companion%20App-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/GhostFaith/MiEarbuddy)
  [![License](https://img.shields.io/badge/License-MIT-0071e3?style=for-the-badge)](LICENSE)
  [![Direct Download](https://img.shields.io/badge/Download-MiEarbuddy.exe-28a745?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/GhostFaith/MiEarbuddy/releases/download/v1.0.0/MiEarbuddy.exe)

</div>

---

## 🌟 Overview

This repository contains the standalone presentation website for **[MiEarbuddy](https://github.com/GhostFaith/MiEarbuddy)**, crafted with an **Apple-inspired cinematic dark aesthetic**.

- **Pure Performance**: Built with semantic HTML5, modern CSS3 (Custom Properties, Glassmorphism, Fluid Typography), and Vanilla ES6+.
- **Bilingual Experience**: Instant switching between English (EN) and Portuguese (PT) across 100% of the site copy.
- **Interactive Visualizers**:
  - **Acoustic Waveform Canvas**: Real-time canvas simulation visualizing Active Noise Cancellation, Transparency Mode, and Off Mode soundwaves.
  - **Organic Hero Levitation**: Fluid animation where the charging case elevates dynamically to unveil the monumental title `MiEarbuddy`.
  - **Windows 11 Showcase**: Pixel-perfect native titlebar presentation matching the application's Fluent/GDI+ dark theme.
- **Instant Deployment**: Pre-configured for **Render Static Sites**, GitHub Pages, or Vercel with zero build step required.

---

## 🚀 Live Website

- **Production URL**: [https://miearbuddy.onrender.com](https://miearbuddy.onrender.com)
- **Windows Companion App**: [https://github.com/GhostFaith/MiEarbuddy](https://github.com/GhostFaith/MiEarbuddy)
- **Latest Release**: [MiEarbuddy v1.0.0](https://github.com/GhostFaith/MiEarbuddy/releases/download/v1.0.0/MiEarbuddy.exe)

---

## 📁 Repository Structure

```text
├── assets/
│   └── images/
│       ├── app-icon.png         # High-resolution application icon
│       ├── case.png             # Studio render of charging case & earbuds
│       ├── dashboard_content.png# Cropped Windows 11 application UI
│       └── ...
├── scripts/
│   ├── anc-simulator.js         # Canvas audio wave visualizer
│   ├── battery-simulator.js     # Reactive triple-cell battery widget
│   ├── i18n.js                  # Complete bilingual dictionary (EN / PT)
│   ├── main.js                  # Smooth scroll and reveal triggers
│   └── tray-simulator.js        # Interactive Windows System Tray preview
├── styles/
│   ├── animations.css           # Hardware-accelerated keyframe animations
│   ├── components.css           # Apple-style components & hero stage
│   └── main.css                 # Reset, typography & theme variables
├── index.html                   # Main presentation landing page
├── package.json                 # Optional Node/Vite development scripts
├── render.yaml                  # Render Infrastructure-as-Code Blueprint
├── serve.js                     # Zero-dependency local Node.js preview server
└── README.md
```

---

## 💻 Local Development

### Option 1: Native Node Server (No dependencies)
```bash
node serve.js
# Preview live at http://localhost:3000
```

### Option 2: Vite Dev Server
```bash
npm install
npm run dev
```

---

## 🌐 Deploy to Render

This repository is ready for 1-click deployment on [Render](https://render.com):

1. Go to **[Render Dashboard](https://dashboard.render.com)**.
2. Click **New +** → **Static Site**.
3. Connect `GhostFaith/MiEarbuddy-website`.
4. Configure:
   - **Name**: `miearbuddy`
   - **Branch**: `main`
   - **Build Command**: *(leave blank)*
   - **Publish Directory**: `./` *(or leave blank for root)*
5. Click **Create Static Site**.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
