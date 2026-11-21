# Automated School ID Card Generator

**Created by Nishkam Bhatia ([@nishkambhatia](https://www.instagram.com/nishkambhatia/))**  
*Vibecoded in Google Gemini*

A 100% client-side bulk School & College ID Card Studio that converts Excel (`.xlsx`) or CSV rosters and student photo folders into print-ready 300-DPI CR80 ID cards—with zero servers or paid AI APIs required. Student data and photos never leave the browser.

## Features
- **Excel & CSV Auto-Detection**: Upload `.xlsx`, `.xls`, or `.csv` files and automatically map columns (`Roll No.`, `Name`, `Class`, `Section`, `DOB`, `Blood Group`, `Father's Name`, `Phone`, `Address`). Excel dates and leading zeros (`017`) are kept exactly as shown in Excel. Columns that aren't found stay hidden instead of showing wrong data.
- **Bulk Photograph Matching**: Match student photos automatically by Roll Number (`017.jpg`, `17.jpg` or `017_Aarav.jpg`), Student Name, or row sequence. Unmatched files and students still missing a photo are listed. Photos are cropped to fit (never stretched) and downsized on upload so 500+ phone photos don't crash the browser.
- **Scannable Barcodes**: Real Code 128 barcode of each student's Roll No. on the front.
- **8 Built-in Templates (4 Distinct Layouts)**: Classic Wave, Diagonal Split Pro, Swiss Minimal Slate, Crimson Royal Arch, Emerald Crest, Coaching STEM Teal, Vidya Mandir Saffron, and Executive Noir Luxe.
- **Interactive Drag-and-Drop & Two-Sided Cards**: Reposition card elements on the preview, flip between Front and Back, and upload the principal's signature.
- **500+ Bulk Export**: Export print-ready A4 sheets (8 cards per sheet with crop marks and mirrored duplex backs), individual CR80 pages, or batch PNGs in a `.zip`—all at true 300 DPI.

## Quick Deploy on GitHub Pages
1. Upload `index.html`, `.nojekyll`, `README.md`, and `Students_Data_Sample.xlsx` to the root of a public GitHub repository (e.g., `id-card-generator`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
