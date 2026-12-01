# Ayushman Card Studio v2

- Automatic card-boundary detection using OpenCV.js contours, with manual drag-to-crop fallback.
- Assign detected crop as front/back.
- Export front and back PNGs at 2031 × 1276 px (target 600 DPI for 86 × 54 mm).
- Generate a two-page A4 PDF: front centered on page 1, back centered on page 2, both at exact 86 × 54 mm with cut marks.
- Browser-only processing; external libraries load from CDNs.

## GitHub Pages deployment
Upload `index.html` to the root of a public GitHub repository, then enable Settings → Pages → Deploy from a branch → main → /(root).

## Important detection note
Automatic contour detection is heuristic and depends on the source PDF layout, contrast, and card border. If no clear card-like rectangle is detected, draw the crop manually and assign it as front or back. Review the preview before printing.

## Print
Print the generated PDF on A4 paper at Actual Size / 100%. Disable Fit to Page. Duplex alignment depends on the printer; test on plain paper first.
