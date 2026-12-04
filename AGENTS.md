# AGENTS.md

This repository holds two Agent Skills: `skills/gitlab-duo-setup/`, which turns
on GitLab Duo Agent Platform and connects Claude Code, Codex, Cursor, Devin,
Kiro or OpenCode to the GitLab MCP server, and `skills/gitlab-mr-followup/`, which
follows a merge request to merge. The repository root is also a Claude plugin,
GitLab Duo Setup, `gitlab-duo-setup` (`.claude-plugin/plugin.json`), and a
Kiro power in the Agent Plugins 1.0.0 format (`plugin.json`). See `README.md`.

- Keep the skill harness-neutral: it must work in Claude Code, Codex, Cursor,
  Devin, Kiro and OpenCode.
- Keep each `description` in `SKILL.md` frontmatter at 1024 characters or
  fewer. That's the Agent Skills limit, and Kiro's docs set the same maximum.
- Bump `metadata.version` in `SKILL.md` and add a `CHANGELOG.md` entry when you
  change the skill. Update the version in the Fix CI/CD Pipeline automation
  description too, in `scripts/automations.sh`, `references/graphql.md` and
  step 3c of `SKILL.md`.
- Docs are customer-facing: describe what the skill does today, and say plainly
  what is not automated yet.
- When a release changes either skill, bump `version` in
  `.claude-plugin/plugin.json` and the root `plugin.json` too. Claude Code
  uses it to tell installed copies there's an update. Keep the two manifests'
  `description` and links in sync. Keep the plugin layout: skills stay in
  `skills/`, and `plugin.json`, `README.md`, `LICENSE` and `assets/icon.png`
  stay at the root.
- The root `plugin.json` must validate against the Agent Plugins 1.0.0
  schema, which rejects unknown top-level fields. Don't add `displayName`,
  `icon` or other Claude-only fields there; they belong in
  `.claude-plugin/plugin.json`.
- Quote frontmatter values in `SKILL.md` that contain a colon.
