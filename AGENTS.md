# Repository Guidelines

## Site Overview

This repository hosts a Jekyll static site (`https://evendanan.net`) using the `surface` theme and Jekyll-Bootstrap layout helpers. Review guidelines for blog posts live in [`_posts/REVIEWERS.md`](_posts/REVIEWERS.md).

## Blog Branding & Taxonomy

### Canonical Brand Copy

- **Blog title:** `Thinking Is a Dangerous Pastime.` (include the trailing period).
- **Title tooltip:** `title="I know"` on the blog title masthead link (`_includes/themes/surface/default.html`) and index heading (`blog.html`).
- **Description / subtitle:** `Thoughts on software engineering, developer experience, build systems, and AI tooling—lessons learned the hard way.`
- **Footer line:** `Opinions are my own and occasionally tested in production.` (keep existing copyright and attribution links).
- **404 message:** `404 — This page worked on my machine. Try the [archive](/blog.html) instead.` (keep existing layout and navigation chrome).
- **Browser `<title>` format:**
  - Blog index (`/blog.html`): `Thinking Is a Dangerous Pastime.`
  - Individual posts: `<post title> — Thinking Is a Dangerous Pastime.`
- **Feeds and metadata:** Keep `og:site_name`, `og:description`, `rss.xml` (`<title>` and `<description>`), and `atom.xml` (`<title>` and `<subtitle>`) synchronized with `_config.yml`. Preserve `/blog.html`, `/rss.xml`, and `/atom.xml`.

### Reading-Time Risk Tiers

Reading time is rendered through `_includes/reading_time.html` using `strip_html | number_of_words | divided_by: 180 | plus: 1` (minimum `1`). Derive the risk suffix from the displayed integer minute count:

- `1–4` min: `low`
- `5–8` min: `medium`
- `9–14` min: `hard`
- `15+` min: `hard — but why??`

Display format: `<N> min read · physical risk: <low|medium|hard>` (append ` — but why??` when `<N> > 14`).

### Canonical Categories

Use lowercase kebab-case. Assign only categories from this list (do not duplicate a category as a tag on the same post):

| Category | Scope |
| --- | --- |
| `ai` | AI tooling, LLMs, coding agents, evaluations, and human-AI workflows. |
| `android` | Android platform development, apps, UI, SDK compatibility, memory, and AnySoftKeyboard. |
| `build-systems` | Build tools, dependency resolution, automated versioning, and build performance. |
| `ci-cd` | Continuous integration, automated checks, release pipelines, and deployment workflows. |
| `field-notes` | Personal reflections, experiments, lessons learned, and miscellaneous engineering stories. |
| `software-engineering` | Architecture, code quality, testing practices, pragmatism, backend scripts, and developer workflows. |

### Canonical Tags

All tags must use lowercase kebab-case (no spaces, no uppercase letters). Reuse an existing canonical tag before introducing a new one, and avoid one-off or mood-only tags.

Canonical tags: `agents`, `anti-patterns`, `anysoftkeyboard`, `bazel`, `developer-experience`, `git`, `github`, `gradle`, `java`, `llm`, `open-source`, `performance`, `php`, `productivity`, `release-engineering`, `testing`, `tips`, `tradeoffs`, `ui`, `video`.

### Permalink Preservation Rule

`_config.yml` uses `permalink: /:categories/:year/:month/:day/:title`. Never alter an existing post's published URL when updating `categories` or `tags`. Any post that does not already have an explicit `permalink:` front-matter field must have its current published path locked via explicit `permalink:` before changing its `categories`.
