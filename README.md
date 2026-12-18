# ToolHub — 30+ Free Online Tools

A complete, colorful, ready-to-host online tools website with **45 working tools**
in a single `index.html` file. Everything runs in the visitor's browser —
no server, no database, no sign-up. Files never leave the user's device.

## Tools included
- **Image:** Advanced Image Editor (crop/rotate/flip/filters), Compressor, Resizer,
  JPG/PNG/WebP Converter, Color Palette Extractor
- **PDF:** Merge, Split (page ranges), Images to PDF (via pdf-lib CDN)
- **Text:** Word Counter, Character Counter, Case Converter, Remove Duplicate Lines,
  Text Diff Checker, Markdown Editor with live preview
- **Calculator:** BMI, Age, Percentage, EMI/Loan, Compound Interest, GPA, Aspect Ratio
- **Converter:** Unit Converter, CSV ↔ JSON
- **Generator:** QR Code, Password (strength meter), UUID, Lorem Ipsum, Slug, Meta Tags
- **Developer:** JSON Formatter, Base64, URL Encode/Decode, Regex Tester, Hash
  Generator (SHA), Cron Explainer, Subnet/IP Calculator, Color Picker & Shades,
  Gradient Generator, Box-Shadow Generator, Border-Radius Generator
- **Fun:** YouTube Thumbnail Downloader, Random Number, Stopwatch & Countdown,
  Pomodoro Timer, Typing Speed Test

## Files
- `index.html` — the whole website (design + all tools)
- `robots.txt`, `sitemap.xml` — SEO files for https://mmyousaf581.github.io/toolhub/

## Put it live on GitHub Pages (free)
1. Create a GitHub repository named `toolhub`.
2. Upload `index.html`, `robots.txt` and `sitemap.xml` to the repository root.
3. Repo → Settings → Pages → Source: `main` branch, `/ (root)` → Save.
4. Live at `https://mmyousaf581.github.io/toolhub/`

## Earn money (Adsterra / AdSense)
- Two clearly marked **ADVERTISEMENT** boxes are in `index.html` — replace them
  with your Adsterra banner code.
- For AdSense, paste your AdSense script where marked in the `<head>` after approval.
- Earnings depend on traffic; nothing is guaranteed. Promote via Pinterest pins,
  the fashion blog and the games site (already cross-linked in the footer).

## Notes
- PDF tools load `pdf-lib` from the jsDelivr CDN; if a visitor is offline those
  three tools show a friendly message and everything else still works.
- QR codes use the free api.qrserver.com image API.
