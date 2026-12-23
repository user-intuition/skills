# Changelog

Versions follow the plugin version in `plugins/user-intuition-research/.claude-plugin/plugin.json`.

## Unreleased

- Document the hosted 38-tool default and how to connect to the full catalog.
- Use the default catalog's study customization, report polling, and Hub chat tools in the workflow skills.

## 1.6.6: full catalog in the Claude plugin

- The existing Claude plugin declares the full hosted catalog as its bundled connection. The setup skill uses the connection already installed in the client.
- The Cursor plugin uses its own config file for the default hosted catalog.

## 1.6.5: participant consent and search words

- The Claude plugin description, the marketplace entry and both READMEs state participant consent: "Participants agree to a consent step before every interview." Anthropic's automatic directory check blocked the 2026-11-27 version with "Watches or records someone else; nothing says they are told." Kevin confirmed the sentence holds for every interview (2026-12-21).
- New one-line description everywhere, from the listing kit (Kevin 2026-12-21): "Qualitative research with real people: AI-moderated user and customer interviews, 4M+ vetted panel." Directories match searches on the short description, and we were absent for "customer interviews". "80+ languages" stays in every longer field.

## 1.6.4: listing kit copy

- New one-line description everywhere, from the listing kit: "Qualitative research with real people: AI-moderated interviews, 4M+ vetted panel, 80+ languages." It names the panel and languages, which directories and agents match on; the old line named neither. `scripts/check-skills.mjs` still enforces one line across manifests, the README and the listing draft.
- Manifest keywords add user-interviews, market-research, prototype-testing, participant-recruitment, focus-group-alternative and ai-moderated-interviews.
- `create-study-from-brief`, `field-a-panel` and `user-research` descriptions name the category nouns (user and customer interviews, market research, focus-group alternative, the 4M+ vetted consumer panel) so a plain request routes to them.

## 1.6.3: ChatGPT plugin and listing cleanup

- The Cursor manifests pointed at the deleted `icon.svg`; they now use `assets/logo.png` (from 1.6.2). Every manifest, `package.json` and `catalog.json` carry 1.6.3, and `scripts/check-skills.mjs` fails if they drift or the CHANGELOG has no entry.
- ChatGPT is listed as a plugin with a one-click install from the [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ad5de9718bc8191bf0a468cb455fed1). In `setup`, ChatGPT users install it there and sign in (Business, Enterprise and Edu workspaces may need an admin), and Codex users run `codex mcp login user-intuition`.
- One display name and one-line description everywhere ("User Intuition": "Run qualitative research with real people: AI-moderated in-depth interviews, concept tests, and prototype tests."), including `displayName` in the Claude plugin and marketplace entry. `catalog.json` carries them, and `scripts/check-skills.mjs` fails if a manifest, the README or a listing draft drifts.
- Shorter skill descriptions, each starting with "Use when", that keep the qualitative research, CPG, retail and tech triggers, so the ChatGPT package passes OpenAI's plugin-eval trigger-cost check.
- Cohort skills no longer tell the model to use a store, billing, CRM or analytics MCP. The user shares a list or export from those systems instead, per OpenAI's plugin guidelines, and `scripts/check-skills.mjs` fails on third-party MCP or connector instructions.
- Skills no longer link the pricing page. `user-research` and `setup` explain what cost depends on, offer a free draft study to get an exact `estimate_panel` estimate, and cover own-participant studies. The check covers `references/` too.
- `create-study-from-brief` names the default voice as the male interviewer voice, matching the `voice` field.
- `.github/workflows/sync-discovery.yml` also opens or updates a PR in the ChatGPT/Codex package (`Pen-and-Paper-AI/userintuition-mcpserver-ts`), after validation, only from `main`, and with a warning while its `scripts/sync-openai-skills.mjs` is missing.

## 1.6.2: logo

- New User Intuition logo (`assets/logo.png`) for the Claude plugin.

## 1.6.1: allowed-tools in every skill

- Every `SKILL.md` declares `allowed-tools: Read`, which directories such as claudskills.com require. In Claude Code this pre-approves only reading the skill's own reference files; every MCP action, including paid launches, still asks for permission. `scripts/check-skills.mjs` fails if a skill names any other tool.

## 1.6.0: consumer insights and practice run (unreleased)

- Consumer insights skills for CPG and retail: category and brand shoppers, brand switchers, shopper journey (path to purchase), and usage and attitudes, recruited from the consumer panel through behaviour-based screeners.
- `run-a-concept-test` covers packaging, claims and messaging tests.
- `interview-recent-buyers` and `interview-lapsed-customers` accept loyalty-card, retailer or store exports.
- A tool-free practice run of the discussion guide before approval, labelled "Practice run, not findings".
- Shared policy files ship inside each skill's own `references/` folder, so `npx skills add` installs keep working links.

## 1.5.0: cohort skills and agent packaging

- Five cohort skills: `interview-recent-buyers`, `interview-lapsed-customers`, `interview-cancellations`, `run-win-loss`, `investigate-drop-off`, with a shared cohort invite policy.
- `setup` skill: checks the connection and routes you to the right workflow.
- Cursor plugin manifest (`.cursor-plugin/plugin.json`).
- Per-skill Desktop ZIPs (`scripts/build-desktop-zip.mjs`) and a tag-only release workflow.
- README install matrix for Claude Code, Claude Desktop and claude.ai, Codex, Cursor, ChatGPT and any agent via `npx skills add`.

## 1.4.0: front door

- `user-research` skill: plan a study or synthesize research you already have with no account, then hand off to fielding with real people.
- The exporter marks which skills need an account.

## 1.3.3

- Skills aligned with the current planning and approval flows: queued study customization, human or delegated design decisions, synthetic respondents as a recruiting choice (chat only), and `estimate_panel` before every paid launch, which still needs separate approval of the plan and the quote.
- Organization context: resolve the workspace with `list_organizations` and verify it with `get_account` before estimates and approvals.
