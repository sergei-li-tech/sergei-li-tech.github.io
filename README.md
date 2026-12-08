# sergei-li-tech.github.io

Personal engineering blog by **Sergei Li** — focused on **AI Engineering**, **AI Ops**, **AI Transformation (AX)**, and **AI-native systems**.

Built with **Astro** and deployed automatically to **GitHub Pages** via `.github/workflows/deploy.yml`.

## Local Development

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # production build -> dist/
npm run preview  # preview dist/
```

## Writing a Post (`Blog-First -> Video` Contract)

Create a `.md` or `.mdx` file in `src/content/blog/` using the unified frontmatter schema:

```yaml
---
title: "Post Title"
description: "One-sentence summary for SEO and LinkedIn cards."
pubDate: 2026-12-08
lang: en
channel: sergei-li-tech
linear_id: KNV-XX
youtube_url: ""
tags: ["ai-engineering", "ai-ops"]
draft: false
---
```

Set `draft: true` while iterating — draft posts are excluded from the homepage, `/blog`, and `/rss.xml`.
