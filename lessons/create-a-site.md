---
title: Create a site
description: Create a site from a starter, add your first page and preview it on your own computer before anything goes on the web.
summary: Create a repository from the starter template, clone it locally, install dependencies, and preview your first edited page on localhost.
sources:
  - title: Jekyll quickstart
    url: https://jekyllrb.com/docs/
  - title: Creating a repository from a template
    url: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template
nav_order: 2
---
# Create a site

Open the starter you chose, choose **Use this template**, and give your new repository a short, lowercase name. In this lab you will clone your copy, start the local preview server, and edit your first page.

## 1. Clone your repository

Copy your repository's HTTPS URL from GitHub, then clone it into a folder you can find easily:

```sh
git clone https://github.com/your-account/my-course-site.git
cd my-course-site
ls -la
```

Replace `your-account` and `my-course-site` with your own GitHub username and repository name.

## 2. Install dependencies and preview locally

Use Bundler to install the gems listed in `Gemfile`, then run Jekyll in watch mode with live reload:

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open the local URL printed in the terminal (usually `http://127.0.0.1:4000/`). Leave the terminal running while you edit files; press `Ctrl+C` when you are ready to stop the server.

> [!NOTE]
> `jekyll serve` fetches the configured `remote_theme` from GitHub when building, so make sure your computer has internet access during the first run.

## 3. Tour the project folders

Every file has one clear job. You only need to touch a handful of them to customize the whole site:

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site title, description, theme pin, and feature settings |
| `_data/nav/main.yml` | Top navigation bar links and dropdown menus |
| `_data/nav/footer.yml` | Footer link columns and copyright line |
| `lessons/` | Course lesson Markdown files |
| `handbook/` | Companion handbook chapter Markdown files |
| `assets/images/` | Social card, handbook cover, and diagrams |

## 4. Edit your site identity and add a page

Open `_config.yml` and update `title` and `description` to match your own course topic. Save the file, then create a practice page at `about.md`:

```markdown
---
title: About this course
description: Who this course is for and how to get the most from each lesson.
---
# About this course

Welcome! Every lesson takes twenty minutes or less and builds one concrete result.
```

> [!TIP]
> Restart `bundle exec jekyll serve` whenever you change `_config.yml`. Jekyll automatically reloads Markdown and data changes, but configuration edits require a server restart.

## Lab exercise

1. Change `title` in `_config.yml` to a name of your choice and restart the preview server.
2. Create `about.md` with front matter `title` and `description`.
3. Visit `/about/` on your local preview URL and confirm your new heading appears.
4. Click between **Home**, **Course**, and **Handbook** to verify navigation links resolve cleanly.

## Checklist

- [ ] Repository cloned and `bundle install` completed without errors.
- [ ] Local preview loads in your browser at the address printed by Jekyll.
- [ ] `_config.yml` title updated and reflected in the header after restarting.
- [ ] New `about.md` page renders cleanly at `/about/`.

Next, [push to GitHub](../push-to-github/).
