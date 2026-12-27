---
title: Push to GitHub
description: Save your changes with git and push them to your repository on GitHub, so the site's source is safe and ready to publish.
summary: Inspect your working tree, stage only intended changes, write a clear commit message, and push your site source to GitHub.
sources:
  - title: Git documentation
    url: https://git-scm.com/docs
  - title: About commits on GitHub
    url: https://docs.github.com/en/pull-requests/committing-changes-to-your-repository/creating-and-editing-commits/about-commits
nav_order: 3
---
# Push to GitHub

Each change you keep is a commit: a snapshot of your site with a short message explaining what changed and why. In this lab you will inspect your edits, create a clean commit, and push it to your GitHub repository.

## 1. Inspect what changed

Before staging anything, check which files were added or modified:

```sh
git status
git diff
```

Look closely at the list of files. Confirm you are only changing files you meant to edit (such as `_config.yml` or `about.md`).

> [!WARNING]
> Never commit generated build output (`_site/`), temporary caches (`.jekyll-cache/`), or private credentials (`.env`, API keys, tokens). If a secret is pushed to a public repository, rotate it immediately.

## 2. Stage and commit your changes

Add the specific files you reviewed, then record a descriptive commit message:

```sh
git add _config.yml about.md
git commit -m "Personalize site title and add about page"
```

If you added several Markdown files or images you already checked with `git status`, you can stage them together with `git add .` instead.

## 3. Push to GitHub

Send your local commit history to the `main` branch on GitHub:

```sh
git push origin main
```

Reload your repository page on GitHub in a browser. Your latest commit message and files should appear at the top of the file list.

> [!TIP]
> Write commit messages in the imperative mood ("Add about page" rather than "Added stuff"). Future you will be able to scan `git log --oneline` and instantly understand every change.

## Useful recovery commands

| Goal | Command |
| --- | --- |
| See the last 5 commits | `git log --oneline -n 5` |
| Unstage a file before committing | `git restore --staged path/to/file` |
| Discard edits to one tracked file | `git restore path/to/file` |
| Check configured remote URL | `git remote -v` |

## Lab exercise

1. Run `git status` and verify no build artifacts or temporary files appear as untracked.
2. Commit your changes with a short, specific message describing what changed.
3. Run `git log --oneline -n 3` to inspect your commit history.
4. Push to `origin main` and confirm `about.md` is visible in your GitHub repository.

## Checklist

- [ ] `git status` shows a clean working tree (`nothing to commit, working tree clean`).
- [ ] Latest commit uses a clear, imperative message.
- [ ] Changes appear on GitHub under the `main` branch.

Next, [turn on Pages](../turn-on-pages/).
