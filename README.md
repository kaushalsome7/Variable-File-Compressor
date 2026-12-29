# Variable File Compressor

A modern, privacy-first, **100% client-side** variable file compressor for **PDF**, **DOCX**, **PNG**, **JPG/JPEG**, and **WebP** files. Built as a self-contained web page using **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript** — zero server uploads, zero storage, zero tracking.

Designed to complement my [Personal About Page](https://kaushalsome7.github.io/Personal-About-Page/) and companion [File Format Converter](https://kaushalsome7.github.io/File-Format-Converter/), it features a warm **creamy light mode**, an **obsidian-espresso dark mode** toggle, an **orange/amber** accent theme, and subtle ambient network animations.

**Live Demo:** https://kaushalsome7.github.io/Variable-File-Compressor/

## Features

- **Variable Compression Slider (10%–90%):** Smoothly balance quality and file size with quick preset chips (**Light 25%**, **Balanced 55%**, **Strong 75%**, **Max 90%**) and live auto-recompression.
- **100% Client-Side Processing:** Everything runs locally in browser memory using HTML5 Canvas, `pdf.js`, `jsPDF`, and `JSZip`. Files never leave your device.
- **Multi-File Batch Support:** Drag and drop or browse multiple files at once, track per-file progress and exact byte savings, and download individually or together as a single `.zip`.
- **Smart Safety Guard:** If a file is already optimal and compression produces a larger result, the card marks it **Already optimal** and downloads the smaller original instead.
- **Before / After Image Preview:** Inspect original vs. compressed images side by side before downloading.
- **Responsive & Accessible:** Mobile-friendly layout, keyboard Skip to content link, visible focus outlines, `aria-expanded` state for the mobile menu, and `prefers-reduced-motion` support.
- **Dynamic Footer:** Copyright year updates automatically.

## Supported Formats

| Format | How It Works Locally | Notes |
| --- | --- | --- |
| **JPG / JPEG / WebP** | HTML5 Canvas re-encoding with slider-controlled lossy quality and optional smart resize | Best for photos and screenshots |
| **PNG** | Bit-depth color quantization (preserving alpha) or optional **Convert PNG → JPEG** toggle | Toggle JPEG conversion for maximum reduction |
| **PDF** | Rendered per page with `pdf.js`, JPEG-compressed, and rebuilt via `jsPDF` | Best for scanned/image-heavy PDFs; text becomes rasterized |
| **DOCX** | Unzipped via `JSZip` to compress embedded `word/media/*` images and re-pack XML with DEFLATE | Keeps all text, tables, and formatting editable |

## Getting Started

### Run Locally

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/kaushalsome7/Variable-File-Compressor.git
   cd Variable-File-Compressor
   ```

2. Open `index.html` in any modern web browser.

## Deployment

This tool is hosted on **GitHub Pages**.

To deploy your own copy:

1. Push the website files to the `main` branch of your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then click **Save**.

Your site will be published at your GitHub Pages URL.

## Other Projects

- **Personal About Page:** [View Personal About Page](https://kaushalsome7.github.io/Personal-About-Page/)
- **Projects Portfolio:** [View Projects Portfolio](https://kaushalsome7.github.io/Projects-Portfolio/)
- **File Format Converter:** [View File Format Converter](https://kaushalsome7.github.io/File-Format-Converter/)

## Connect

- **GitHub:** [github.com/kaushalsome7](https://github.com/kaushalsome7)
- **LinkedIn:** [linkedin.com/in/kaushalsome](https://www.linkedin.com/in/kaushalsome)

## License

This project is open source and free to use for learning and inspiration.
