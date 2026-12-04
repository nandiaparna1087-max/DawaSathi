# DawaSaathi

A static, mobile-friendly medicine helper web app and PWA.

## Features

- **Find medicines**: Search built-in sample medicines by brand name, salt composition, or use, or load your own CSV dataset locally in the browser.
- **Scan prescriptions / reports**: On-device OCR fallback via Tesseract.js (plus `window.claude` support when hosted in a compatible environment).
- **Refill reminders**: Track medicine purchase dates and refill intervals in browser `localStorage`.
- **Nearby pharmacies**: Quick link to search pharmacies on Google Maps plus India emergency number (`112`) notice.
- **PWA support**: Includes `manifest.json`, `icon.svg`, and `sw.js` for offline app-shell caching.

> **Disclaimer:** Information only. Sample data for a prototype, not a substitute for advice from a doctor or pharmacist.

## Deploy

### GitHub + Vercel (Recommended)
1. Push this folder to a GitHub repository.
2. Import the repository in [Vercel](https://vercel.com/new) with **Framework Preset: Other** and **Output Directory: `.`**.
3. Every push to your default branch will automatically deploy.

### Vercel CLI
```bash
npx vercel --prod
```
