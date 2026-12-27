# No Leaf Clover

A blog about kids playing youth sports and the parents who coach them. The focus is on helping young athletes enjoy the game, learn at their own pace, and feel supported by the adults around them.

## Publishing a post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-your-post-title.md`. Start it with front matter:

```yaml
---
layout: default
title: Your post title
categories: [parenting]
description: A short summary for the homepage.
---
```

Available topic categories include `kids-in-sports`, `parent-coaching`, and `parenting`. Push changes to `main` to build and deploy the site through GitHub Actions.

## Deployment

The site is built with Jekyll and deployed to GitHub Pages by `.github/workflows/pages.yml`. In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions** if it is not already configured. The expected project-site URL is <https://tommyhsr28.github.io/No-Leaf-Clover/>.
