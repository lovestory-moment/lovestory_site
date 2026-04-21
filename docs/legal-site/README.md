# LoveStory Legal Site

This folder contains the static files for the public LoveStory legal pages:

- `index.html`
- `privacy.html`
- `terms.html`
- `support.html`

## GitHub Pages Setup

1. Push this repository to GitHub.
2. In the GitHub repository, open `Settings` -> `Pages`.
3. Under `Build and deployment`, choose `GitHub Actions`.
4. Make sure your default branch is `main`, or update `.github/workflows/deploy-legal-pages.yml` if you deploy from another branch.
5. Push a commit that touches `docs/legal-site/` or manually run the workflow from the `Actions` tab.

After deployment, GitHub Pages will publish the site and give you a public URL.
