# WAE Architects — Warm Architectural Studio Website

A sophisticated architecture studio website with a warm, natural material palette, editorial typography, and disciplined whitespace — inspired by Norm Architects, John Pawson, and Studio MK27.

## What's in this folder

| File / Folder | What it is |
| --- | --- |
| `index.html` | The main one-page website (9 art-directed sections). |
| `privacy-policy.html` | Privacy policy page, styled to match. |
| `robots.txt` | Search engine crawl directives. |
| `sitemap.xml` | Site map for Google. |
| `og-image.jpg` | Social media share image (1200×630, warm palette). |
| `assets/` | All images (logos, founder portrait, warm architectural photography). |
| `README.md` | This file. |

### What's inside `assets/`

| File | What it is |
| --- | --- |
| `wae-logo-light.png` | Official WAE Architects landscape logo — light/white variant (for dark backgrounds). 1558×500. |
| `wae-logo-dark.png` | Official WAE Architects landscape logo — dark/charcoal variant (for light backgrounds). 1558×500. |
| `founder-shojib.jpg` | Ar. Ashiqur Rahaman Shojib's professional portrait. |
| `warm/hero-villa-warm.jpg` | Cinematic hero: luxury villa at twilight with warm travertine and wood. |
| `warm/villa-exterior.jpg` | Modern villa at dusk with warm interior lighting. |
| `warm/apt-modern-2.jpg` | Contemporary apartment with warm stone facade. |
| `warm/concrete-wood.jpg` | Modern house combining concrete and timber. |
| `warm/home-windows.jpg` | Minimalist living room with floor-to-ceiling glass. |
| `warm/building-exterior.jpg` | Architectural facade with warm brick tones. |
| `warm/house-evening-2.jpg` | Modern house at evening with warm string lights. |

All architectural photographs are from **Unsplash** and **Pexels** — both free for commercial use without attribution. Each is clearly labeled in the Design Direction section as an "illustrative reference," never as a completed WAE project.

---

## Design system

### Color palette (warm architectural)

| Color | Hex | Usage |
| --- | --- | --- |
| Olive Charcoal | `#393A32` | Primary text, dark sections, header (scrolled) |
| Warm Limestone | `#E9E3D8` | Section background (services, process) |
| Natural Taupe | `#A68C70` | Accent color, CTAs, decorative elements |
| Soft Ivory | `#F7F6F2` | Lightest background (philosophy, founder, consultation) |
| Muted Sage | `#74786A` | Secondary accent |

### Typography
- **Cormorant Garamond** (editorial serif) — headlines, statements, names
- **Inter** (modern sans-serif) — body text, navigation, labels

