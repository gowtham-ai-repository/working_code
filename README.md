# URL to PDF Saver — Setup & Usage Guide

## Prerequisites

- Python 3.8 or higher
- VS Code (or any editor)

---

## Step 1: Create a project folder

Open your terminal (or VS Code terminal) and run:

```
mkdir url-to-pdf
cd url-to-pdf
```

---

## Step 2: Install dependencies

```
pip install playwright
```

Then install the Chromium browser that Playwright uses:

```
playwright install chromium
```

> This downloads a dedicated Chromium binary (~150 MB). It does NOT affect your existing Chrome/Edge installation.

---

## Step 3: Save the script

Copy the `url_to_pdf.py` file into your `url-to-pdf` folder.

Your folder should look like:

```
url-to-pdf/
  └── url_to_pdf.py
```

---

## Step 4: Run it

### Single URL

```
python url_to_pdf.py --url "https://www.fiserv.com/en-in"
```

### Single URL + Cookie banner handling

```
python url_to_pdf.py --url "https://www.fiserv.com/en-in" --cookie-text "Accept All"
```

### Multiple cookie patterns (comma-separated)

```
python url_to_pdf.py --url "https://example.com" --cookie-text "Accept All, I Agree, Allow Cookies"
```

### Set wait delay (in seconds)

```
python url_to_pdf.py --url "https://www.fiserv.com/en-in" --delay 5
```

### Bulk URLs from a text file

Create a file called `urls.txt`:

```
https://www.fiserv.com/en-in
https://www.google.com
https://github.com
```

Then run:

```
python url_to_pdf.py --file urls.txt --cookie-text "Accept All" --delay 5
```

### Custom output directory

```
python url_to_pdf.py --url "https://example.com" --output my_pdfs
```

---

## Step 5: Find your PDFs

By default, PDFs are saved in a `saved_pdfs/` folder inside your project directory.

Each PDF is named after the page title (e.g., `Fiserv in India - Financial Services Technology  Payments Fiserv.pdf`).

---

## What the script does (in order)

For each URL, the script performs these steps:

1. **Opens a real Chromium browser** (visible, not headless — required for scroll to work)
2. **Navigates to the URL** and waits for `networkidle` (all network requests finish)
3. **Waits your configured delay** (default 3 seconds) for any remaining dynamic content
4. **Clicks cookie banner** — searches for buttons matching your text patterns
5. **Scrolls the entire page** top-to-bottom in steps — this triggers:
   - IntersectionObserver callbacks (scroll-reveal animations)
   - Lazy-loaded images
   - GSAP / AOS / WOW.js / Framer Motion animations
6. **Forces ALL elements visible** — overrides `opacity: 0`, `visibility: hidden`, `transform: translateY(...)`, `clip-path`, and `max-height: 0` on every element
7. **Injects CSS overrides** — disables print-only stylesheets, removes `@media print` rules, forces background colors to print, kills animations, flattens fixed/sticky elements
8. **Double-pass visibility** — runs force-visible again to catch anything re-hidden by CSS
9. **Emulates "screen" media via CDP** — prevents Chrome from activating print styles during PDF generation
10. **Measures actual page height** — calculates the real pixel height of the full page
11. **Generates the PDF** — uses Chrome DevTools Protocol with paper size matched exactly to the page dimensions, zero margins, scale 1:1

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `playwright install chromium` fails | Run as admin / use `sudo` on Mac/Linux |
| Browser opens but closes instantly | Check the URL is valid and accessible |
| Some elements still missing | Increase `--delay` to 8 or 10 seconds |
| PDF is blank or tiny | The site may block automated browsers — try a different site |
| Cookie banner not clicked | Check the exact button text on the site and pass it to `--cookie-text` |
| Script hangs on a page | The page may have infinite scroll — press `Ctrl+C` to skip |

---

## Full command reference

```
python url_to_pdf.py --help
```

```
options:
  --url URL             Single URL to capture
  --file FILE           Path to .txt file with one URL per line
  --cookie-text TEXT    Comma-separated button texts to click
  --delay SECONDS       Seconds to wait after page load (default: 3)
  --output DIR          Output directory (default: saved_pdfs)
```
