[README.md](https://github.com/user-attachments/files/29156154/README.md)
[README (1).md](https://github.com/user-attachments/files/29156155/README.1.md)
# Md. Siyam Hossain Nisha — Financial Analytics Portfolio

A responsive portfolio site showcasing Financial Analytics coursework and quantitative research projects — analytics-ready data pipelines, ARIMA/GARCH/LSTM forecasting, and responsible AI use in academic work.

This version ships as **three small files** instead of one giant file — this is the fix for the deployment issue from the previous version (see **Troubleshooting** below for why).

---

## 📁 What's in this package

```
.
├── index.html      # the site — HTML, CSS, and JS
├── avatar.jpg      # profile photo, referenced by index.html
├── .nojekyll       # tells GitHub Pages to skip Jekyll processing
└── README.md       # this file
```

**All three files (`index.html`, `avatar.jpg`, `.nojekyll`) must sit in the same folder at your repository root** — `avatar.jpg` is loaded by a relative path (`<img src="avatar.jpg">`), so if it's missing or in a different folder, the photo won't show but the rest of the site will still work.

`.nojekyll` is an empty file — that's correct, don't delete it just because it looks blank. It must keep its exact name, including the leading dot.

---

## 🚀 Deploy to GitHub Pages

1. Create a new repository (e.g. `username.github.io` for a root-domain site, or any name for a project site). **Make sure it's public** — GitHub Pages on a private repo requires GitHub Pro/Team/Enterprise.
2. Add all four files (`index.html`, `avatar.jpg`, `.nojekyll`, `README.md`) to the repository **root** — not inside a subfolder.
3. Push to GitHub:
   ```bash
   git init
   git add index.html avatar.jpg .nojekyll README.md
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
4. In the repo, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Click **Save**.
6. Wait 1–3 minutes, then visit:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<repo-name>/` (for any other repo name)

---

## 🩺 Troubleshooting

**Why the previous version likely failed:** the profile photo was embedded as one continuous block of text (base64) over 300,000 characters long on a single line inside `index.html`. That's valid HTML and works in most browsers, but extremely long single lines are a known source of silent failures in GitHub's web file editor, diff viewer, and occasionally Pages' build pipeline. This version uses a normal separate `avatar.jpg` file instead — smaller, faster, and far more reliable.

If the site still doesn't load, check these in order:

| Symptom | Likely cause | Fix |
|---|---|---|
| 404 page at your `github.io` URL | Pages isn't enabled, or wrong branch/folder selected | Settings → Pages → confirm Source = `main` / `root` |
| 404 page, repo name isn't `username.github.io` | You're visiting the wrong URL | Use `https://<username>.github.io/<repo-name>/` (note trailing slash + repo name) |
| Page loads but is blank | Repo is private without Pages-eligible plan | Make the repo public, or upgrade plan |
| Page loads but photo is broken/missing | `avatar.jpg` wasn't pushed, or isn't in the same folder as `index.html` | Re-check the file is committed and sits at repo root, not in a subfolder |
| Changes don't show up | Browser cache, or Pages hasn't rebuilt yet | Hard refresh (Ctrl/Cmd+Shift+R), wait 2–3 minutes after pushing |
| Still stuck | — | Check the **Actions** tab in your repo for a failed "pages build and deployment" run, which usually names the exact error |

---

## 🛠️ Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — no frameworks, no external CSS libraries
- **Google Fonts** — Poppins (display), Inter (body), JetBrains Mono (data/labels)
- **Inline SVG + Canvas** — all charts (price trend, volatility forecast, return forecast) are hand-drawn with the Canvas API, no charting library
- **CSS custom properties** — power the light/dark theme toggle

---

## ✏️ Customizing

| What to change | Where to look |
|---|---|
| Name, role text, hero stats | `<section class="hero" id="home">` |
| Bio & timeline | `<section ... id="about">` |
| Skill bars & percentages | `<section ... id="skills">`, edit `data-pct` values |
| Project content & real metrics | `<section ... id="projects">` |
| Chart data | `<script>` block at the bottom — `drawLineChart` / `drawBarChart` calls |
| Resume / GitHub / Drive links | search for `href="#"` and `showToast(...)` — replace with real URLs once available |
| Colors | `:root { --primary; --secondary; --accent; --bg; }` near the top of the `<style>` block |
| Profile photo | replace `avatar.jpg` with a new image of the same name, or change the `src` in the `<img>` tag in the hero section |

---

## 🤖 Responsible AI Disclosure

This site documents an explicit AI-use practice: AI tools were used for code generation, debugging, and content drafting throughout these projects, with every output independently reviewed and validated against the underlying notebooks, data-quality logs, and project memos before being presented. See the **AI Practice** and **Prompt Log** sections on the site itself for the full disclosure and a step-by-step audit trail.

---

## 📬 Contact

- **Email:** [siyamzahlen@gmail.com](mailto:siyamzahlen@gmail.com)
- **LinkedIn:** [linkedin.com/in/md-siyam-hossain-nisha-26b913363](http://www.linkedin.com/in/md-siyam-hossain-nisha-26b913363)

---

© 2026 Md. Siyam Hossain Nisha. Built with HTML, CSS, JavaScript, Python, and Responsible AI.
