# WEB1: the DataArcus Desk product page, unlisted (/desk/)

## Summary
- **Approval:** the owner, 3 Dec: "create like a page on our website not listed for now but talking about the desk with pictures
  and good marketing like a real product page like odoo and zoho" (the hub's brief, session_015Q77oNR7YVFznptSuZoZZ2).
- **Base:** `claude/web1-desk-page` from `origin/main` at cc5f62e. One PR to main, "Desk product page (unlisted)"; never merge.
- **Scope:** `desk/index.html` (English only), one list of unlisted pages (`scripts/unlisted-pages.json`: build/ and desk/) read by
  the site checks in place of the hard-coded build/ exception, a test that an unlisted page stays unlisted, the CSP and ?v= stamps.
  Not the sitemap, llms.txt, any nav, footer or link; no Arabic page; no new external script or font.
- **Expected checks:** `node scripts/test-site-config.mjs` (80 -> 81 pages, sitemap 77 URLs unchanged); `node scripts/csp.mjs`;
  `node scripts/stamps.mjs`; `npm run lint`; `npm test -- site lang-switcher spacing anchors`; screenshots at 360 and 1366.
- **Resume:** pictures in (the hub's commit 4136708 plus a crop for Allocate); PR 148 marked ready; the owner merges.

## Plan (written before the work, 2026-12-03)
1. The site's checks treat every page outside build/ as public (sitemap, Arabic copy, switcher). Replace the build/ special
   case with `scripts/unlisted-pages.json` (["build/index.html", "desk/index.html"]), read by test-site-config.mjs,
   scripts/tests/lib.mjs (langsOf), lang-switcher.mjs and gulf-like-for-like.mjs. locale-routes.js hasArCopy() is not
   reached: the page loads no language scripts, like build/.
2. New in test-site-config.mjs: each unlisted page has robots noindex, is not in sitemap.xml or llms.txt, and no other
   page links to it (desk/ must also say nofollow).
3. The page: hero, three pains, six feature rows, Built for the Gulf, How it starts, five FAQs, closing call (mailto
   hello@dataarcus.com). Site CSS and shared nav/footer; no analytics loader, no AOS, no forms.
Expected: site config PASS with 81 pages; every other check unchanged.

## Results (2026-12-03)
- `desk/index.html`: hero, three gaps, six feature rows, Built for the Gulf (WhatsApp marked Coming), How it starts, five
  FAQs, closing call (mailto hello@dataarcus.com, subject "DataArcus Desk demo"). No analytics, AOS, form or inline script;
  bootstrap.js and site-navigation.js only. The shared site menu (site.mjs requires it on every page) and a slim footer.
- Unlisted: robots "noindex, nofollow"; not in sitemap.xml or llms.txt; no page links to /desk/ (all enforced by the new
  checks in test-site-config.mjs, read from `scripts/unlisted-pages.json`).
- Measured: test-site-config PASS (81 pages, sitemap 77 URLs); csp.mjs every page current; stamps PASS 1429; npm run lint exit 0; npm test spacing 1123, lang-switcher 1442, anchors 124, gulf-like-for-like 116, site 652 PASS;
  Chromium at 360 and 1366, light and dark scheme: scrollWidth = viewport, no console error. The site is dark only, so the
  page looks the same under both schemes.
- Seen, not in scope: screenshots (add_repo refused); Arabic page (needs the owner's yes).

## Pictures (2026-12-03, after the hub's commit 4136708)
- The hub added five screenshots from the Desk's reviewed visual baselines (made-up data). I looked at each one: Northstar Demo
  Motors, labelled "Made-up data", invented names and brands. The customer page shows a zero-filled demo phone, +971 50 000 0605.
- Wired in: hero inbox-en; Insights row insights-en (it replaces the Today row, which had no picture); Customers row customer-en
  (the copy now matches the picture: owners, quick actions, timeline); Allocate row allocate-en.webp (14 KB, the Inbox's
  Salespeople card cropped from inbox-en); Arabic row inbox-ar; phone row inbox-phone. The import row is text only. No placeholder left.
- New guard in test-site-config.mjs: no placeholder in desk/, and every <img> there has alt text, an existing file and is
  under 200 KB (checked red with a placeholder and an empty alt, then green).
