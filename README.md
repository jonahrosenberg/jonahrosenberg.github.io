# Jonah Rosenberg — Personal Website

A static, multi-page portfolio site. No build step, **no external CSS file** — every page
carries its own styles inline, so nothing can fail to load.

## Structure
```
index.html        Home
about.html        About + Education + Skills
experience.html   Experience
projects.html     Projects & Publications
interests.html    Interests
contact.html      Contact
assets/           Headshot, portrait, résumé PDF, marathon photo, JWSH 339 paper PDF
reports/          Self-contained HTML project reports + the embedded JWSH 339 paper viewer
.nojekyll         Tells GitHub Pages to serve files exactly as-is
```

## Publishing with GitHub Pages — clean re-deploy

Your repo (`jonahrosenberg.github.io`) already exists but ended up with the wrong files.
The safest fix is to replace everything in it with the contents of this folder. From inside
the unzipped `dist` folder:

```bash
cd dist
git init
git add -A                       # -A includes .nojekyll and every file
git commit -m "Clean redeploy"
git branch -M main
git remote add origin https://github.com/jonahrosenberg/jonahrosenberg.github.io.git
git push -f -u origin main       # -f overwrites the broken contents
```

After it builds (~1 min), `https://jonahrosenberg.github.io` will show the **home page**
("A data scientist with a mathematician's habits"), fully styled.

### Verify
- The repo's top level should list `index.html`, `about.html`, …, `.nojekyll`, `assets/`, `reports/` — **not** a `dist/` folder.
- Visit the site; the home page should be styled with the dark nav bar and serif headline.

## Notes
- Fonts (Newsreader, Libre Franklin, IBM Plex Mono) load from Google Fonts at runtime; an internet connection is needed for the exact typefaces (otherwise the browser uses sensible fallbacks).
- To update the résumé, replace `assets/Jonah-Rosenberg-Resume.pdf` (keep the filename).
- Because styles are inlined per page, if you ever restyle the site, the change must be made in each HTML file (or re-exported from the source project).
