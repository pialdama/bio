# Pierre Aldama – personal website

Static site (plain HTML + CSS, no build step), ready for GitHub Pages.

## Publish on GitHub Pages

1. Create a repository named `<your-username>.github.io` (or any name, e.g. `website`).
2. Upload `index.html`, `bio.html`, `style.css` (and `photo.jpg` if you add one) to the repository root.
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a minute, the site is live at `https://<your-username>.github.io/` (or `.../<repo-name>/`).

## Editing

- Add a publication: copy an existing `<li>` in `index.html` and edit it.
- Add your photo: put `photo.jpg` next to `index.html` and uncomment the `<img>` line.
- Colors and fonts: edit the variables at the top of `style.css`. Dark mode is automatic.
