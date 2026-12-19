# URBAN BOIZ — THE FOUNDERS' CLASS
*One class. One legacy. One family.*

A static, frontend-only alumni website for the Founders' Class of St. Michael's Boys Secondary School, Eziora, Ozubulu (journey began 20 September 2023).
HTML, CSS, JavaScript, Three.js and GSAP only. There is no backend, database or login.

Technology by DaveEase Technologies Limited. Website engineer: Agbata David (Davelins).

## Files
```
index.html        the page
css/main.css      styles
js/main.js        content data + animations + 3D
assets/           photos (leadership, gallery, school)
favicon.svg  robots.txt  sitemap.xml  .nojekyll
```

## Publish on GitHub Pages
1. Create a repository on github.com (for example `urban-boiz`), public.
2. Upload **everything in this folder** (drag the files and the `css`, `js`, `assets` folders into "Add file > Upload files"). `index.html` must be at the top level.
3. Go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/urban-boiz/`.
5. In `sitemap.xml` and `robots.txt`, replace `YOUR-DOMAIN` with that address (remove `https://` from `YOUR-DOMAIN/` as needed).

## Run on your computer
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Edit content
Everything is in `js/main.js`: LEADERS, VALUES, GAL (gallery), EVENTS, ARCHIVE, FAQ, SCHOOL_IMAGES.
Add photos to `assets/` and point `src` at them. The countdown date is in the `cd()` function (20 Sept 2027).

## Notes
- Needs internet for Three.js, GSAP and Lenis (loaded from cdnjs/jsDelivr).
- School crest, building and flyer images belong to St. Michael's Boys' Secondary School; confirm permission before wider use.
- Only confirmed facts are stated; storytelling is clearly labelled as inspirational.
