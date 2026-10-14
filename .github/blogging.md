# How to add a blog post

Posts live in the `_posts` folder at the root of this repo.

1. Create a file in `_posts` named `YYYY-MM-DD-short-title.md`, for example `2026-11-20-my-first-post.md`.
2. Start it with this header, then write the post in Markdown below it:

```
---
layout: post
title: "My first post"
---

Your post goes here. The first paragraph is used as the preview on the homepage and blog page.
```

3. Put any images in `assets/img/blog/` and reference them as `![alt text](/assets/img/blog/your-image.jpg)`.
4. Commit and push. GitHub Pages rebuilds the site, and the post appears on the homepage (latest 3) and at /blog/.
