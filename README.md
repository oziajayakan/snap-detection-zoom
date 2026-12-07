<div align="center">

<img src="assets/b_09_bingung.png" alt="Meet & Zoom Vanish" width="420" />

# Meet & Zoom Vanish

**A local-only Chrome Extension that replaces your webcam feed with your empty room—triggered instantly by a V-sign hand gesture, finger snap, or shortcut.**

[![Manifest V3](https://img.shields.io/badge/Manifest-V3-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/mv3/)
[![Platforms](https://img.shields.io/badge/Supports-Meet%20%7C%20Zoom%20%7C%20Localhost-00ADD8?style=for-the-badge)](https://github.com/oziajayakan/snap-detection-zoom)
[![Privacy](https://img.shields.io/badge/100%25-Local%20Inference-2ea44f?style=for-the-badge)](meet-vanish-extension/THIRD-PARTY-NOTICES.md)
[![Saweria](https://img.shields.io/badge/Support-Saweria-orange?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://saweria.co/kyokundesu)

</div>

---

## ✨ Features

- **Multi-Platform Support** — Works seamlessly on **Google Meet** (`meet.google.com`), **Zoom Web** (`*.zoom.us`), and **local web apps** (`localhost`, `127.0.0.1`).
- **Instant V-Sign Detection** — Show a **V-sign** (index & middle fingers extended, ring & pinky folded) to trigger **Vanish / Appear** immediately without holding.
- **Finger-Snap Audio Detection** — Optional local microphone transient detector to toggle with a finger snap.
- **Thanos Dust Transition** — Optional GPU-accelerated WebGL particle dissolve & reverse re-formation powered by on-device person segmentation (`selfie_segmenter.tflite`).
- **Keyboard Shortcut** — Press `Alt + Shift + V` anytime to toggle between live camera and empty room.
- **100% Private** — Runs entirely on-device using bundled MediaPipe WASM models. Zero network requests or telemetry.

---

## 📦 Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/oziajayakan/snap-detection-zoom.git
   ```
2. Open Chrome (`116+`) and go to `chrome://extensions`.
3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the `meet-vanish-extension` folder.
5. Open **Google Meet**, **Zoom Web**, or your local webcam web app and allow camera access.

---

## 🚀 Quick Start

1. Click **Capture empty room** in the floating panel and step out of frame during the 3-second countdown.
2. Return to frame and toggle **Vanish / Appear** using:
   - **V-sign** hand gesture to the camera
   - **Vanish / Appear** button in the floating panel
   - `Alt + Shift + V` keyboard shortcut
   - **Finger snap** (if Snap detection is enabled)

---

## ☕ Support

If you find this project useful, you can support its development via Saweria:

[![Support on Saweria](https://img.shields.io/badge/Saweria-kyokundesu-FF813F?style=for-the-badge)](https://saweria.co/kyokundesu)

---

## 📄 Third-Party Notices

See [`meet-vanish-extension/THIRD-PARTY-NOTICES.md`](meet-vanish-extension/THIRD-PARTY-NOTICES.md) for bundled MediaPipe runtime and model notices.
