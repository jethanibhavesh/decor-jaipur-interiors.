# Decor Jaipur Interiors

Static website for **Decor Jaipur Interiors** (Mansarovar, Jaipur) — fluted wall panels, PVC & wood wall paneling, PVC false ceilings, designer wallpaper, and WPC louvers.

## Project Structure

```text
.
├── assets/
│   ├── hero-living-room.jpg
│   ├── bedroom-wallpaper.jpg
│   ├── false-ceiling.jpg
│   └── material-samples.jpg
├── index.html
├── styles.css
├── favicon.svg
├── robots.txt
├── vercel.json
├── .gitignore
└── README.md
```

## Deploy to GitHub & Vercel

### 1. Push to GitHub
Create a new repository on GitHub, then run from inside this folder:

```bash
git init
git add .
git commit -m "Initial Decor Jaipur Interiors website"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Go to [vercel.com/new](https://vercel.com/new) and import your GitHub repository.
2. Keep **Framework Preset** as `Other` (no build command or output directory override needed — root files are served directly).
3. Click **Deploy**. `vercel.json` automatically configures clean URLs, security headers, and long-term asset caching.

Alternatively, deploy directly from your terminal using Vercel CLI:

```bash
npx vercel --prod
```

## Local Preview

Open `index.html` directly or serve the folder locally:

```bash
npx serve .
```
