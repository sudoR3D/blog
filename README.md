# Blog

Long-form writing by **sudoRED** (Shourov Chakraborty).

The posts in this repo are the source of truth for the blog at
[sudored.xyz/blog](https://sudored.xyz/blog). The portfolio repo clones this
repo at build time, renders every `*.md` at the root, and copies `media/`,
`images/` and `diagrams/` into its public assets.

## Posts

- [One Order, No Matter What](./one-order-no-matter-what.md) - idempotent
  checkout, submission drafts, and a live trace console.

## Writing format

Each post is one Markdown file at the repo root. The filename is the URL slug.

```yaml
---
title: "Post title"
date: "YYYY-MM-DD"
tags: ["Tag", "Tag"]
description: "One or two plain sentences for the card and meta description."
image: "cover.png"   # optional, resolved from media/<slug>/
---
```

Guidelines:

- Start the body at `##`; the site renders the title as the page `h1`.
- GFM is supported: tables, lists, blockquotes, fenced code, links.
- No raw HTML, no Mermaid blocks, no footnotes, no iframes.
- Put images in `media/<post-slug>/` and reference them repo-relative:
  `![Alt text](media/<post-slug>/diagram.svg)`.
- Prefer `.drawio.svg` diagrams exported with a transparent background and dark
  mode enabled, so they work on GitHub and on the site in both themes.

See `CONTENT-FORMAT.md` in the portfolio repo for the full contract.

## Publishing

Commit and push to `main`. The portfolio rebuilds and prerenders the new post.
