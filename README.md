# 21st.dev — Agent Skills

Search, install and publish React/shadcn components, themes and templates on
[21st.dev](https://21st.dev) from any coding agent, via the `21st` CLI
(`@21st-dev/cli`), and create editable product videos through the 21st MCP
server. Ships nine focused skills: `21st-cli-use` (find & install),
`21st-ai` (generate & iterate), `21st-registry` (publish & manage), and
`21st-design-sync` (publish a project's design as a theme), plus
`21st-ui-reference`, `21st-ui-build`, `21st-ui-explore`, `21st-ui-review`, and `21st-video`.

## Install

Cross-agent, via [skills.sh](https://skills.sh) (70+ supported agents —
Claude Code, Cursor, Codex, Devin, Cline, Copilot, Goose, and more):

```bash
npx skills add 21st-dev/skill
```

Or install the verified pack globally with the CLI:

```bash
npx @21st-dev/cli skills install --global
```

(or fetch any one raw, e.g. `curl -fsSL https://21st.dev/api/skills/21st-cli-use
-o ~/.claude/skills/21st-cli-use/SKILL.md`).

For Claude Code and Codex, these skills are also bundled together with the
21st MCP server in one plugin — see
[`21st-dev/claude-code-plugin`](https://github.com/21st-dev/claude-code-plugin)
and [`21st-dev/codex-plugin`](https://github.com/21st-dev/codex-plugin).

**Pick one per agent.** If the 21st plugin is installed in Claude Code or
Codex, do not also install this pack there: the agent then loads every 21st
skill twice. `npx skills add` writes to the shared `~/.agents/skills` folder,
which Codex and Cursor both read. `21st skills install` skips agents that
already have the plugin, and `21st skills check --global` lists duplicate
copies to delete.

## What it does

Teaches the agent the `21st` CLI and project workflows:

- [`skills/21st-cli-use/SKILL.md`](./skills/21st-cli-use/SKILL.md) — `search`,
  `get`, `theme`, `add` (install), bookmarks, teams, auth.
- [`skills/21st-ai/SKILL.md`](./skills/21st-ai/SKILL.md) — `generate`,
  `generation`, `iterate`, `take`: sketch, edit-in-place, and grab code.
- [`skills/21st-registry/SKILL.md`](./skills/21st-registry/SKILL.md) — `publish`
  / `publish-theme` / `publish-template` and `edit` / `delete`.
- [`skills/21st-design-sync/SKILL.md`](./skills/21st-design-sync/SKILL.md) —
  read the project's design tokens and publish them as a theme.
- [`skills/21st-video/SKILL.md`](./skills/21st-video/SKILL.md) — create a
  product video, open its editor, apply small edits, inspect snapshots,
  propose variants, and export with the connected 21st video MCP tools.

Each is a live mirror of
[21st.dev/api/skills/&lt;name&gt;](https://21st.dev/api/skills/21st-cli-use).

Get a 21st API key at https://21st.dev/settings/api-keys, or run
`npx @21st-dev/cli login`.
