# kakasevski.com

Personal website. Plain HTML, CSS and a small vanilla JS file — no build step,
no dependencies, no trackers.

## Structure

```
.
├── index.html                 # single-page site (hero, about, work, contact)
├── 404.html                   # custom not-found page
├── CNAME                      # custom domain for GitHub Pages
├── assets/
│   ├── css/styles.css         # theme variables, layout, responsive rules
│   ├── js/main.js             # theme toggle, mobile nav, scroll reveal
│   └── favicon.svg            # monogram favicon
└── .github/workflows/deploy.yml
```

## Local preview

Any static server works. With Python installed:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## What to customize

Search for `TODO` in `index.html`:

- [ ] Bio paragraphs in `#about`
- [ ] The three project cards in `#work` (title, description, tags, link)
- [ ] Contact email in `#contact`
- [ ] LinkedIn URL in `#contact`

Colors live at the top of `assets/css/styles.css` as CSS custom properties —
change `--accent` and the gradient in `.gradient-text` to re-skin the whole site.

## Deployment (GitHub Pages)

The workflow in `.github/workflows/deploy.yml` deploys every push to `main`.

One-time setup:

1. Repository **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main` (or run the workflow manually from the Actions tab).

### Custom domain

`CNAME` already contains `kakasevski.com`. At your DNS provider add:

| Type  | Name | Value                     |
|-------|------|---------------------------|
| A     | @    | `185.199.108.153`         |
| A     | @    | `185.199.109.153`         |
| A     | @    | `185.199.110.153`         |
| A     | @    | `185.199.111.153`         |
| CNAME | www  | `gkakasevski.github.io`   |

Then enable **Enforce HTTPS** in Settings → Pages once the certificate is issued.

## License

Content © Gorgi Kakasevski. Code is free to borrow.
