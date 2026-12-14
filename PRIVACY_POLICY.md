# Privacy Policy — Gremover (AI Background Remover)

**Effective Date:** December 14, 2026  
**Developer Contact:** [gauravbaba311@gmail.com](mailto:gauravbaba311@gmail.com)  
**Repository:** [https://github.com/GauravBaba3/Gremover](https://github.com/GauravBaba3/Gremover)

Gremover (**"Gremover — Background Remover"**) is a Chrome Side Panel extension built with a strict privacy-first architecture. All image editing and AI background removal happen entirely on your local device.

---

## 1. Zero Data Collection

Gremover **does not** collect, record, store, sell, rent, share, or transmit any:
- Personal information or user account details (no sign-up or login is required)
- Browsing history, search queries, or webpage analytics
- Telemetry, crash reporting, tracking identifiers, or advertisements
- User images, cropped cutouts, custom backgrounds, or exported files

No user images or activity data are ever sent to external servers operated by the developer or any third party.

---

## 2. Local In-Browser AI Processing

All background removal, alpha compositing, cropping, mask brush refinements, color adjustments, and format exports (`PNG`, `WebP`, `JPG`, `ICO`, `PDF`, `AVIF`, and `ZIP` batches) execute **100% locally inside your Chrome browser** using on-device hardware acceleration (**WebGPU**) or **WebAssembly (WASM)**. Your images never leave your computer.

---

## 3. On-Device Storage (`storage` & `unlimitedStorage`)

Gremover stores data strictly inside your local browser profile on your own device for two functional purposes:
- **Local AI Model Caching:** On first use, the extension downloads the local segmentation model weights once and caches them in browser IndexedDB (`unlimitedStorage`) so subsequent edits work offline and start immediately without re-downloading.
- **User Preferences & Local Cutout History:** Browser storage holds temporary handoffs when you send an image from a webpage, your interface preferences (such as hiding the first-run shortcut guide), and an optional on-device recent cutout history so you can restore recent edits.

You can clear saved cutout history anytime inside the extension's History drawer (**Clear**) or remove all cached extension data via Chrome's browser site/extension data settings.

---

## 4. Chrome Permissions & Why Each Is Requested

Gremover requests only the permissions required to deliver its local editing features:

| Permission | Purpose |
| :--- | :--- |
| **`sidePanel`** | Renders the Gremover editor cleanly inside Chrome's native Side Panel alongside any open tab. |
| **`contextMenus`** | Adds the *"Remove Background in Gremover"* action when you right-click an image on a webpage. |
| **`storage` & `unlimitedStorage`** | Saves temporary context-menu image handoffs, local settings, cached AI model weights in IndexedDB, and local cutout history strictly on your device. |
| **Host Permissions (`<all_urls>`)** | Used **only** when you explicitly right-click an image on a webpage and choose *"Remove Background in Gremover"* so the extension can load that single selected image into the local Side Panel canvas without cross-origin (CORS) blocks. Gremover does not read, monitor, scrape, or modify webpage content in the background. |

---

## 5. Third-Party Services & Compliance

Gremover does not integrate third-party analytics SDKs, ad networks, or remote image-processing APIs. User data is never transferred or disclosed to third parties, and Gremover complies with the Chrome Web Store User Data Policy and Limited Use requirements.

---

## 6. Changes & Contact

If this Privacy Policy is updated in the future, the revised version and updated effective date will be published in this repository.

For any privacy questions or support requests, contact: **gauravbaba311@gmail.com**
