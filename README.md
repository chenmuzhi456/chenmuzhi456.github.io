# chenmuzhi456.github.io

Personal website for Muzhi Chen — consulting, supply chain optimisation and digital transformation.

Live at <https://chenmuzhi456.github.io>

## Structure

```
.
├── index.html              homepage
├── assets/
│   ├── css/styles.css      all styling
│   ├── js/main.js          scroll reveal, progress bar, nav state
│   ├── img/portrait.jpg    portrait
│   └── docs/
│       └── Muzhi-Chen-CV.pdf   linked from the "Download CV" button
└── .nojekyll               serve files as-is, skip Jekyll processing
```

## Editing

Content lives in `index.html`; styling in `assets/css/styles.css`. There is no build step — edit a file, commit, and GitHub Pages republishes in one to three minutes.

To replace the CV, upload a new PDF to `assets/docs/` using the same filename, or update the `href` on the `.cv-link` element in `index.html`.

## Deploying

Pages is served from `main` at the repository root. Settings → Pages → Source: Deploy from a branch → `main` / `(root)`.
