# Zafar Brothers Private Limited — Application Portal

A responsive, animated, single-page application gateway built with plain HTML, CSS, and JavaScript. No build step or framework is required.

## Applications

- **ZB Business Portal:** https://zb.bom.frappe.cloud
- **Waste Elimination:** https://we.bom.frappe.cloud

Both application cards open their respective applications in a new browser tab.

## Test locally

1. Extract the ZIP folder.
2. Open `index.html` directly in your browser.

For a local development server, run this from the project folder:

```bash
python3 -m http.server 5500
```

Then visit `http://localhost:5500`.

## Push to GitHub

Create an empty repository on GitHub, then run these commands from this folder (replace the URL with your repository URL):

```bash
git init
git add .
git commit -m "Create Zafar Brothers application portal"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Deploy on Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import the GitHub repository you created above.
3. Keep the framework preset as **Other** (or **No Framework**).
4. Leave Build Command and Output Directory empty; the site is static HTML.
5. Click **Deploy**.

Vercel will automatically redeploy whenever you push changes to the connected GitHub branch.

## Files

- `index.html` — page structure and application links
- `styles.css` — luxury visual design, responsive styling, and animations
- `script.js` — scroll reveal and automatic copyright year

The Google Fonts connection is optional; system-font fallbacks are included if the font service is unavailable.
