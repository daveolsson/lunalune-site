# LunaLune website

The website for LunaLune (https://lunalune.ca), "Asia Brands · Global Reach".
LunaLune helps Asian brands enter Canada: market entry, brand representation and launch support.

It is a plain static site: hand-written HTML, CSS inside each page, and images. There is no build step.

## Folder structure

- `index.html`: English home page
- `zh.html`, `zh-hant.html`: home page in Simplified and Traditional Chinese
- `company.html`, `company-zh.html`, `company-zh-hant.html`: company page in English, Simplified and Traditional Chinese
- `wechat-zh.html`, `wechat-zh-hant.html`: WeChat page in Simplified and Traditional Chinese
- `journal.html`: Journal index (lists all articles)
- `article-*.html`: Journal articles, one file each
- `article-brand-analysis-big-way.html`, `article-brand-analysis-kiokii.html`, `article-brand-analysis-flower-knows.html`: the three brand analyses (Big Way, Kiokii, Flower Knows)
- `thanks.html`, `thanks-zh.html`, `thanks-zh-hant.html`: page shown after the contact form is sent
- `404.html`: page-not-found page
- `assets/`: images and logos; `assets/PHOTO_CREDITS.md` notes where photos came from
- `feed.xml`: RSS feed for the Journal
- `sitemap.xml`, `robots.txt`: for search engines
- `googleb7261eab2514c0e3.html`: Google Search Console site check
- `netlify.toml`: Netlify settings (publish folder and HTTP headers)

## Preview locally

From this folder, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

The contact forms use Netlify Forms, so they only send on the live site, not in a local preview.

## How it deploys

Netlify hosts the site. `netlify.toml` publishes this folder as is (`publish = "."`), with no build command.

The Netlify project for lunalune.ca is linked to this repository (since Dec 18, 2026):

- Every merge into `main` goes live on lunalune.ca automatically.
- Every pull request gets its own Deploy Preview link from Netlify, so you can check a change before merging.
- The repository is public (Netlify's free plan only builds commits from other people on public repos). It holds only the website files, nothing private.
- No more manual uploads. A drag-and-drop upload would still work, but the next merge would replace it.

## Making changes

1. Make a branch for the change.
2. Edit and preview locally.
3. Open a pull request on GitHub and check its Netlify Deploy Preview.
4. Review it, then merge into `main`. Netlify publishes it.
