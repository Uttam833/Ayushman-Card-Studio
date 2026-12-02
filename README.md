# Ayushman Card Studio
# Ayushman Card Crop & Print Studio

A lightweight, client-side web tool built with HTML, CSS, JavaScript, and `pdf.js` to auto-detect, crop, and print front and back card layouts from PDFs or images—ready for static hosting on **GitHub Pages**.

## Features

- **Automatic Card Detection:** Scans uploaded PDFs or images to detect Front and Back card regions with minimal top padding.
- **Two Print Templates:**
  - **PVC (`85.6 × 54 mm`)** — Standard CR80 card dimensions (`1011 × 638 px` at 300 DPI).
  - **Lamination (`90 × 57 mm`)** — Slightly larger print size (`1063 × 673 px` at 300 DPI) for print-and-lamination workflows.
- **Fine-Tune Controls:** Adjust `X`, `Y`, `W`, and `H` coordinates manually if a document has custom margins.
- **Sheet & Print Ready:** Supports A4 and `4×6` inch sheet previews, optional cut guides, PNG downloads, and direct browser printing.
- **Local Browser Processing:** Files are rendered and cropped locally in the browser without requiring a backend server.

## Host on GitHub Pages

1. Create a new repository on GitHub (for example, `ayushman-card-print-studio`).
2. Add `index.html` and `README.md` to the root of the repository and commit them to the `main` branch.
3. Open your repository **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
5. Once deployed, open the published GitHub Pages URL (`https://<your-username>.github.io/<repo-name>/`).

## Print Settings Tip

When printing from your browser:
- Set **Scale** to **100%** (do not use "Fit to page").
- Set **Margins** to **None** so card dimensions stay true to scale.
