# Eagle Reports by 0xAperture
A standalone Jekyll publication for Mississippi River bald eagle outlooks, field observations, and photography recommendations.

## First-time GitHub Pages deployment
1. Under the 0xaperture organization, create a public repository named `eagle-reports`.
2. Extract this ZIP and upload the contents to the root of `main`. The repository needs `_config.yml`, `_layouts`, `_includes`, `_drafts`, `assets`, and the HTML/Markdown pages. Do not add .nojekyll: Jekyll needs to build the posts and archive.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save. Wait until the deployment succeeds.
4. Open https://0xaperture.github.io/eagle-reports/ and test Reports, Archive, About and the menu links.
5. Send the confirmed URL to update the existing private 0xAperture preview; the separate main-site deployment package already targets this URL.

## Publish a new report
- Copy the appropriate template from `_drafts/` into `_posts/` and name it `YYYY-MM-DD-descriptive-title.md` (use the actual publication date).
- Complete the front matter and replace all placeholders with sourced, verified information. Use the original forecast graphic or photo with permissions, placed in `assets/images/`, if appropriate. The image path begins with /assets/images/ in front matter.
- Commit and push. GitHub Pages rebuilds automatically. The homepage and archive discover all published posts automatically.
- Drafts are not published until moved to `_posts/`. If using GitHub's web uploader, empty folders may not be created; create the first report directly as `_posts/YYYY-MM-DD-title.md`.

## Important
No reports are included at launch: the empty archive is intentional. The draft templates contain placeholders, not real counts. Review observation dates, sources and rights before publishing. No backend, credentials or raw datasets are included. The templates use the owner-provided brand assets and bundled font license notices.

## Local preview
With Ruby and Jekyll installed, use `jekyll serve` to preview. Use `jekyll serve --drafts` only for local draft review. The package was statically validated, but Jekyll was not installed in the creation environment. The GitHub Pages deployment is the final acceptance test.

Official docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

See [Publishing guide](docs/PUBLISHING.md).
