# The Nachmund Gauntlet — Live Campaign Dashboard

Modern dark-mode dashboard built for **North Bay Games & Hobbies** (`nbgamesandhobbies.ca`).

## Quick 3-Step Setup (Google Sheets -> GitHub Pages -> Lightspeed)

### Step 1: Turn Your Google Sheet into a Live JSON API
1. Open your Google Sheet (`40K Narrative Campaign`).
2. Click **Extensions > Apps Script**.
3. Delete any code in the editor and paste the entire contents of `Code.gs` from this package.
4. Click **Deploy > New deployment**.
   - Select type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Click **Deploy** and authorize access. Copy the generated **Web app URL** (`https://script.google.com/macros/s/.../exec`).

### Step 2: Connect & Upload to GitHub Pages
1. Open `index.html` in a text editor and paste your Web app URL into line 354:
   ```js
   const LIVE_API_URL = "https://script.google.com/macros/s/YOUR_ID_HERE/exec";
   ```
2. Create a new public repository on GitHub (e.g., `nachmund-dashboard`).
3. Upload `index.html` to the repository and commit.
4. Go to **Settings > Pages > Build and deployment**.
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)` -> Click **Save**.
5. After ~1 minute, GitHub gives you your live HTTPS dashboard link (e.g. `https://YOUR_USERNAME.github.io/nachmund-dashboard/`).

### Step 3: Embed on `nbgamesandhobbies.ca` (Lightspeed eCom)
Add a Custom HTML / Embed block on your Lightspeed Instant Site page and paste:
```html
<iframe
  src="https://YOUR_USERNAME.github.io/nachmund-dashboard/"
  style="width: 100%; height: 2100px; border: none; border-radius: 14px; background: #090d11;"
  title="Nachmund Gauntlet Campaign Dashboard"
  loading="lazy">
</iframe>
```
