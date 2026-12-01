# Ayushman Card Studio

A browser-based Ayushman card PDF cropper with 600 DPI PNG export.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser, or serve the folder with a local static server.
3. Internet access is needed to load the PDF.js library from its CDN. PDF files themselves are processed locally in the browser.

## Use
1. Upload a PDF.
2. Select the PDF page containing the card.
3. Drag around the card area in the preview.
4. Assign the selection as FRONT or BACK.
5. Download the PNG output.

## Output specification
- Physical target: 86 × 54 mm
- PNG pixel dimensions: 2031 × 1276
- Intended resolution: 600 DPI
- Output: PNG

The app resamples the selected source region to the target pixel dimensions. It cannot add genuine detail absent from the source PDF. Print at 100% / Actual Size; disable Fit to Page.

## Notes
- This version uses manual crop selection rather than automatic card detection, because source PDFs can have different layouts and margins.
- It does not upload or store user PDFs.
- This is an independent implementation inspired by the workflow, not a copy of the reference site's proprietary code or branding.
