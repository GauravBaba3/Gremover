<div align="center">

<img src="./docs/screenshots/logo.png" alt="Gremover logo" width="88" />

# Gremover — AI Background Remover

**Fast, studio-quality AI background removal inside your Chrome Side Panel — powered by hybrid cloud GPU and local offline processing.**

![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-2563EB?style=flat-square&logo=googlechrome&logoColor=white)
![Hybrid AI](https://img.shields.io/badge/AI-Hybrid%20GPU%20%2B%20Local-22C55E?style=flat-square)
![Instant Cut Local](https://img.shields.io/badge/Instant%20Cut-Local%20%2F%20Offline-3B82F6?style=flat-square)
![No Image Storage](https://img.shields.io/badge/Privacy-No%20Image%20Storage-0EA5E9?style=flat-square)

[**Install from Chrome Web Store**](https://chromewebstore.google.com/detail/gremover-background-remov/ffkgklhgfinmnjeaobejadjlodoiggfc)

</div>

---

Gremover removes complex backgrounds right inside your Chrome Side Panel with **no account or login required**. It uses a **hybrid processing architecture**: choose **`Portrait`** or **`Smart AI`** for fast, GPU-accelerated cutouts processed transiently in server memory (with no permanent image storage), or use **`Instant Cut`** for local on-device processing that works offline after a one-time model download. All editing tools and exports stay local on your device.

Upload single photos, drag & drop directly from webpages, paste with `Ctrl+V`, or process multi-image batches side-by-side while you browse.

---

## Visual Comparison & Accuracy

### Gremover vs. Other Background Removers
Gremover preserves complete vehicle frames, sharp edges, and fine structural details where other automated background removers often clip parts off.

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
Interactive on-canvas **Crop** (`Free`, `Original`, `1:1`, `4:5`, `16:9`) and live adjustments (`Brightness`, `Contrast`, `Saturation`, `Hue`, `Blur`, `Flip`, and `90° Rotate`) run locally in your browser both before clicking **Remove BG** and after background removal.

<div align="center">
  <img src="./docs/screenshots/cws-03-gremover-crop-adjust.png" alt="Gremover pre-removal and post-removal Crop, Rotate, and Image Adjustment sliders" width="860" />
</div>

---

## Key Features

- **Three Specialized Modes (Hybrid GPU + Local):**
  - **`Portrait` & `Smart AI` (Cloud GPU):** Fast, GPU-accelerated cutouts via **Modal** for people, hair, products, logos, and sharp edges. Submitted images are sent over encrypted HTTPS, processed transiently in server memory, and returned without permanent storage.
  - **`Instant Cut` (Local / Offline):** Runs locally inside Chrome (**WebGPU / WASM**) for everyday cutouts. After a one-time model download from **Hugging Face** cached in browser IndexedDB, it works offline on your device.
- **Interactive Crop Before or After Removal:** Drag 8 handles with live pixel readout and aspect ratio presets (`Free`, `Original`, `1:1`, `4:5`, `16:9`), plus one-click `Reset` back to the uncropped original.
- **Refine Brush, Undo & Auto-Trim:** Touch up tricky hair or edges locally using `Restore` and `Erase` brushes with multi-step `Undo`, **Edge Clean** color defringing, automatic transparent margin trimming (`Auto-Trim`), and hold **`Space`** to peek at the original image.
- **Custom Studio Backgrounds & Visual Effects:** Swap transparent grids for solid colors, 8 studio gradients, or custom background images (with zoom, pan, and background blur), plus optional **Sticker Outline** and **Drop Shadow** effects and direct on-canvas drag/resize/stretch.
- **Multi-Format Full-Resolution Export & Batch ZIP:** Download or copy locally at full original resolution in **`PNG`**, **`WebP`**, **`JPG`** (with automatic white-background transparency notice), **`ICO`** (`Multi-Size` `16px–256px` or `Single Size`), **`PDF`**, or **`AVIF`**, or batch-process multiple images and export a single `.zip`.
- **Right-Click Context Menu & Local History:** Right-click any image on the web and choose **Remove Background in Gremover**, plus access recent cutouts anytime from on-device local history.
- **Productivity Shortcuts:** `Ctrl+V` (Paste), `Ctrl+C` (Copy PNG), `Ctrl+S` (Download), `Ctrl+Z` (Brush Undo), hold `Space` (Before/After compare).

---

## Privacy & Processing Summary

Gremover follows a minimal-data hybrid design—no account is required, and no ad networks or tracking/analytics SDKs are bundled inside the extension:

- **`Portrait` & `Smart AI` (Cloud GPU):** Images are sent over encrypted HTTPS to **Modal** solely to generate the cutout, processed transiently in server memory, and discarded after the response is returned. Standard HTTPS request metadata (such as IP address and timestamp) may be processed temporarily by hosting infrastructure for security, rate limiting, and reliability.
- **`Instant Cut` & All Editing Tools (Local):** Model weights are downloaded once from **Hugging Face** and cached locally in IndexedDB; images processed in `Instant Cut` stay on your device, and all cropping, brush edits, backgrounds, and exports execute locally in Chrome.

Read the full [Privacy Policy](./PRIVACY_POLICY.md) for details on collection, handling, storage, and third-party services.

---

## Support & Feedback

- **Chrome Web Store:** [Gremover — Background Remover](https://chromewebstore.google.com/detail/gremover-background-remov/ffkgklhgfinmnjeaobejadjlodoiggfc)
- **Support & Feedback:** Contact [gauravbaba311@gmail.com](mailto:gauravbaba311@gmail.com)
