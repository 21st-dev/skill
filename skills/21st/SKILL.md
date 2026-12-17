---
name: 21st
description: >-
  Use for `21st init` and setting up a local 21st project with its logo.
  Find, show, create and check UI with 21st. Use before designing, building or
  changing any screen, section or component in a web project: `find` searches
  12k+ React/shadcn components, themes, templates, real landing-page sections
  and logos and fetches code; `show` puts a few options in front of the user
  to pick; `create` drafts new UI with 21st AI or starts an editable video;
  `check` reviews UI code against one shared design rule set. Trigger for
  "find a pricing section", "how do others do this", "show me options",
  "build this page", "generate a hero with 21st AI", "make a launch video",
  "review this UI", "add a logo", "найди компонент на 21st", "покажи
  варианты", "сгенерируй", "проверь UI", or when a project has a
  `components.json` and nobody has looked for a reference yet. `more` reaches
  every other 21st tool (bookmarks, teams, publishing, usage).
---

# 21st: find, show, create, check

Look before you build, let the user pick, and check what you wrote. Search
21st before hand-writing UI; a close match is faster to adapt than to invent.

## Initialize a local 21st project

When asked to set up a 21st project or run `21st init`, start in the workspace
root. Use this flow only if `21st help all` lists `21st init --logo`.
MCP setup (`--client`) and design context (`--design-context`) are separate.

1. For a new project, run `21st taste logo --candidates --json` and inspect
   the app's icon and brand assets. Prefer the user's file or the product's
   own square mark. Run `21st init --logo "public/icon.png" --json` with the
   actual workspace-relative path. If no clear choice exists, or the CLI
   rejects your candidate, run `21st init --json` for automatic detection.
2. On repeat setup, run `21st init --json` to reuse the project, Taste and
   saved icon. Only replace the icon on request. Omit `--project` and
   `--root` to preserve the workspace binding.
3. Verify `project`, `logo.source`, `logo.tile` and any `logoWarning`. If the
   icon is missing, keep the project and report that. Use the returned
   project for Inspiration and Iteration. Keep the assets local.

## The tools

| MCP | CLI | What it does |
| --- | --- | --- |
| `find {query}` | `21st find "<query>"` | One search across components, themes, templates, real landing-page sections from live product sites, logos, and project-aware inspiration. Returns thumbnails for you; the user sees nothing from `find`. |
| `find {id}` | `21st get <id>`, `21st theme <id>` | Code for one result: a numeric id is a component, a uuid is a theme, `site/section` is a Sites section. This is the metered step. |
| `show` | `21st show` | Puts a few options in front of the user and returns the one they pick: a gallery in apps that draw MCP Apps, a pick form where the app supports forms, a numbered list otherwise. Call it with your picks from all your searches, one kind per call: at most two calls a request, one for Sites sections, one for components, themes and templates. Sections of one site share a card. |
| `create {prompt}` | `21st create "<prompt>"` | 21st AI drafts takes of a new component and returns a preview link. Uses the account's 21st AI credits; an account without AI gets told so. Then `create {projectId}` lists the takes, `create {projectId, take}` returns a take's code, `create {projectId, take, instruction}` refines it. |
| `create {type: "video"}` | | Starts an editable video project: the first call returns the ops format, then `create {type: "video", title, size, blocks}` creates it and `create {type: "video", projectId, baseRev, ops}` edits it. |
| `check {files}` | `21st check <paths>` | Reviews UI code against one shared rule set. Over MCP pass `{files: [{path, content}]}`; the CLI reads the files itself and runs offline. |
| `more {query}` | `21st tools [query]` | Lists other 21st tools that match, with their input schemas. |
| `more {tool, arguments}` | `21st use <tool> --args '<json>'` | Calls any other tool by name. |

When the 21st MCP tools are connected, use them: they need no install or
login. Otherwise run the CLI with `npx -y @21st-dev/cli <command>` when `21st`
is not on PATH; never skip a step only because the binary is missing. Read
each tool's input schema for its current filters and fields.

Everything not in the list above is hidden but callable through `more`:
bookmarks and lists, teams, usage, publishing, profile, take notes, video
exports and assets. Older tool names (`search`, `get_component`, `get_theme`,
`search_sites`, `get_site_section`, `search_logo`, `get_usage`, `generate`,
`get_take`, `video_create_project` ...) still work
the same way: `more {tool: "get_usage", arguments: {}}`. Older CLI commands
still work too (`21st help all`).

## Find references first

1. Split the task into single lookups: one screen, section or component each.
   "Pricing section", "settings page" and "sidebar" are three searches. Run at
   least two focused queries for one section and three for a page, several at
   once when the host allows it.
