# Meet & Zoom Vanish (Snap & V-Sign Detection)

A local-only Chrome Extension (Manifest V3) that seamlessly replaces your outgoing webcam feed on **Google Meet**, **Zoom Web**, and **local web apps (`localhost` / `127.0.0.1`)** with a captured still image of your empty room—complete with **instant V-sign hand gesture detection**, **finger-snap audio detection**, and **GPU-accelerated Thanos dust transitions**.

All processing runs 100% locally on your device using bundled MediaPipe WASM models. No analytics, no remote servers, and no audio/video leaves your browser.

---

## Key Features

- **Multi-Platform Support**: Works on **Google Meet** (`meet.google.com`), **Zoom Web** (`*.zoom.us`), and **local web applications** (`localhost`, `127.0.0.1`).
- **Instant V-Sign Gesture Detection**: Automatically active when enabled—show a **V-sign** (index & middle fingers extended, ring & pinky folded) to trigger **Vanish / Appear** immediately without holding.
- **Finger-Snap Audio Detection**: Optional local microphone transient detector to toggle Vanish/Appear with a finger snap.
- **Thanos Dust Effect**: Optional GPU-accelerated WebGL particle dissolve & reverse re-formation using on-device person segmentation (`selfie_segmenter.tflite`).
- **Keyboard Shortcut**: Press `Alt + Shift + V` anytime to toggle between live camera and empty room.
- **Privacy First**: Zero network requests; captured room frames and preferences stay in `chrome.storage.local`.

---

## Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/oziajayakan/snap-detection-zoom.git
   ```
2. Open Chrome (`116+`) and navigate to `chrome://extensions`.
3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the `meet-vanish-extension` folder inside the repository.
5. Open **Google Meet**, **Zoom Web**, or your local webcam web app and allow camera access.

---

## Quick Start

1. Click **Capture empty room** in the floating panel and step out of frame during the 3-second countdown.
2. Return to frame and use any of the following to toggle **Vanish / Appear**:
   - Show a **V-sign** hand gesture to the camera.
   - Click **Vanish / Appear** in the floating panel.
   - Press `Alt + Shift + V`.
   - (Optional) Enable **Snap detection** and snap your fingers.

---

## Support

If you find this project helpful, consider supporting its development:

- **Saweria**: [https://saweria.co/kyokundesu](https://saweria.co/kyokundesu)

---

## License & Third-Party Notices

See `meet-vanish-extension/THIRD-PARTY-NOTICES.md` for bundled MediaPipe runtime and model notices.
