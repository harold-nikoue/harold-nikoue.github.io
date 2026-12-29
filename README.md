# Personal website

Source for https://harold-nikoue.github.io, built with Jekyll 4 and jekyll-scholar.

## Run it locally

You need Ruby 3.1 and Bundler.

```bash
bundle install
```

```bash
bundle exec jekyll serve
```

Open http://127.0.0.1:4000. Pages rebuild when you save a file, except for
`_config.yml`: stop the server (Ctrl+C) and start it again after editing it.

## Publish to GitHub Pages

Pushing to `main` runs `.github/workflows/pages.yml`, which builds the site and
deploys it.

**One-time setup:** in the repository on GitHub, go to Settings → Pages and set
**Source** to **GitHub Actions**. GitHub's built-in Jekyll builder does not run
jekyll-scholar, so the workflow is required.

To publish a change:

```bash
git status
```

```bash
git add -A
```

```bash
git commit -m "Describe your change"
```

```bash
git push
```

Then check the run under the repository's **Actions** tab. You can also start it
there by hand: **Deploy site** → **Run workflow**.

The repository is public, so anything you commit is visible to everyone,
including drafts. `_archive/` and `_assets/` are ignored by git.

## Add a post

Create `_posts/YYYY-MM-DD-title.md` starting with:

```yaml
---
layout: post
title: "Post title"
date: YYYY-MM-DD 12:00:00 -0500
position: left          # or right; required to appear on the home page
lead_text: "One-sentence summary shown on the home page."
featured_image: /assets/img/your-image.png
categories: [Category]
tags: [tag]
---
```

- Posts dated in the future are not published.
- **Images:** put them under `assets/` and link with
  `![Description]({{ "/assets/img/your-image.png" | relative_url }})`.
- **Math:** use `$...$` inline and `$$...$$` on separate lines, with a blank line
  before and after the block.
- **Citations:** add the entry to `_bibliography/references.bib`, cite it with
  `{% cite key %}` and end the post with `{% bibliography --cited %}`.

## Where things are

| To change | Edit |
|---|---|
| Name, description, banner links | `_config.yml` |
| Top of the home page (photo, buttons) | `_includes/home-hero.html` |
| Banner and page head | `_includes/header.html` |
| Post page layout | `_layouts/post.html` |
| Styles | `css/style.scss` |
| About page | `about.md` |
