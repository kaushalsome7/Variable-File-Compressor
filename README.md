# Variable File Compressor

A modern, privacy-first, **100% client-side** variable file compressor built with **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript**. Compress **PDF**, **DOCX**, **PNG**, **JPG/JPEG**, and **WebP** files directly inside your browser using a precision slider — zero server uploads, zero storage, zero tracking.

Styled to match my [Personal About Page](https://kaushalsome7.github.io/Personal-About-Page/) and companion [File Format Converter](https://kaushalsome7.github.io/File-Format-Converter/) with a warm **creamy light mode**, **obsidian-espresso dark mode** toggle, **orange/amber** accent theme, and subtle ambient animations.

---

## Features

- **Variable Compression Slider (10%–90%)** — Smoothly tune quality vs. file size with quick preset chips (**Light 25%**, **Balanced 55%**, **Strong 75%**, **Max 90%**) and live auto-recompression.
- **100% Local Processing** — Everything runs inside browser memory. Files never leave your device.
- **Multi-File Batch Support** — Drag and drop or browse multiple files at once, view per-file progress bars, exact byte savings, and download individually or together as a single `.zip`.
- **Smart Safety Guard** — If a file is already optimal and compression produces a larger output, the card clearly marks it as **Already optimal** and downloads the smaller original instead.
- **Image Before / After Preview** — Inspect original vs. compressed images side by side before downloading.
- **Theme Toggle & Accessibility** — Creamy light mode default with dark mode switch, responsive phone layout, keyboard **Skip to content** link, clear focus outlines, and reduced-motion support.

---

## Supported Formats & Compression Engines

| Format | How It Works Locally | Notes |
| --- | --- | --- |
| **JPG / JPEG / WebP** | HTML5 Canvas re-encoding with slider-controlled lossy quality and optional smart resize | Great for photos and screenshots |
| **PNG** | Bit-depth color quantization (preserving alpha) **or** optional **Convert PNG → JPEG** toggle | Toggle JPEG conversion for maximum reduction |
| **PDF** | Rendered per page with `pdf.js`, JPEG-compressed, and rebuilt via `jsPDF` | Best for scanned/image-heavy PDFs; text becomes rasterized |
| **DOCX** | Unzipped via `JSZip` to compress embedded `word/media/*` images and re-pack XML with DEFLATE | Keeps all text, tables, and formatting editable |

---

## Companion Tool

Need to convert files between PNG, JPG/JPEG, WebP, PDF, and TXT/MD before or after compressing? Check out my client-side **[File Format Converter](https://kaushalsome7.github.io/File-Format-Converter/)** — zero uploads, instant browser conversion.

---

## Repository Structure

```text
Variable-File-Compressor/
├── index.html   # Rename compressor.html to index.html for GitHub Pages
└── README.md    # Project documentation
```

*(Note: Keep the HTML file named `index.html` in the root of your repo so GitHub Pages serves it directly.)*

---

## Getting Started

### Run Locally
No build tools or package installs required:

1. Clone this repository:
   ```bash
   git clone https://github.com/kaushalsome7/Variable-File-Compressor.git
   cd Variable-File-Compressor
   ```
2. Open `index.html` directly in any modern browser.

### Deploy on GitHub Pages
1. Push `index.html` and `README.md` to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then click **Save**.
5. Your live compressor will be available at:
   `https://kaushalsome7.github.io/Variable-File-Compressor/`

---

## Tech Stack

- **UI & Layout:** HTML5, Tailwind CSS (CDN), Lucide Icons
- **Logic & Animations:** Vanilla JavaScript, HTML5 Canvas API
- **Client-Side Libraries:** `pdf.js` (3.11.174), `jsPDF` (2.5.1), `JSZip` (3.10.1)

---

## Author

**Kaushal Some** · Siliguri, Paschim Banga, India

- **About Page:** [kaushalsome7.github.io/Personal-About-Page](https://kaushalsome7.github.io/Personal-About-Page/)
- **File Format Converter:** [kaushalsome7.github.io/File-Format-Converter](https://kaushalsome7.github.io/File-Format-Converter/)
- **GitHub:** [github.com/kaushalsome7](https://github.com/kaushalsome7)
- **LinkedIn:** [linkedin.com/in/kaushalsome](https://www.linkedin.com/in/kaushalsome)

---

## License

This project is open source and free to use for learning and personal projects.