2. Name the kind of product ("fintech pricing section", "AI agent task
   board"). Leave out vague style words such as "modern" or "clean". If
   `.21st/design.json` exists, `find` uses it for project-aware results.
3. You are the filter. Search cannot judge look, quality or brand tier, so
   keep words like "white", "wide", "premium" or "like Stripe" out of the
   query: search the plain thing ("hero section") with a higher limit, then
   keep only the real matches and show exactly those with `show({ ids })`
   after all your searches, never one `show` per search: one call for Sites
   sections, one for components, themes and templates, never mixed. If nothing fits, show
   nothing and say so.
   For a brand, search Sites by name ("stripe hero") and check the site is
   that brand; components have no brands, so turn the brand into visual
   traits. If a result says words were set aside, that filtering is yours.
4. Open each result's preview and look at it. Never choose from a name or a
   description alone. When results miss, describe the layout you need instead
   of scrolling further.
5. Judge on evidence. Results say where they come from (a named library, an
   imported registry or an individual author) and how much they are used.
   Compare at least three; drop anything whose preview looks broken or
   generic. Narrow with the filters `find` offers (kind, tag, popularity,
   more like a result you liked).
6. For landing pages and marketing sections (hero, pricing, features, FAQ,
   logos, testimonials, CTA, nav, footer), include sections captured from real
   product sites. Take their structure and behavior, never another company's
   brand, copy or logo.
7. Write down what the good references agree on: layout, section order,
   elements present, density, where color is used. A pattern three references
   share is evidence; one reference is an opinion. No reference, no new
   pattern: do not add a colored block, badge style or layout that neither the
   references nor the project have.

## Let the user pick

When the user should choose (several components, three directions, a theme),
call `show` with the options instead of describing them in prose. Recommend
one, but wait for the pick; never choose for them. For directions, make each
one differ on at least two real axes (hierarchy, density, navigation model,
content emphasis, interaction, composition). Color-only variants do not count.
When the user rejects a direction, search again with what they said instead of
restyling the same idea.

## Build in the project's own language

1. Read `.21st/design.json` and `.21st/DESIGN.md`; if neither exists, run
   `21st init --design-context` (no sign-in needed). Read the target route,
   its closest components, project instructions and tokens.
2. Reuse the project's primitives first. Fetch code (`find {id}`) only for a
   result you will actually use, then adapt it to the project's stack, tokens,
   fonts and components instead of pasting it unchanged.
3. Install when the project uses shadcn: `21st add <user>/<slug>` or
   `21st add @<team>/<slug>`; stock shadcn also works with
   `npx shadcn@latest add "https://21st.dev/r/<user>/<slug>"`.
4. Keep the product's density, radii, typography, icons and rhythm unless the
   user asked for a redesign. Avoid decorative gradients, extra cards, glass,
   huge headlines and animation the project does not already use. Keep
   responsive behavior, keyboard access, visible focus, reduced motion, and
   loading, empty and error states. Never claim a component or token exists
   without opening it.
5. Record a direction the user chose in `.21st/design.json` under `decisions`.

## Check what you wrote

Run `check` on every UI file you changed (MCP: pass each file's path and full
content; CLI: `21st check <paths>`, `--json` for machine output, `--fix` for
deterministic fixes only). Then:

- Separate proven defects from design suggestions, and label suggestions as
  such. Give file and line for each finding, most severe first.
- Fix only safe, unambiguous findings automatically. Never silently redesign
  or change product behavior.
- Run the project's own checks, then `check` again to prove the fix. If
  nothing is proven wrong, say so and say what you inspected.

## Create when nothing fits

When `find` has nothing close and the user wants 21st to make it, call
`create {prompt}` (CLI `21st create "<prompt>"`). It needs 21st AI on the
account and uses its credits; without it, `create` says so, and you build the
alternatives yourself from `find` results. Share the preview link it returns,
let the user pick a take, then get its code with `create {projectId, take}`
and adapt it like any `find` result. Never start a second generation for the
same request. The full generate and iterate loop is in the `21st-ai` skill;
videos are in `21st-video`.

## Account and metering

Search and previews are free. Fetching component code has a free daily quota
and is unlimited on paid plans. CLI sign-in: `21st login`, or a `21st_sk_` key
from https://21st.dev/settings/api-keys in `API_KEY_21ST`. `21st whoami` shows
the account; `21st init --client <claude|cursor|codex|vscode|devin> --write`
writes MCP config.

## Optional packs

Install these only when the work calls for them:

- `21st-registry`: publish components, themes and templates to a team library,
  edit or unpublish them, manage the profile page.
- `21st-design-sync`: publish the project's design tokens as a 21st theme.
- `21st-video`: make and edit a product video beside the chat.
- `21st-ai`: generate and iterate on UI with hosted 21st AI.

## Report

Close with the references used (name, author, 21st link) and what you took
from each, the files changed, what `check` found and fixed, and anything you
looked for and did not find on 21st.

## Community and support

[Join the 21st community on X](https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp) for setup questions and feedback.
For account or billing issues, [contact support privately](https://21st.dev/mcp/support).
Keep API keys and account details out of the group chat.
