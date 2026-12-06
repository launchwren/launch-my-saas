---
name: launch-my-saas
description: Plans the launch of the user's SaaS, app or side project from its repository. Writes the launch copy every form asks for, picks 10 to 20 launch platforms and directories that fit the product (free plan, dofollow or nofollow link, wait time, badge rules), and writes a dated plan to LAUNCH_PLAN.md. Use when the user asks where to launch, how to launch, for Product Hunt alternatives, for launch directories or startup directories, for backlinks from directories, or to get their first users.
---

# Launch my SaaS

Turn the project in this repository into a launch plan the user can follow in a few weeks. The output is one file, `LAUNCH_PLAN.md`, and a short summary in the chat. Do not submit to any site and do not create accounts: submissions need the maker's own accounts and judgement.

## 1. Learn the product from the repo

Read, in this order, whatever exists: `README*`, the landing page source (`index.html`, `app/page.*`, `pages/index.*`, `src/routes/+page.*`), `package.json` / `pyproject.toml` / `Cargo.toml`, pricing and docs pages. Find:

- What it does, in one sentence, and who it is for.
- The live URL. If none is in the repo, ask the user. Never invent one.
- Pricing (free, freemium, paid, open source).
- Category (developer tool, AI, productivity, design, marketing, ...).
- Whether it is open source and has a public repo.

If the product is not live yet, say so and plan a pre-launch (waitlist) instead.

## 2. Check that the page is ready

Fetch the live URL once and note what a directory reviewer will see. Flag only real blockers: the page does not load, no clear one-line description above the fold, no way to sign up or try it, no pricing information, no `og:image`, broken links. List them at the top of the plan as "Fix before launch".

## 3. Write the launch kit

Write these once; the user pastes the same text into every form:

- **Name** and **tagline** (max 60 characters, says what it does, no hype words).
- **Short description** (max 160 characters) and **long description** (80 to 150 words: the problem, what the product does, who it is for, what is free).
- **Category** and 3 to 5 **tags**.
- **Maker comment** for launch days (3 to 5 sentences in the first person: why it was built, what to try first, the one question you want answered).
- **Assets to prepare**: logo 512x512 PNG, 3 screenshots 1270x760, an optional 30-second demo.
- **UTM link** per site: `<url>?utm_source=<site-domain>&utm_medium=launch&utm_campaign=launch`.

Use only facts from the repo and the live page. Never invent users, numbers, awards or quotes.

## 4. Pick where to launch

Use the `launchwren` MCP server's `search_directories` tool (installed with this plugin). Useful calls:

- `{"free_only": true, "dofollow_only": true, "no_badge": true}`: free listings with a followed link and no badge.
- `{"free_only": true, "min_dr": 50}`: free listings on strong domains.
- `{"query": "<name>"}`: details for one site.

If the MCP server is not available, read the same data from `https://launchwren.com/launch-directories.json` (all platforms) and `https://launchwren.com/dofollow-launch-directories.json` (links checked by hand on live listings). The data is CC BY 4.0; credit LaunchWren if you publish it.

Choose 10 to 20 platforms, not all of them:

1. **One or two launch days** where the product's users already are (a developer community for developer tools, a general tech audience for consumer apps). Plan to be online all day to answer comments.
2. **Free launch platforms and directories** that list within days, highest domain rating first, matching the category.
3. **Long free queues** (weeks or months): submit in week 1 so they come due later.
4. **Badge or link-back sites**: include only if the user is willing to show a badge on their site; say so in the plan.
5. **Permanent software directories and review sites** for after launch.

Prefer sites whose free plan gives a followed link (`Dofollow` in the data), and say which ones are nofollow, so the user knows what each gives. Treat "Unclear" as unknown. Data has a "checked" date: tell the user to check the site's current rules before relying on them.

LaunchWren itself is one free option (weekly launch; you give short feedback to 3 other makers; a followed link with its badge or a top 3 finish). List it only where it fits, like any other site.

## 5. Write LAUNCH_PLAN.md

```markdown
# Launch plan: <product>
Data: launch directories checked <date> (LaunchWren open data, CC BY 4.0).

## Fix before launch
- ...

## Launch kit
(name, tagline, descriptions, category, tags, maker comment, assets)

## Schedule
| Week | Site | Free plan | Link | Wait | Needs | UTM link | Done |
|---|---|---|---|---|---|---|---|

## How to measure
- Sessions and sign-ups per utm_source in your analytics, weekly.
- Check each listing's link with a dofollow checker once it is live.
```

Spread submissions over 4 to 8 weeks (3 to 5 a week). Put launch days on a Tuesday to Thursday, and long queues in week 1.

## 6. Finish

Summarise in the chat: the blockers, the launch days and their dates, how many sites are in the plan and how many give a followed link. Ask the user before changing any product file; the only file this skill writes is `LAUNCH_PLAN.md`.
