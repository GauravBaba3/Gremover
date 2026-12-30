# Privacy Policy — Gremover (AI Background Remover)

**Effective Date:** December 30, 2026  
**Developer Contact:** [gauravbaba311@gmail.com](mailto:gauravbaba311@gmail.com)  
**Repository:** [https://github.com/GauravBaba3/Gremover](https://github.com/GauravBaba3/Gremover)

Gremover (**"Gremover — Background Remover"**) is a Chrome Side Panel extension that uses a **hybrid processing architecture** designed to minimize data exposure:
- **Portrait & Smart AI (Cloud GPU Modes):** Images you choose to process in these modes are sent securely over HTTPS to a remote serverless GPU endpoint solely to perform background removal and return the cutout image.
- **Instant Cut & All Editing Tools (Local On-Device Mode):** Background removal in `Instant Cut` (after a one-time in-browser model download), as well as cropping, mask brush refinements, background replacements, color adjustments, and file exports (`PNG`, `WebP`, `JPG`, `ICO`, `PDF`, `AVIF`, and `ZIP` batches), run locally inside your Chrome browser.

---

## 1. User Data Collection

Gremover does **not** require an account or login, and does **not** collect:
- Personal profile details (such as your name, email address, or phone number, unless you choose to email developer support)
- Browsing history, search queries, form inputs, or unrelated webpage content
- Advertising identifiers, telemetry SDK events, or payment details

Depending on the mode you select, Gremover processes only the following data:
- **Images Submitted in `Portrait` or `Smart AI` Modes:** The image file you explicitly upload or select via right-click is transmitted to the remote GPU processing endpoint solely for that background-removal request.
- **Technical Request Metadata:** When your browser connects to the remote GPU endpoint (for `Portrait` or `Smart AI`) or downloads the local `Instant Cut` model file, standard HTTPS request metadata—such as your IP address, request timestamp, HTTP headers, and payload size—is processed transiently to route the request, prevent abuse/spam (e.g., rate limiting), and monitor service reliability.
- **Local Images in `Instant Cut` Mode:** Images processed using `Instant Cut` are handled inside your browser and are not transmitted to the developer's or GPU provider's image-processing servers.

---

## 2. User Data Handling & Use

Gremover uses data strictly to deliver the user-facing features you initiate:
- **Background Removal:** Images sent via `Portrait` or `Smart AI` are transmitted over encrypted HTTPS to run AI segmentation/matting inference and generate the transparent cutout returned to your Side Panel.
- **Abuse Prevention & Operations:** Standard request metadata (such as IP address and request status) may be used strictly for enforcing rate limits, protecting server capacity, preventing misuse, and diagnosing service errors.
- **No Secondary Use:** Submitted images are **not** used for advertising, user profiling, creditworthiness checks, data brokerage, or training/improving AI models.
- **Local Editing & Export:** All post-processing (crop, brush refinement, background color/image overlay, brightness/contrast/blur adjustments, and file conversion) runs locally in your browser.

---

## 3. Data Storage, Retention & Deletion

### A. Remote / Cloud Processing (`Portrait` & `Smart AI`)
- **Images:** Submitted images and generated cutout outputs are processed transiently in server memory for the duration of the request and discarded after the response is returned to your browser. Gremover does **not** intentionally save, archive, or store user images in permanent cloud storage, databases, or buckets.
- **Server / Infrastructure Logs:** Standard operational logs (such as request timestamps, HTTP status codes, error traces, or transient rate-limit counters involving IP addresses) may be retained temporarily by the hosting infrastructure strictly for security, debugging, abuse prevention, and billing compliance, and are cleared according to standard log-rotation windows.

### B. Local On-Device Storage (`storage` & `unlimitedStorage`)
Gremover stores the following data strictly inside your Chrome profile on your own device:
- **Local AI Model Caching:** On first use of `Instant Cut`, the extension downloads the local model weights once and caches them in browser IndexedDB (`unlimitedStorage`) so subsequent `Instant Cut` edits work offline without re-downloading.
- **Temporary Handoffs, Preferences & History:** Chrome local storage holds temporary handoffs when you right-click an image from a webpage, your interface preferences (such as hiding first-run tips), and an optional on-device recent cutout history so you can restore recent edits.

### C. Your Controls & Deletion
- You can clear saved cutout history anytime inside the extension's History drawer (**Clear**).
- You can remove cached local AI models and all stored extension preferences via Chrome's extension/site data settings or by uninstalling the extension.
- Because cloud-mode images are discarded after processing rather than stored permanently under user accounts, there is no stored image archive to delete. For privacy questions or requests, email **gauravbaba311@gmail.com**.

---

## 4. Data Sharing & Third-Party Services

Gremover does **not** sell, rent, or trade user data, and does **not** share user data with ad networks, data brokers, or third-party tracking/analytics SDKs inside the extension.

User data or standard network metadata is processed by or transferred to only the following service providers as required to operate Gremover:

| Third Party | Role | Data Involved | Purpose |
| :--- | :--- | :--- | :--- |
| **Modal (Modal Labs, Inc.)** | Serverless GPU hosting for `Portrait` and `Smart AI` | Submitted images (in transit/memory only) and standard HTTPS request metadata (e.g., IP address, timestamp) | Executes GPU-accelerated background removal inference and returns the cutout image; enforces runtime security and availability. ([Modal Privacy Policy](https://modal.com/legal/privacy)) |
| **Hugging Face (Model CDN)** | File hosting for `Instant Cut` model weights (first load only) | Standard file-download request metadata (e.g., IP address, browser user-agent); **no user images** | Serves the downloadable local `Instant Cut` model weights once so they can be cached locally in your browser. ([Hugging Face Privacy Policy](https://huggingface.co/privacy)) |
| **Google (Chrome Web Store)** | Extension distribution platform | Standard store installation/usage metrics governed by Google; **no extension images** | Distributes updates and, if enabled on the store listing, measures aggregate store-page traffic (e.g., page views/installs) without tracking extension activity. |

**Legal Disclosures:** Gremover may disclose limited technical information (if any exists) only if required to comply with applicable law, regulation, legal process, or enforceable governmental request.

**International Processing:** Because cloud GPU infrastructure and CDN nodes may operate outside your country (for example, in the United States or other regions), images and request metadata processed in `Portrait` or `Smart AI` may be transferred internationally under encrypted HTTPS solely to fulfill your request.

---

## 5. Data Security

- All communication between the Gremover extension and the remote GPU endpoint (`Portrait` and `Smart AI`) or model download host (`Instant Cut`) uses **encrypted HTTPS/TLS** in transit.
- Data stored locally in `Instant Cut` mode and in your History drawer stays isolated inside your browser's extension storage sandbox.

---

## 6. Chrome Permissions & Why Each Is Requested

Gremover requests only the permissions required to deliver its features:

| Permission | Purpose |
| :--- | :--- |
| **`sidePanel`** | Renders the Gremover editor cleanly inside Chrome's native Side Panel alongside any open tab. |
| **`contextMenus`** | Adds the *"Remove Background in Gremover"* action when you right-click an image on a webpage. |
| **`storage` & `unlimitedStorage`** | Saves temporary context-menu image handoffs, local preferences, cached `Instant Cut` AI model weights in IndexedDB, and local cutout history strictly on your device. |
| **Host Permissions (`<all_urls>`)** | Used when you explicitly right-click an image on a webpage and choose *"Remove Background in Gremover"* to load that selected image into the Side Panel without cross-origin (CORS) blocks, and to connect to the designated model/processing endpoints. Gremover does not read, monitor, scrape, or modify webpage content in the background. |

---

## 7. Chrome Web Store User Data Policy & Limited Use Compliance

Gremover's use and transfer of information received from Google APIs and browser permissions will adhere to the **Chrome Web Store User Data Policy**, including the **Limited Use** requirements:
- User data is used solely to provide or improve Gremover's user-facing background removal and editing features.
- User data is not transferred to third parties except as necessary to run the requested cloud GPU inference (`Portrait` / `Smart AI`), comply with applicable law, or maintain security/abuse prevention.
- User data is not used for serving personalized advertisements, creditworthiness assessments, or lending purposes.
- Humans do not read submitted images unless necessary for security/abuse investigation, legal compliance, or with your explicit consent during a support request.

---

## 8. Changes & Contact

If this Privacy Policy is updated in the future, the revised version and updated effective date will be published in this repository.

For any privacy questions, data inquiries, or support requests, contact: **gauravbaba311@gmail.com**
