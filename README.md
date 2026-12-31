# samueltckong.github.io

My website and technical blog: [samueltckong.github.io](https://samueltckong.github.io/)

GitHub Pages builds it with Jekyll on every push to `main`. There is nothing to compile by hand.

## Write a post

Add a file to `_posts/` named `YYYY-MM-DD-short-title.md`:

```markdown
---
title: "Post title"
description: "One sentence shown on the cards."
topic: machine-learning   # a slug from _data/topics.yml
cover: network            # a file name from assets/covers, without .svg
math: true                # only if the post uses $$ formulas $$
---
Write in Markdown. Fenced code blocks are highlighted.
```

Push it and it leads the front page. Research entries fill the lead spots until there are four posts.

The files in `_drafts/` are samples and are never published. To publish one, edit it, delete the `sample` and `date` lines, and move it to `_posts/` with a date in its name.

## Change other content

| What | Where |
|---|---|
| Publications and projects | `_research/` (add `link:` for a paper's URL) |
| Awards | `_data/awards.yml` |
| Topics | `_data/topics.yml`, plus a page in `topics/` |
| Name, role, contact links | `_config.yml` |
| About text | `about.html` |

## Preview locally

    bundle install
    bundle exec jekyll serve --drafts
