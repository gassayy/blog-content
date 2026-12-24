---
title: "Restarting this blog in 2027"
description: "A placeholder first post to preview the new theme — right-side table of contents included."
date: 2026-12-24
authors:
  - gassa
tags:
  - meta
---

This is a placeholder post so you can see how the theme handles a longer
article. The table of contents on the right tracks sections and subsections
as you scroll.

## Why restart

### Writing as thinking

Long-form writing forces vague ideas to become concrete. Most of what I
work on — data infrastructure, agents, local models — benefits from being
written down properly instead of living in chat logs.

### A slower cadence

One solid post a month beats a burst of notes. The goal for 2027 is
consistency, not volume.

## What I'll write about

### Data infrastructure

Pipelines, storage, reliability — the unglamorous parts that decide whether
a system survives contact with production.

#### A code block, for scale

```python title="example.py" showLineNumbers
def ingest(batch):
    # validate, dedupe, then write
    return [row for row in batch if row.is_valid()]
```

### Agents and local models

Running models on personal hardware, agent workflows, and where the
boundaries between the two should sit.

## Colophon

Built with Astro, deployed on Cloudflare. The old template content is gone;
this post goes too, once the first real one lands.
