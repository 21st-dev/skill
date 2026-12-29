<p align="center">
  <a href="https://21st.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/logo-dark.svg"><img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/logo-light.svg" height="32" alt="21st"></picture></a>
</p>

<p align="center">
  <a href="https://21st.dev"><img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/marks.png" width="152" alt=""></a>
</p>

<h1 align="center">21st skills</h1>

<p align="center"><strong>Give your agent taste</strong></p>

<p align="center">
  Teach any coding agent to find real interfaces, draw on a canvas,
  check its UI and publish to 21st.
</p>

<p align="center">
  <a href="https://21st.dev">Open 21st</a> ·
  <a href="https://21st.dev/docs">Docs</a> ·
  <a href="https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp">Community on X</a> ·
  <a href="https://21st.dev/mcp/support">Support</a>
</p>

<p>
  <a href="https://21st.dev/docs/inspiration">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/inspiration-phone.webp">
      <img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/inspiration.webp" width="100%" alt="Searching 21st for the moment “Send invitations”. One result is picked and saved to Personal Taste.">
    </picture>
  </a>
</p>

Search, install and publish React/shadcn components, themes and templates on
[21st](https://21st.dev) from any coding agent, with the `21st` CLI
(`@21st-dev/cli`), and create editable product videos through the 21st MCP
server. Ships one default skill, `21st` (find, show, draw and check UI), and three
optional packs: `21st-registry` (publish & manage), `21st-design-sync`
(publish a project's design as a theme) and `21st-video` (editable product
videos).

## Install

For any agent, through [skills.sh](https://skills.sh). It supports more than 70:
Claude Code, Cursor, Codex, Devin, Cline, Copilot, Goose and others.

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
21st MCP server in one plugin. See
[`21st-dev/claude-code-plugin`](https://github.com/21st-dev/claude-code-plugin)
and [`21st-dev/codex-plugin`](https://github.com/21st-dev/codex-plugin).

**Pick one per agent.** If the 21st plugin is installed in Claude Code or
Codex, do not also install this pack there: the agent then loads every 21st
skill twice. `npx skills add` writes to the shared `~/.agents/skills` folder,
which Codex and Cursor both read. `21st skills install` skips agents that
already have the plugin, and `21st skills check --global` lists duplicate
copies to delete.

## What it does

Teaches the agent the `21st` CLI and project workflows.

<p>
  <a href="https://21st.dev/docs/canvas">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/iteration-phone.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/iteration.webp">
      <img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/iteration-loop.webp" width="100%" alt="Two directions of a launch page side by side on a canvas. A comment on the second one asks for a smaller headline, and version 2 follows.">
    </picture>
  </a>
</p>

- [`skills/21st/SKILL.md`](./skills/21st/SKILL.md): the default, `find`,
  `show`, canvases, `check`, `taste_recall`, `taste_learn` and `more`: your Taste and references
  first, build in the project's own language, review what changed.
- [`skills/21st-registry/SKILL.md`](./skills/21st-registry/SKILL.md): `publish`
  / `publish-theme` / `publish-template` and `edit` / `delete`.
- [`skills/21st-design-sync/SKILL.md`](./skills/21st-design-sync/SKILL.md):
  read the project's design tokens and publish them as a theme.
- [`skills/21st-video/SKILL.md`](./skills/21st-video/SKILL.md): create a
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
