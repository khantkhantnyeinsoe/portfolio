# Khant Khant Nyein Soe — Portfolio

Personal portfolio site for **Khant Khant Nyein Soe**, Senior Java Developer specializing in financial technology and payment systems.

Built as a static site (HTML / CSS / vanilla JS) — no build step, no dependencies — so it deploys directly to GitHub Pages.

## Local preview

Open `index.html` directly in a browser, or run a tiny local server:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000>.

## Deploy to GitHub Pages

1. **Create a new GitHub repository** (e.g. `kkns-portfolio` or `<your-username>.github.io` for a user site).

2. **Push the contents of this folder:**
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Under **Source**, select **Deploy from a branch**
   - Choose branch `main` and folder `/ (root)`
   - Click **Save**

4. Your site will be live in 1–2 minutes at:
   - `https://<your-username>.github.io/<repo-name>/` (project site), or
   - `https://<your-username>.github.io/` (if you named the repo `<your-username>.github.io`)

> The `.nojekyll` file tells GitHub Pages to skip Jekyll processing and serve files as-is.

## Custom domain (optional)

1. Create a `CNAME` file in the repo root containing your domain (e.g. `khant.dev`).
2. Configure DNS at your registrar:
   - **Apex domain** → `A` records pointing to GitHub's IPs (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)
   - **Subdomain** (e.g. `www.khant.dev`) → `CNAME` to `<your-username>.github.io`
3. In **Settings → Pages**, set the **Custom domain**, and enable **Enforce HTTPS** once the cert is provisioned.

## File structure

```
.
├── index.html                       # Main page (all content sections)
├── styles.css                       # Styling
├── script.js                        # Scroll reveal, mobile nav
├── Khant_Khant_Nyein_Soe_CV.pdf     # Downloadable CV (linked from About section)
├── .nojekyll                        # Skip Jekyll on GitHub Pages
└── README.md
```

## Updating content

All content lives in `index.html`. Edit it directly — no templating, no build. Sections are clearly delimited with HTML comments (`<!-- HERO -->`, `<!-- ABOUT -->`, etc.).
