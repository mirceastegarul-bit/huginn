# 🐦‍⬛ Huginn ᚺ

> *Every morning Odin sent his raven Huginn out over the world.
> By evening it came back and told him only what mattered.* 🌅 ➜ 🌍 ➜ 🌙

🐦‍⬛ **Huginn is a Claude Code skill for answers you understand on the first read.**

Not shorter for the sake of tokens: clearer for the sake of the reader. The answer comes first,
under bold bullet titles, in plain words, in half a page at most. Whatever was left out stays one
click away.

## 🪶 Before and after

**Without Huginn**

> I went through the customer file and found that out of the 240 rows, a number of them have
> problems. Looking more closely, three rows don't have an ID, one row uses "n/a" as the ID,
> and there is also a duplicate, which I noticed when comparing the addresses...

**With Huginn**

> **240 customers, 5 need fixing before import**
> - **Missing ID:** 4 rows — without an ID we can't update them later
> - **Duplicate:** one customer entered twice by two colleagues
> - **Wrong address:** one street field holds a postcode
>
> Send the fix list to whoever made the file?
>
> **More:** 1 · the 5 rows · 2 · how the IDs work

## ⚔️ What it does

- **Answer first:** then what it means for you, then the next step
- **Bold bullet titles:** one idea per bullet, half a page at most
- **Plain words:** jargon gets a short meaning in brackets, new ideas get an example from your own data
- **Show more:** a "Want more?" button where the app supports one (Claude Code), numbered choices everywhere else, fold-outs in files
- **Bad news first:** a broken build or data at risk is the first bullet, never buried

## 🛡️ Prerequisites

- [Claude Code](https://claude.com/claude-code), which reads skills from `~/.claude/skills/` and rules from `~/.claude/rules/`

## 🌳 How it works

| File | Loads | Job |
|------|-------|-----|
| `rules/huginn.md` | every session, always | the short version, so every reply follows it |
| `skills/huginn/SKILL.md` | when a reply needs it | the full version: the "show more" options and examples |

The rule works on its own; the skill adds depth. No configuration.

## 🪓 Install

```bash
git clone https://github.com/mirceastegarul-bit/huginn.git
mkdir -p ~/.claude/skills ~/.claude/rules
cp -r huginn/skills/huginn ~/.claude/skills/   # the skill, with examples
cp huginn/rules/huginn.md ~/.claude/rules/     # always on, in every session
```

The rule is what makes it always on: a skill on its own only loads when something triggers it.
Re-run the copy after `git pull` to update.

## 🤝 Contributing

Issues and pull requests are welcome. Keep every change to `rules/huginn.md` and the skill in
the same pull request, so the two never drift apart.

## 📜 License

MIT, see [LICENSE](LICENSE).
