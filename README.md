# All‑in‑one GitHub Pages Deployment (No Backend)

This is a **static, client‑side** astrologer app. Users can:
- Enter birth details and choose a method.
- Generate a **shareable link**.
- Open a **results page** that computes a **demo prediction** entirely in the browser.

## Files
- `index.html` — input form; generates deep links to `results.html`.
- `results.html` — reads query params, builds the payload, and renders a **demo prediction**.
- (No server required. Works on GitHub Pages.)

## Deploy to GitHub Pages (root)
```bash
# Create repo and push
mkdir astro-all-in-one && cd astro-all-in-one
cp /path/to/index.html /path/to/results.html /path/to/README.md .
git init
git add .
git commit -m "All-in-one GH Pages"
git branch -M main
git remote add origin https://github.com/<your-username>/astro-all-in-one.git
git push -u origin main
```
Then in GitHub:
- **Settings → Pages → Source: Deploy from a branch**
- Branch: `main`, Folder: `/ (root)` → **Save**
- Your URL: `https://<your-username>.github.io/astro-all-in-one/`

## Shareable example
```
https://<your-username>.github.io/astro-all-in-one/results.html?name=Saurabh&gender=Male&dob=1993-08-16&tob=04:04&place=Chanpatia,Bihar,India&method=shailendra-jha
```

## Customize the “engine”
This build ships with a **demo** client‑side logic (Sun-sign + numerology + method tips).  
Edit `results.html → buildDemoPrediction()` to plug in your own rules or an external API later.

## Notes
- Everything runs **client-side**; there’s no privacy-sensitive upload.
- If you later add an API, make a POST request from `results.html` and replace the demo text with the response.
