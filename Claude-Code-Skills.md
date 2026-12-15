# Claude Code Skills

Every apijack CLI can install Claude Code skills that teach Claude how to use it. `<cli> skills install` copies them into Claude Code's personal skills directory, `~/.claude/skills/` (or `$CLAUDE_CONFIG_DIR/skills/`), one directory per skill.

## Installing

```bash
mycli skills install
```

```
installed mycli-write-routine
Skills written to /home/me/.claude/skills
```

Each skill is installed as `<cli>-<skill>`, so it shows up in Claude Code as `/mycli-write-routine`. If the install created the skills directory, Claude Code sessions that were already running need `/reload-skills` to see it.

`mycli setup` offers to do this for you after saving an environment. It only asks in an interactive terminal, when Claude Code looks installed and no skills are installed yet, and it remembers a "no".

## Built-in skills

| Skill | Shipped by | What it does |
|-------|------------|--------------|
| `write-routine` | every CLI | Authoring [routines](Writing-Routines) through CLI commands: `-o routine-step` to discover commands, `routine dir` to find where routine files go, `routine validate` and `routine run --dry-run` to check them |
| `setup-api` | the bare `apijack` CLI | Connecting apijack to an API: environments, `generate`, troubleshooting |

## Keeping skills current

Once skills are installed, a one-line notice says when the CLI's skills have changed:

```
mycli: Claude Code skills have changed. Run 'mycli skills update'
```

It's shown at most once a day, only in an interactive terminal, and never with `--json`, `-o` or `--quiet`, or during `routine run`.

## Commands

| Command | Description |
|---------|-------------|
| `skills install [names...] [--force]` | Install or refresh all skills, or only the named ones |
| `skills update` | Refresh changed skills, add ones the CLI started shipping, remove ones it stopped shipping |
| `skills status [--json]` | Each skill's status: `not installed`, `up to date`, `outdated`, `conflict` or `orphaned` |
| `skills uninstall` | Remove every skill this CLI installed |

`install`, `update` and `uninstall` only touch directories this CLI installed, which carry a `.apijack-skill.json` marker. A directory at the same path that the CLI didn't install is a `conflict`: it is skipped with a warning, and `install --force` overwrites it. `orphaned` is a skill this CLI installed but no longer ships; `update` removes it.

See [CLI Command Reference](CLI-Command-Reference#skills-install) for the full syntax.

## Shipping your CLI's own skills

A CLI adds its own skills as directories holding a `SKILL.md`, with lowercase letters, digits and hyphens in the directory name:

```
.apijack/skills/
  seed-data/
    SKILL.md
    examples.md
```

- **Shared `apijack` binary ([project mode](Project-Mode)):** put them in `.apijack/skills/`. They need `name` set in `.apijack.json`; without it they are ignored with a warning. That name is what users type, the `{{cli}}` value, and the prefix of the installed directories, so set it to the command your users actually run.
- **Own entry point:** pass `createCli({ skillsDir })` — see [Building a CLI](Building-a-CLI#optional-fields).

When installed:

- `{{cli}}` in any of the skill's `.md` files becomes the CLI's name.
- The `name:` in `SKILL.md`'s frontmatter is set to the install name (`<cli>-<skill>`).
- A CLI skill with a built-in's name replaces the built-in.
- `"skills": { "builtin": false }` in `.apijack/settings.json` (or `createCli({ builtinSkills: false })`) drops the built-ins, so only your own are installed.

```markdown
---
name: seed-data
description: Use when seeding a dev environment with {{cli}} test data
---

Run `{{cli}} routine run seed/all` and check the output for failed steps.
```

## Moving from the Claude Code plugin

Earlier releases installed skills through the Claude Code plugin (`<cli> plugin install`). `plugin` is now deprecated and no longer copies skills; use `skills install`. For anyone who hasn't installed skills the new way yet, `plugin install` (which `upgrade` re-runs) installs them as personal skills before it removes the plugin's copies, so nobody loses them. The plugin still registers the MCP server — see [MCP Server Integration](MCP-Server-Integration).

## Related pages

- [MCP Server Integration](MCP-Server-Integration) — exposing commands as MCP tools, and the deprecated plugin
- [Command Discovery](Command-Discovery) — `-o routine-step`, which `write-routine` relies on
- [Project Mode](Project-Mode) — `.apijack/skills/` and `.apijack/settings.json`
