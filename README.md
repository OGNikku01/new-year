# NEW YEAR 2027 — CYBER SHIELD

Owner: MR NAVIN (NIKKU)  
Developer & Coder: MR NAVIN

## Publish with GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Open the Pages URL GitHub provides.

## Features
- Local link-pattern analyzer.
- Suspicious-message rule analyzer.
- Browser-side QR decoding and OCR using jsQR and Tesseract.js from jsDelivr CDN.
- Local scan history and statistics in browser localStorage.

## Limitations (read carefully)
This is not antivirus and does not query Google Safe Browsing, VirusTotal, URLhaus, or any live threat-intelligence database. LOW means only that local rules found no strong warning; it does not mean safe. New/targeted scams can evade rules. OCR/QR libraries require internet on first use. Admin statistics/history are local to each browser, not centrally shared. Do not paste OTPs, passwords, private account details, or confidential links. Never put secret API keys in GitHub Pages JavaScript.

## Sound and voice
Sound effects and speech are opt-in because browsers block autoplay until the visitor interacts with the page. Voice uses the device/browser Speech Synthesis voices; the selected voice may not be female on every device. The 1–100% bar is a visual sequence for the local rule checks, not a probability score or live server scan. The static site cannot inspect the full remote website contents or guarantee redirects/malware status.
