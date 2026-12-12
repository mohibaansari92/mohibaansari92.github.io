# Deploy Mohiba's portfolio (free) and make it findable

This folder is the whole website. No build step. Everything is static and free to host.

```
index.html       the portfolio (fonts, photo and animations are inside it)
og-image.jpg     preview image shown when the link is shared on LinkedIn, WhatsApp, X
favicon.svg      browser tab icon
robots.txt       tells search engines they may crawl the site
sitemap.xml      lists the page for search engines
.nojekyll        tells GitHub Pages to serve the files as they are
```

## Option A: GitHub Pages (recommended)

The site URL will be `https://mohibaansari92.github.io/`, which already matches the links inside `index.html`.

1. On GitHub, click **New repository**. Name it exactly `mohibaansari92.github.io`. Make it **Public**.
2. Click **uploading an existing file**. Drag in everything in this folder (all six files, including `.nojekyll`), then **Commit changes**.
3. Open the repository **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. Wait 1 to 3 minutes. Open `https://mohibaansari92.github.io/`.

## Option B: Netlify Drop (30 seconds)

Go to `app.netlify.com/drop`, drag this folder onto the page, and you get a free URL.
If you use another address (Netlify, a custom domain), search for `mohibaansari92.github.io` in
`index.html`, `robots.txt` and `sitemap.xml` and replace it with your real URL.
(`index.html` gets this from `SITE` in `build.py`; editing it by hand is fine too.)

## Make recruiters find you

Nobody can guarantee a search ranking, but these steps give you the best free chance.
Search engines trust a name when several of your profiles agree with each other.

1. **Link all your profiles to the site.** Put the portfolio URL in:
   - LinkedIn: Contact info → Website, and the Featured section
   - GitHub: profile Website field, plus a short bio line ("AI researcher, NLP, RAG")
   - OpenReview: profile Homepage field
   - the top of your resume PDF, next to your email
   The site already links back to all three (`rel="me"`), so each pair confirms the other.
2. **Google Search Console** (free, `search.google.com/search-console`):
   add your URL as a property, verify it, then **Sitemaps → submit `sitemap.xml`**,
   then **URL inspection → Request indexing**. A new site usually appears within days to a few weeks.
3. **Bing Webmaster Tools** (`bing.com/webmasters`): import from Search Console in one click.
4. **Use your full name consistently**: "Mohiba Ansari" on the portfolio, LinkedIn headline, GitHub and the paper.
   Your headline can be: *AI Researcher | NLP, RAG, Knowledge Graphs | Co-author, Global PIQA*.
5. Add a GitHub repo for each project with a README that links to the portfolio. Pin them on your profile.
6. Test the link preview: paste your URL into a LinkedIn post draft or WhatsApp. It should show `og-image.jpg`.
   If an old preview shows, use LinkedIn's Post Inspector to refresh it.

## What each link on the site points to

| Where | Link |
|---|---|
| LinkedIn | https://www.linkedin.com/in/mohiba-ansari-71333b268 |
| GitHub | https://github.com/mohibaansari92 |
| OpenReview | https://openreview.net/profile?id=%7EMOHIBA_ANSARI1 |
| Global PIQA paper | https://arxiv.org/abs/2510.24081 |

The "View on GitHub" buttons point to your GitHub profile. To send each one to its own repository,
open `index.html`, search for `View on GitHub`, and replace the profile URL with the repo URL.
