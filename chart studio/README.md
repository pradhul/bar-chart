# Chart Studio

Create bar and pie charts from Excel/CSV data. Upload a file, edit the data, customize colors, and export as PNG or PDF.

## Deploy to Netlify

**Option 1: Drag and drop**

1. Go to [app.netlify.com](https://app.netlify.com) and sign in.
2. Drag the **bar-chart** folder (the one containing `index.html` and `netlify.toml`) onto the “Deploy” area.
3. Netlify will build and give you a live URL (e.g. `https://random-name-12345.netlify.app`).

**Option 2: Git**

1. Push this project to GitHub/GitLab/Bitbucket.
2. In Netlify: **Add new site** → **Import an existing project**.
3. Connect the repo; set **Publish directory** to `.` (or leave default if the repo root is this folder).
4. Deploy.

Your site will be served at the root: `https://your-site.netlify.app/` loads `index.html`.

## Local run

- Open `index.html` in a browser, or
- From the project folder: `npx serve .` or `python3 -m http.server 8080`, then visit `http://localhost:8080`.
