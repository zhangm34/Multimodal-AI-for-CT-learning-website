# Multimodal AI for CT Learning Website

Beginner-friendly static learning website about multimodal AI for tumor-related disease detection using CT scans, radiology reports, clinical notes, and structured metadata.

## Site entry point

- `index.html` is the production page and can be served directly by GitHub Pages.
- The current page is self-contained: CSS, JavaScript, diagrams, and educational content are embedded in the HTML.

## Suggested repository structure

```text
.
├── index.html              # Main website served by GitHub Pages
├── assets/
│   ├── images/             # Future raster images, screenshots, generated diagrams
│   └── scripts/            # Future standalone JavaScript if the page is split up
├── content/
│   └── modules/            # Future lesson drafts, references, or extra pages
└── README.md
```

## Future development notes

- Keep `index.html` as the public landing page.
- Add large images or downloadable files under `assets/`.
- Add future lesson drafts or extra pages under `content/modules/`.
- If the site grows beyond one page, split CSS and JavaScript into `assets/styles/` and `assets/scripts/`, then update `index.html` references.

## GitHub Pages

After pushing the repository, enable GitHub Pages in the repository settings:

1. Open repository settings.
2. Go to **Pages**.
3. Set source to **Deploy from a branch**.
4. Select the default branch and `/ (root)`.
5. Save.

The site should then be available at:

`https://zhangm34.github.io/Multimodal-AI-for-CT-learning-website/`
