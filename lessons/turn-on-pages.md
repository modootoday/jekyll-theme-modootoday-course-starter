---
title: Turn on Pages
description: Turn on GitHub Pages for your repository so every push publishes the site, then open your new address in a browser.
summary: Switch GitHub Pages to GitHub Actions, watch the automated build and check workflow pass, and verify your live HTTPS site.
sources:
  - title: Publishing with a custom GitHub Actions workflow
    url: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
  - title: Managing a custom domain for GitHub Pages
    url: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
nav_order: 4
---
# Turn on Pages

In your repository's settings, open **Pages** and choose **GitHub Actions** as the source. Because the starter already includes `.github/workflows/pages.yml`, GitHub can build, check, and publish your site automatically on every push to `main`.

## 1. Enable GitHub Actions as the Pages source

1. Open your repository on GitHub.
2. Select **Settings** in the top navigation bar.
3. In the left sidebar under **Code and automation**, select **Pages**.
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.

> [!NOTE]
> The classic branch-based deployment option skips custom checks. Choosing **GitHub Actions** runs the starter's verification workflow before updating the live site, so broken output never replaces a working deployment.

## 2. Trigger and watch your first deployment

Open the **Actions** tab, select the **Pages** workflow, and choose **Run workflow** on `main` (or push a small edit from your terminal). Watch the two jobs complete:

- **build**: installs dependencies, builds the site into `_site`, runs `modootoday-check`, and uploads the Pages artifact.
- **deploy**: publishes the artifact to your `https://<account>.github.io/<repo>/` URL with HTTPS enabled.

You can also inspect workflow status from the command line if you use the GitHub CLI:

```sh
gh run list --workflow pages.yml --limit 5
```

## 3. Verify the live site

Open the published URL shown at the top of the **deploy** job (or in **Settings > Pages**) and test these essentials:

- Your updated title appears in the header and browser tab.
- Every lesson link and the `/about/` page you added load without a `404` error.
- Search works from the header input and `/search/`.
- The custom `404` page appears when you visit a missing path such as `/does-not-exist/`.

> [!TIP]
> Ready for a custom domain later? Add your domain in **Settings > Pages**, configure the matching DNS records at your registrar, wait for the TLS certificate to issue, and enable **Enforce HTTPS**.

## Lab exercise

1. Switch **Settings > Pages > Source** to **GitHub Actions**.
2. Run the **Pages** workflow and wait until both `build` and `deploy` show a green check mark.
3. Open your live site URL on a phone or narrow browser window to confirm the layout reads cleanly.
4. Make one small wording tweak, push to `main`, and verify the live site updates automatically.

## Checklist

- [ ] **Settings > Pages** source is set to **GitHub Actions**.
- [ ] Both `build` and `deploy` jobs succeeded in the **Actions** tab.
- [ ] Live HTTPS URL loads your home page, course syllabus, lessons, and handbook.
- [ ] A missing URL renders the friendly `404` page.

That is the whole course! Keep the [handbook](../../handbook/) open for the next pages you write.
