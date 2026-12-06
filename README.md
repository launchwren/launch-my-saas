# launch-my-saas: a Claude Code plugin to plan your SaaS launch

Ask your coding agent **"where should I launch this?"** and get a plan built from your own repo:

- **Launch copy** every form asks for (tagline, short and long description, tags, maker comment), written from your README and landing page.
- **10 to 20 launch platforms and directories that fit your product**, picked from open data on [173 launch directories](https://launchwren.com/launch-directories): free plan, dofollow or nofollow link, wait time, badge rules.
- **A dated plan in `LAUNCH_PLAN.md`** with a UTM link per site, spread over 4 to 8 weeks.

It never submits anything or creates accounts for you; it plans, you launch.

## Install (Claude Code)

```
/plugin marketplace add launchwren/launch-my-saas
/plugin install launch-my-saas@launchwren
```

Then, in your project: *"Plan the launch of this project"* or run `/launch-my-saas:launch-my-saas`.

The plugin adds the read-only [LaunchWren MCP server](https://github.com/launchwren/launchwren-mcp) (`https://launchwren.com/mcp`, no sign-in) for directory search. Without the plugin system, add the server yourself:

```
claude mcp add --transport http launchwren https://launchwren.com/mcp
```

and copy [`plugins/launch-my-saas/skills/launch-my-saas`](plugins/launch-my-saas/skills/launch-my-saas) into `~/.claude/skills/`. The skill is a plain `SKILL.md`, so other agents that read skills can use it too.

## Data

- [All launch directories as JSON](https://launchwren.com/launch-directories.json) / [CSV](https://launchwren.com/launch-directories.csv)
- [Directory links checked by hand on live listings](https://launchwren.com/dofollow-launch-directories.json)
- Dataset repo: [launchwren/launch-directories](https://github.com/launchwren/launch-directories) (CC BY 4.0)
- Step-by-step guide: [Where to launch your SaaS](https://launchwren.com/where-to-launch-your-saas)

Found a wrong row? Open an issue on the dataset repo or email hello@launchwren.com.

## License

MIT. Maintained by [LaunchWren](https://launchwren.com), a free weekly launch platform for indie makers.
