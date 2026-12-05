# Mel-A Mes — SEO optimizovana verzija (za GitHub Pages)

Jedan responzivan `index.html` + `images/` (WebP) + SEO fajlovi. Zamenjuje postojeći sadržaj repozitorijuma `melames`.

## Fajlovi
- index.html — stranica (desktop + mobilni), sa SEO head, JSON-LD, canonical, OG/Twitter
- images/ — slike u WebP formatu (+ logo.png za Google Business Profile)
- favicon.ico, favicon-16/32/48/96/192/512, apple-touch-icon.png, favicon.svg, site.webmanifest
- og-image.jpg (1200×630)
- robots.txt, sitemap.xml
- CNAME (mesara-mel-a-mes.com) — NE brisati

## Deploy (GitHub Pages) — tek po finalnom odobrenju
1. U repo-u `anagrbicc/melames` napravi backup granu pre izmena:
   - na GitHub-u: Branch dropdown → ukucaj `seo-local-optimization` → Create branch (sa `main`).
2. Na grani `seo-local-optimization`: Add file → Upload files → prevuci SVE iz ovog foldera (index.html, images/, favicon*, og-image.jpg, robots.txt, sitemap.xml, site.webmanifest, CNAME). Commit.
3. Obriši stari `mobile.html` ako postoji (Delete file) — nije više potreban.
4. Pregledaj na `https://mesara-mel-a-mes.com` (hard refresh). Kad je OK, Merge grane u `main` (Pull request → Merge).
5. Settings → Pages: proveri da je „Enforce HTTPS" uključen.

Rollback: ako nešto nije u redu, vrati `main` na prethodni commit ili ne merge-uj granu.
