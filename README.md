# Huginn

A Claude Code skill that makes answers easy to understand on the first read.

Named after Odin's raven of thought: it flies over everything and brings back only what matters.

It is **not** a token saver (see [caveman](https://github.com/JuliusBrussee/caveman) for that).
It aims at the reader: bold bullet titles, the answer first, plain words, half a page at most.

## Before and after

> **Without Huginn:** I checked the funnel and found that 50 articles were discovered, of which 47
> were rejected. Looking at the reasons, every single one was stale, meaning older than 6 months...
>
> **With Huginn:**
> **Why only 6 leads**
> - 50 articles found, 47 rejected as older than 6 months
> - The trigger has run 4 times ever
>
> Widen to regional sources?

## Install

Skill (loads when relevant):

```bash
git clone https://github.com/mirceastegarul-bit/huginn.git
cp -r huginn/skills/huginn ~/.claude/skills/
```

Always on in every session (recommended, a skill alone only loads when triggered):

```bash
cp huginn/rules/huginn.md ~/.claude/rules/
```

## What it does

- Bold bullet titles, one idea per bullet
- Answer first, then what it means for you, then the next step
- Half a page at most; you ask when you want more
- Plain words, with a short meaning in brackets for jargon
- Examples from your own data instead of definitions
- Goes longer only when you ask to explain, something is broken, or money or data is at risk

## Licence

MIT
