# 21st.dev — Agent Skills

Search, install and publish React/shadcn components, themes and templates on
[21st.dev](https://21st.dev) from any coding agent, via the `21st` CLI
(`@21st-dev/cli`), and create editable product videos through the 21st MCP
server. Ships one default skill, `21st` (find, show, create and check UI), and four
optional packs: `21st-registry` (publish & manage), `21st-design-sync`
(publish a project's design as a theme), `21st-video` (editable product
videos) and `21st-ai` (generate & iterate with hosted 21st AI).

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

(or fetch any one raw, e.g. `curl -fsSL https://21st.dev/.well-known/skills/21st/SKILL.md
-o ~/.claude/skills/21st/SKILL.md`).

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

- [`skills/21st/SKILL.md`](./skills/21st/SKILL.md) — the default: `find`,
  `show`, `create`, `check` and `more`, references first, build in the project's own
  language, review what changed.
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
[21st.dev/.well-known/skills/&lt;name&gt;/SKILL.md](https://21st.dev/.well-known/skills/21st/SKILL.md).

Get a 21st API key at https://21st.dev/settings/api-keys, or run
`npx @21st-dev/cli login`.

## Community and support

[Join the 21st community on X](https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp) for setup questions and feedback.
For account or billing issues, [contact support privately](https://21st.dev/mcp/support).
Keep API keys and account details out of the group chat.