### Readability (WCAG AA compliant)
- Body text: Olive Charcoal (#393A32) on Soft Ivory/Limestone — 9–10.6:1 contrast
- Body text on dark: White (#FFFFFF) on Olive Charcoal — 11.5:1 contrast
- Body text size: 17px desktop, line-height 1.75
- Accent colors (Taupe, Sage) used only for large text and decorative elements

### Logo system
- **Light logo** (wae-logo-light.png): Used on transparent header over hero, and in footer
- **Dark logo** (wae-logo-dark.png): Used when header scrolls to light background
- Desktop height: 52px (transparent) / 46px (scrolled)
- Mobile height: scales proportionally
- Auto-swap via CSS based on header scroll state

---

## Sections

1. **Cinematic hero** — full-viewport warm architectural photograph, oversized serif headline
2. **Philosophy** — editorial statement with founder signature
3. **Design Direction** — asymmetric portfolio grid (1 featured + 5 references)
4. **Services** — five horizontal rows, consultation marked FREE
5. **Why WAE** — six numbered principles on Olive Charcoal
6. **Founder** — portrait with "10+ Years Practice" badge, drop-cap bio
7. **Process** — six numbered steps with italic serif numerals
8. **Consultation** — split layout: contact details + dark form card
9. **Footer** — minimal, with brand message and hours

---

## Part 1 — Publish on GitHub Pages (15 minutes, no code)

1. Create a free GitHub account at **https://github.com/signup** if you don't have one.
2. Create a new repository:
   - Click **+ → New repository**
   - Name it `waearchitects` (or anything you like)
   - Set it to **Public** (required for free GitHub Pages)
   - Click **Create repository**
3. Upload all the website files:
   - Click **uploading an existing file**
   - Drag in **everything** from this folder: `index.html`, `privacy-policy.html`, `robots.txt`, `sitemap.xml`, `og-image.jpg`, `README.md`, and the entire `assets/` folder (including the `warm/` subfolder inside it)
   - **Important:** the `assets/` folder must stay intact — do not rename it or move images out of `warm/`
   - Click **Commit changes**
4. Turn on GitHub Pages:
   - In the repository, go to **Settings → Pages**
   - Under **Source**, choose **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Click **Save**
5. Wait ~1 minute. Your site goes live at `https://YOUR-USERNAME.github.io/waearchitects/`

### How the contact form works on GitHub Pages

GitHub Pages is a static host with **no backend**, so the consultation form uses **Formsubmit.co** — a free service that emails each submission to `architect.shojib@gmail.com` with no signup and no server code.

**One-time activation (do this after your first real test submission):**
1. After deploying, fill in the consultation form on your live site and click **Send My FREE Consultation Request**.
2. Within a minute, Formsubmit sends a **confirmation email** to `architect.shojib@gmail.com` with subject "Confirm your Formsubmit email".
3. Open that email and click the confirmation link. **You only do this once, ever.**
4. From then on, every form submission arrives directly in your inbox as a formatted table — no further action needed.

If you skip step 3, the first few submissions are held by Formsubmit and not delivered. Confirm once and you're set permanently.

**Prefer not to wait?** There is also a "Send on WhatsApp" button right under the submit button — it opens WhatsApp to `+880 1844 939101` with the visitor's typed details pre-filled into the message. This works instantly on any host with zero setup.

---

## Part 2 — Connect `waearchitects.com` (30–60 minutes)

1. At your domain registrar (where you bought `waearchitects.com`), go to **DNS settings**.
2. **Option A (recommended — apex domain):** Add an **A record** pointing `@` (the apex/root domain) to GitHub's Pages IPs. Add four A records:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. **Option B (for `www` subdomain):** Add a **CNAME record** `www` → `YOUR-USERNAME.github.io`.
4. In GitHub: **Settings → Pages → Custom domain** → enter `waearchitects.com` → **Save** → tick **Enforce HTTPS**.
5. DNS propagation takes 1–24 hours. GitHub issues the SSL certificate automatically once DNS resolves.

Full reference: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

---

## Part 3 — Google Search Console + Analytics (30 minutes)

### Search Console
1. Go to **https://search.google.com/search-console** → **Add property → URL prefix** → `https://waearchitects.com`.
2. Choose **HTML tag** verification. Copy the code.
3. In `index.html`, replace `[PLACEHOLDER: Google Search Console verification code]` with your code.
4. Commit and push (or re-upload) the file, then click **Verify**.

### Google Analytics 4
1. Go to **https://analytics.google.com** → create a Web stream → get your Measurement ID (`G-XXXXXXXXXX`).
2. In `index.html`, remove the `<!--` and `-->` comment markers around the GA4 block and replace `G-XXXXXXX` with your ID.
3. Commit and push.

---

## Part 4 — Remaining placeholders (3 only)

| Placeholder | Location | What to do |
| --- | --- | --- |
| Google Search Console code | `index.html` ~line 29 | See Part 3. |
| Facebook page URL | Footer + JSON-LD | Replace `[PLACEHOLDER: Facebook page URL]` or remove the `<li>`. |
| LinkedIn profile URL | Footer + JSON-LD | Replace `[PLACEHOLDER: LinkedIn profile URL]` or remove the `<li>`. |

---

## Part 5 — Editing later

1. Open `index.html` in Notepad (Windows), TextEdit (Mac, plain text mode), or VS Code.
2. Find the text you want to change, edit, save.
3. In your GitHub repository, click the file → **Edit** (pencil icon) → paste the new content → **Commit changes**. GitHub Pages rebuilds the site automatically within ~1 minute.

Alternatively, edit locally and push with `git`. Always keep a backup copy (Google Drive, Dropbox) before editing.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Site shows old version | Hard refresh (Ctrl+F5 / Cmd+Shift+R), or wait ~1 minute for GitHub Pages to rebuild. |
| Form submission shows no thank-you banner | The Formsubmit redirect needs the `_next` value. It's set automatically from the current host — make sure the site is loaded over `http://` or `https://` (not `file://`). |
| Form submission never arrives by email | You haven't confirmed Formsubmit yet. Submit once, then check `architect.shojib@gmail.com` for a "Confirm your Formsubmit email" message and click the link. After that, all submissions arrive automatically. |
| Domain shows "not secured" | DNS still spreading; wait a few hours. GitHub issues the SSL certificate automatically once the custom domain is verified. |
| WhatsApp button doesn't open | Link is `https://wa.me/8801844939101` — no `+`, spaces, or dashes. |
| Images not showing | Make sure the `assets/` folder (with `warm/` inside) was uploaded to the repo root. Do not rename folders. |
| Logo not showing | Both `wae-logo-light.png` and `wae-logo-dark.png` must be in `assets/`. |
| Custom domain gives 404 | In **Settings → Pages**, make sure the custom domain is entered and saved, and DNS A-records point to the GitHub Pages IPs listed in Part 2. |

---

## Files to put online

```
waearchitects-site/
├── index.html
├── privacy-policy.html
├── robots.txt
├── sitemap.xml
├── og-image.jpg
├── README.md
└── assets/
    ├── wae-logo-light.png
    ├── wae-logo-dark.png
    ├── founder-shojib.jpg
    └── warm/
        ├── hero-villa-warm.jpg
        ├── villa-exterior.jpg
        ├── apt-modern-2.jpg
        ├── concrete-wood.jpg
        ├── home-windows.jpg
        ├── building-exterior.jpg
        └── house-evening-2.jpg
```
