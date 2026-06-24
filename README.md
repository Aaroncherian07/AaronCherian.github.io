# Aaron Cherian — Portfolio site

A single self-contained `index.html`. No build step, no dependencies.
Works on any static host (GitHub Pages, Cloudflare Pages, Vercel, Surge, Netlify).

---

## Before you deploy

1. **LinkedIn URL** — open `index.html`, find the line near the top of the
   `<script>` that reads:
   ```js
   var LINKEDIN_URL = "https://www.linkedin.com/in/"; // <-- replace with your LinkedIn URL
   ```
   Paste your real profile URL between the quotes.

2. **CV download** — the "Download CV" button and the ⌘K "Download CV" command
   point to a file named **`Aaron_Cherian_CV.pdf`**. Put your CV PDF (named
   exactly that) in the same folder as `index.html`.

---

## Option A — GitHub Pages (web upload, no Git needed)

1. Create a GitHub account at github.com.
2. **+ → New repository.**
   - Name it `YOURUSERNAME.github.io`  → site at `https://YOURUSERNAME.github.io`
   - Or name it anything (e.g. `portfolio`) → site at `https://YOURUSERNAME.github.io/portfolio`
   - Make it **Public** → Create repository.
3. **Add file → Upload files** → drag in `index.html` and `Aaron_Cherian_CV.pdf`
   → Commit changes.
4. **Settings → Pages** → Source: **Deploy from a branch** → Branch `main`,
   folder `/ (root)` → Save.
5. Wait ~1 minute, refresh. Your live URL appears with a "Visit site" button.

## Option B — GitHub Pages (Git CLI)

```bash
git init
git add index.html Aaron_Cherian_CV.pdf README.md
git commit -m "Add portfolio site"
git branch -M main
git remote add origin https://github.com/YOURUSERNAME/YOURUSERNAME.github.io.git
git push -u origin main
```
Then enable Pages (step 4 above).
Update later: `git add . && git commit -m "update" && git push` → redeploys automatically.

---

## Custom domain (recommended)

Buy a domain (~£8–12/yr: Cloudflare Registrar, Namecheap, etc.).
In **Settings → Pages → Custom domain**, enter your domain and save.
GitHub then displays the exact DNS records to add at your registrar — use those
(they are the authoritative, current values). Enable **Enforce HTTPS** after it verifies.

---

## Other hosts (all free, single-file friendly)

- **Cloudflare Pages** — pages.cloudflare.com → drag-and-drop or connect the repo. Fast CDN, free domains/SSL.
- **Vercel** — vercel.com → import repo or drag the folder.
- **Surge** — fastest from terminal:
  ```bash
  npm install -g surge
  surge .
  ```
- **Netlify** — app.netlify.com/drop → drag the folder.

---

## Notes

- Contact form: the Netlify Forms approach only works on Netlify. On other hosts
  use Formspree (free tier) or a `mailto:` link instead.
- The site respects reduced-motion, is keyboard-navigable, and is responsive to mobile.
- Open the command menu with ⌘K (Mac) / Ctrl-K (Windows).
