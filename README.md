# One-page academic website (Quarto)

## Files

| File | What it is |
|---|---|
| `index.qmd` | **The page.** Replace every `[BRACKETED PLACEHOLDER]`. |
| `_quarto.yml` | Site settings: name, address, theme. |
| `custom.scss` | Colors and small style tweaks. |
| `images/profile.jpg` | Placeholder photo. Replace it with yours, keeping the same name (square works best). |
| `images/favicon.png` | Browser-tab icon. Optional to replace. |
| `files/cv.pdf` | Placeholder. Replace it with your CV, keeping the same name. |

## 1. Edit and preview locally

1. Install Quarto: <https://quarto.org/docs/get-started/>. RStudio already includes it.
2. Open this folder in RStudio (File → Open Project in New Session; it will offer to create a project) or in VS Code/Positron.
3. In the terminal, from this folder:

   ```
   quarto preview
   ```

   The site opens in your browser and reloads each time you save.

To try a different layout, change `template:` in `index.qmd` to `jolla`, `solana`, `marquee` or `broadside`.

## 2. Publish free on GitHub Pages

1. Create a GitHub account. Your username becomes part of the address (`username.github.io`).
2. Create a **public** repository named exactly `[username].github.io`.
3. Push this folder to that repository (GitHub Desktop is the easiest way if you're new to git).
4. In the terminal, from this folder:

   ```
   quarto publish gh-pages
   ```

   This renders the site and pushes the HTML to a `gh-pages` branch.
5. On GitHub, open **Settings → Pages** and confirm the source is the `gh-pages` branch, `/ (root)`.
6. The site goes live at `https://[username].github.io` within a few minutes.

**To update later:** edit, save, then run `quarto publish gh-pages` again.

Official guide: <https://quarto.org/docs/publishing/github-pages.html>

## 3. Optional: custom domain

Buy a domain (about $10–20/yr), add it under GitHub **Settings → Pages → Custom domain**, and follow GitHub's DNS instructions. Then add a `CNAME` file to this folder containing just your domain, add `- CNAME` to the `resources:` list in `_quarto.yml`, and update `site-url`. The Quarto guide above covers this step.

## Before publishing

The repository is public, so anything in this folder can be seen by anyone.

- [ ] No precise field-site locations
- [ ] No photos of community members or community knowledge without permission
- [ ] No unpublished data, drafts or private notes in the folder
- [ ] Email address is one you're happy to have scraped (or use a contact form later)
- [ ] All `[PLACEHOLDERS]` replaced, and unused optional sections deleted
