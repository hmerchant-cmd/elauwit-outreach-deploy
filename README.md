# Elauwit Outreach Script Library

Static single-page script library for BDR outreach. No build step, no dependencies.

## Files
- index.html : the full library (self-contained HTML/CSS/JS)
- robots.txt : blocks all crawlers
- vercel.json : sends X-Robots-Tag noindex header on every response
- outreach-messaging-context.txt : plain-text version of all copy, for AI context

## Deploy on Vercel (fastest)
1. Push this folder to a GitHub repo (private repo is fine, the deployed site is still public by URL).
2. In Vercel: Add New Project -> import the repo -> Framework Preset: Other -> Deploy.
3. Done. The site is live at the generated URL. Anyone with the link can view it. Search engines will not index it (meta tag + header + robots.txt).

## Deploy on GitHub Pages (alternative)
1. Repo -> Settings -> Pages -> Source: main branch, root.
2. Note: GitHub Pages ignores vercel.json, but the in-page noindex meta tag and robots.txt still apply.

No index page listing, no directory browsing: index.html is the only page served at the root.
