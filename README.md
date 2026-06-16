# Saminur Islam — Developer Portfolio

A single-page personal portfolio for software / IT / data (Werkstudent) job applications in Germany.

**Files**
- `index.html` — page structure (HTML) + the small JS for the menu/scroll animations
- `style.css` — all styling (colors, layout, animations) lives here
- `Saminur_Islam_CV.pdf` — CV served by the "Download CV" buttons

---

## Preview locally

Just double-click `index.html`, or for a proper local server:

```powershell
cd "D:\Working Student\portfolio"
python -m http.server 8000
# then open http://localhost:8000
```

---

## Deploy free on GitHub Pages (recommended)

Your username is `hypepool`, so the site can live at **https://hypepool.github.io**.

1. Create a new **public** repo named exactly `hypepool.github.io` on GitHub.
2. Upload `index.html`, `style.css` and `Saminur_Islam_CV.pdf` to it (drag-and-drop in the GitHub web UI works), or via Git:

   ```powershell
   cd "D:\Working Student\portfolio"
   git init
   git add .
   git commit -m "Add portfolio website"
   git branch -M main
   git remote add origin https://github.com/hypepool/hypepool.github.io.git
   git push -u origin main
   ```

3. In the repo: **Settings → Pages → Source = "Deploy from a branch" → main / root → Save**.
4. Wait ~1 minute. Your portfolio is live at **https://hypepool.github.io** 🎉

> Prefer a different repo name (e.g. `portfolio`)? It still works — the URL just becomes
> `https://hypepool.github.io/portfolio/`. Pick whichever you like.

---

## Alternative one-click hosts

- **Netlify** — drag the `portfolio` folder onto https://app.netlify.com/drop
- **Vercel** — `vercel` CLI, or import the GitHub repo
- **Cloudflare Pages** — connect the repo, no build command needed

---

## Before you publish — quick checklist

- [ ] Add your **LinkedIn** (and **Xing**, popular in Germany) — see "Customising" below
- [ ] Confirm every GitHub project link resolves (some repos may be private — make them public)
- [ ] Re-export your CV PDF if you update it, keeping the filename `Saminur_Islam_CV.pdf`
- [ ] Once live, put the link in your CV header, LinkedIn, Xing and email signature

---

## Customising

- **Colors / theme** — in `style.css`, the `:root { ... }` block at the top (change `--accent` to re-theme).
- **Text & content** — in `index.html`, search for the section you want (`<!-- ABOUT -->`, `<!-- PROJECTS -->`, etc.).
- **Add LinkedIn / Xing** — in `index.html`, copy one of the `<a>` blocks in the `.socials` section (Contact)
  and the nav, then point `href` at your profile URL.
- **New project** — in `index.html`, duplicate one `<article class="proj"> ... </article>` block.

The page is responsive (mobile-friendly), has SEO meta tags, social-preview tags,
and a "Werkstudent available" status badge tuned for the German market.
