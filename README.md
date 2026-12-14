<div align="center">

<img src="./docs/screenshots/logo.png" alt="Gremover logo" width="88" />

# Gremover — AI Background Remover

**Instant, studio-quality AI background removal that runs 100% locally inside your Chrome Side Panel.**

![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-2563EB?style=flat-square&logo=googlechrome&logoColor=white)
![Local AI](https://img.shields.io/badge/AI-100%25%20Local-22C55E?style=flat-square)
![WebGPU / WASM](https://img.shields.io/badge/Engine-WebGPU%20%2F%20WASM-3B82F6?style=flat-square)
![Zero Server Uploads](https://img.shields.io/badge/Privacy-Zero%20Server%20Uploads-0EA5E9?style=flat-square)

</div>

---

Gremover removes complex backgrounds directly in your browser—with **no logins, no usage limits, and zero images sent to external servers**. Upload single photos, drag & drop directly from webpages, paste with `Ctrl+V`, or process entire batches side-by-side while you browse.

---

## Visual Comparison & Accuracy

### Gremover vs. Other Background Removers
Gremover preserves complete vehicle frames, sharp edges, and fine structural details where automated cloud tools often clip parts off.

<div align="center">
  <img src="./docs/screenshots/cws-05-gremover-vs-other-bg-remover.png" alt="Side-by-side comparison showing Gremover preserving full vehicle object details and sharp edges compared to another background remover that cuts parts off" width="860" />
</div>

### Before vs. After One-Click Cutout
Complex scenes, layered backgrounds, and crisp metallic contours are isolated cleanly in seconds—right inside the Chrome Side Panel.

<div align="center">
  <img src="./docs/screenshots/cws-04-gremover-before-after.png" alt="Before and after comparison showing one-click AI background removal on a heavy truck scene inside Gremover" width="860" />
</div>

---

## Product Showcase & Workflow

### Precision Cutout & Refine Workspace
Clean transparent cutouts paired with a manual **Restore / Erase** Refine Brush, multi-step **Undo**, **Auto-Trim**, and instant transparency inspection over **Grid**, **Color**, or **BG Image** backdrops.

<div align="center">
  <img src="./docs/screenshots/cws-01-gremover-precision-cutout.png" alt="Gremover precision cutout and Refine Brush workspace in the Chrome Side Panel" width="860" />
</div>

### Drag & Drop, Clipboard Paste (`Ctrl+V`) & Batch Upload
Drop single images or multi-file batches up to **4096×4096 px** straight into the Side Panel, paste screenshots from your clipboard with `Ctrl+V`, or right-click any web image.

<div align="center">
  <img src="./docs/screenshots/cws-02-gremover-upload-batch.png" alt="Gremover Side Panel upload screen supporting drag and drop, Ctrl+V paste, and batch images up to 4096x4096 px" width="860" />
</div>

### Pre- & Post-Removal Image Crop & Adjustments
Interactive on-canvas **Crop** (`Free`, `Original`, `1:1`, `4:5`, `16:9`) and live adjustments (`Brightness`, `Contrast`, `Saturation`, `Hue`, `Blur`, `Flip`, and `90° Rotate`) work both before clicking **Remove BG** and after background removal.

<div align="center">
  <img src="./docs/screenshots/cws-03-gremover-crop-adjust.png" alt="Gremover pre-removal and post-removal Crop, Rotate, and Image Adjustment sliders" width="860" />
</div>

---

## Key Features

- **100% Local WebGPU / WASM AI Engine:** Processes high-resolution images directly on your hardware—cached locally in IndexedDB after initial load for fast offline-ready use.
- **Interactive Crop Before or After Removal:** Drag 8 handles with live pixel readout and aspect ratio presets (`Free`, `Original`, `1:1`, `4:5`, `16:9`), plus one-click `Reset` back to the uncropped original.
- **Refine Brush, Undo & Auto-Trim:** Touch up tricky hair or edges using `Restore` and `Erase` brushes with multi-step `Undo`, **Edge Clean** color defringing, automatic transparent margin trimming (`Auto-Trim`), and hold **`Space`** to peek at the original image.
- **Custom Studio Backgrounds & Visual Effects:** Swap transparent grids for solid colors, 8 studio gradients, or custom background images (with zoom, pan, and background blur), plus optional **Sticker Outline** and **Drop Shadow** effects and direct on-canvas drag/resize/stretch.
- **Multi-Format Full-Resolution Export & Batch ZIP:** Download or copy at full original resolution in **`PNG`**, **`WebP`**, **`JPG`** (with automatic white-background transparency notice), **`ICO`** (`Multi-Size` `16px–256px` or `Single Size`), **`PDF`**, or **`AVIF`**, or batch-process multiple images and export a single `.zip`.
- **Right-Click Context Menu & Local History:** Right-click any image on the web and choose **Remove Background in Gremover**, plus access recent cutouts anytime from on-device local history.
- **Productivity Shortcuts:** `Ctrl+V` (Paste), `Ctrl+C` (Copy PNG), `Ctrl+S` (Download), `Ctrl+Z` (Brush Undo), hold `Space` (Before/After compare).

---

## Privacy & Support

- **Privacy Policy:** Read our full [Privacy Policy](./PRIVACY_POLICY.md) — zero personal data collection and zero image uploads.
- **Support & Feedback:** Contact [gauravbaba311@gmail.com](mailto:gauravbaba311@gmail.com)
