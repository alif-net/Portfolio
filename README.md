# Shajjad Alif · Portfolio

Personal portfolio for Cloud, DevOps, Solutions Engineering, Technical Account Management and Customer Success roles.

A single self-contained `index.html` (no build step, no dependencies), plus the CV as PDF in English and German.

| File | What it is |
| --- | --- |
| `index.html` | The whole site: layout, styles, scripts and images in one file |
| `cv.pdf` | English CV, downloaded by the "CV (PDF)" button |
| `cv-de.pdf` | German CV, downloaded when the site is switched to DE |

## Deploy on Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create application** → **Pages** → **Import an existing Git repository**.
2. Connect GitHub and select `alif-net/portfolio` → **Begin setup**.
3. Settings:
   - **Project name:** `shajjad-alif` (gives `https://shajjad-alif.pages.dev`; cannot be changed later)
   - **Production branch:** `main`
   - **Framework preset:** None
   - **Build command:** `exit 0`
   - **Build output directory:** leave empty (the repository root)
4. **Save and Deploy**. Every push to `main` redeploys automatically.

## Contact form (Web3Forms)

The contact form posts to `https://api.web3forms.com/submit`. To receive messages:

1. Get a free access key at [web3forms.com](https://web3forms.com) (sent to your email).
2. In `index.html`, the access key is already set in the hidden `access_key` field; replace it there if you create a new key. The key is public by design, so it is safe in this repository.
3. Commit and push; Cloudflare redeploys within a minute.
