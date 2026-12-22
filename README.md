<div align="center">

<img src="./assets/banner-flora.svg" alt="Noctua Niri — Wayland Desktop Suite" width="100%" />

<br/><br/>

[![License: MIT](https://img.shields.io/badge/license-MIT-511c28?style=flat-square&logo=opensourceinitiative&logoColor=f5ebdf)](LICENSE)
[![Wayland](https://img.shields.io/badge/compositor-Niri%20%2F%20Wayland-6b2838?style=flat-square&logo=linux&logoColor=f5ebdf)](https://github.com/YaLTeR/niri)
[![QML](https://img.shields.io/badge/shell-Quickshell%20%2F%20QML-84374a?style=flat-square&logo=qt&logoColor=f5ebdf)](https://quickshell.outfoxxed.me/)

</div>

---

A modular desktop configuration and native QML shell suite built for the **[Niri](https://github.com/YaLTeR/niri)** scrollable-tiling Wayland compositor, focused on keyboard ergonomics, clean visual hierarchy, and fast local theming.

## Highlights

- **PAM Lockscreen (`swaylock`)** — Real PAM authentication backed by `swaylock` with custom Noctua / Catppuccin Mocha color tokens.
- **Notification Center (`NoctuaCenter`)** — Integrated side dashboard with persistent notification history, quick clear controls, and live system telemetry.
- **Keyboard Launcher (`NoctuaLauncher`)** — Application launcher with real icon resolution, in-memory caching, and full keyboard navigation.
- **Modular QML Shell & Live Theming** — Top bar, side dashboard, hardware OSD, power menu, notifications, and lockscreen wired to JSON-based theme hot-reload.

## Quick Start

```bash
git clone https://github.com/NoctuaCoder/noctua-niri.git
cd noctua-niri
chmod +x install.sh
./install.sh
```

> Review `install.sh` before running if you already maintain custom Niri or Quickshell configurations.

## License

Distributed under the [MIT License](LICENSE).
