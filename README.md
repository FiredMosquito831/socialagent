# socialagent

A research-backed social posting skill for Claude Code, Codex, Antigravity, opencode, and any agent that reads Agent Skills folders.

It turns real work into platform-native posts for X, Reddit, LinkedIn, Facebook, and secondary channels. It drafts, adapts, checks, chooses tags, plans, and measures. **It never publishes, schedules, or sends anything without explicit human approval of the exact post, account, channel, and time.**

## What is inside

- `skills/socialagent/SKILL.md`: the skill entry point, operating loop, hard boundaries, and output format.
- `skills/socialagent/references/`: the full playbook, cheat sheet, templates, tag guide, per-platform files, tooling research, source register, and logs.
- `commands/`: five Claude Code slash commands: `post`, `adapt`, `check`, `tags`, `plan`.
- `.claude-plugin/marketplace.json`: self-hosted Claude Code plugin marketplace manifest.
- `.claude-plugin/plugin.json`: Claude Code plugin manifest.
- `plugin.json`: Antigravity plugin manifest.

Research snapshot: 2026-11-27. Rules and specs change; recheck official platform pages before a real post.

## Install in Claude Code

Marketplace install:

```text
/plugin marketplace add FiredMosquito831/socialagent
/plugin install socialagent@socialagent-marketplace
```

Or in one step:

```text
/plugin install socialagent --marketplace FiredMosquito831/socialagent
```

CLI equivalent:

```bash
claude plugin marketplace add FiredMosquito831/socialagent
claude plugin install socialagent@socialagent-marketplace
```

Verify with `claude plugin list`. Use `/socialagent:post`, `/socialagent:adapt`, `/socialagent:check`, `/socialagent:tags`, or `/socialagent:plan`.

## Install in Codex

Copy the skill folder to a user or project skill root. The newer global location is `~/.agents/skills`; the older `~/.codex/skills` still works.

```bash
# global, preferred
mkdir -p ~/.agents/skills
cp -R skills/socialagent ~/.agents/skills/socialagent

# global, older location
mkdir -p "$CODEX_HOME/skills"
cp -R skills/socialagent "$CODEX_HOME/skills/socialagent"

# project only
mkdir -p .codex/skills
cp -R skills/socialagent .codex/skills/socialagent
```

Start or restart Codex. The skill is discovered as a folder containing `SKILL.md`.

## Install in Antigravity

From GitHub:

```bash
agy plugin install https://github.com/FiredMosquito831/socialagent
agy plugin enable socialagent
agy plugin list
```

From a local clone:

```bash
agy plugin validate --strict ./socialagent
agy plugin install ./socialagent
agy plugin enable socialagent
```

In the CLI you can also use `/plugin install <path>`, then `/plugin enable socialagent`. Drag-and-drop option: copy `skills/socialagent` into `.agents/skills/socialagent` or `~/.gemini/antigravity-cli/skills/socialagent`, then run `/skills reload`.

## Install in opencode

The skill is discovered by the `opencode-skills` plugin. Add the plugin entry to `opencode.json` at the user or project level:

```json
{
  "plugin": ["opencode-skills"]
}
```

Config locations:

- user: `~/.config/opencode/opencode.json`
- project: `./opencode.json`
- alternate user root: `$OPENCODE_CONFIG_DIR/opencode.json`

Skill folders are discovered from `~/.config/opencode/skills/`, `~/.opencode/skills/`, `$OPENCODE_CONFIG_DIR/skills/`, and the project folder `.opencode/skills/`.

```bash
mkdir -p ~/.config/opencode/skills
cp -R skills/socialagent ~/.config/opencode/skills/socialagent

# project scope
mkdir -p .opencode/skills
cp -R skills/socialagent .opencode/skills/socialagent
```

If you run two opencode setups, such as a global and a project config or two config roots, add the plugin entry and copy the skill into each config root you want to use. Set `OPENCODE_CONFIG_DIR` for the second root.

## Drag-and-drop into any Agent Skills folder

The folder `skills/socialagent` is self-contained. Copy that entire folder, keeping the name `socialagent`, into the skills directory of any compatible agent. The directory must contain `SKILL.md` at its top level and may keep `references/` beside it.

Examples:

```bash
cp -R skills/socialagent ~/.claude/skills/socialagent
cp -R skills/socialagent ~/.agents/skills/socialagent
cp -R skills/socialagent .agents/skills/socialagent
cp -R skills/socialagent .opencode/skills/socialagent
```

Restart the agent or reload skills if it supports a reload command.

## First use

Ask:

> Use socialagent to draft a post for LinkedIn about a real change we shipped this week. Show hook options, tags, QA, and what needs approval.

Or use a slash command where available:

```text
/socialagent:post LinkedIn a real release note with a demo
/socialagent:adapt the attached changelog X, Reddit, LinkedIn, Facebook
/socialagent:check LinkedIn paste a draft here
/socialagent:tags Instagram a post about CSV export
/socialagent:plan X LinkedIn qualified trials for the next 30 days
```

## Boundaries

- No invented facts, users, quotes, benchmarks, or testimonials.
- No fake engagement, pods, vote rings, bought metrics, or mass unsolicited DMs.
- No copy-paste text across platforms and no copied tag blocks.
- No unauthorized automation, scraping, or session-based write tools.
- No publishing without explicit human approval.
- Hacker News text is never generated or AI-edited; the human writes it.

## License

MIT. See `LICENSE`.
