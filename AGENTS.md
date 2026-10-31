# Hermes development

Complete the requested change with a proportional workflow. Keep the user's selected manager; use plans, workers, and independent reviews only when useful. Preserve unrelated work and verify material claims against the current checkout.

## Project entry points

`run_agent.py` owns the conversation loop; `model_tools.py` and `tools/registry.py` own tool discovery/dispatch; `hermes_cli/` owns CLI/configuration; `gateway/` owns messaging; `ui-tui/` plus `tui_gateway/` own the TUI. Consult the relevant section of [the development reference](docs/agent-development-reference.md) when changing one of these surfaces. Do not read the entire manual for a local edit.

## Invariants

- Preserve prompt caching: do not mutate historical context or toolsets during a conversation. Prompt-state changes normally take effect next session; an explicit `--now` option may invalidate immediately.
- Use `get_hermes_home()` for profile-scoped state and `display_hermes_home()` in user-facing paths. Profile enumeration intentionally remains anchored to the user's home. Tests use temporary state, never real credentials or `~/.hermes`.
- Put settings in `config.yaml` and secrets in `.env`. Add defaults through the relevant loader; bump config versions only for migrations. Check CLI and gateway loaders when both must see a new setting.
- Extend generic plugin hooks/interfaces rather than adding provider-specific logic to core. Tool handlers return JSON strings. Do not hardcode unavailable cross-tool names in schema descriptions.
- Register slash commands centrally. Approval/control commands must bypass both gateway message guards. Credential-bearing gateway adapters use scoped token locks.
- The dashboard embeds the real Ink TUI; extend it for transcript/composer behavior. Supporting React panels must not disrupt the terminal session. Use the existing curses UI for new CLI menus.
- Keep heavier or niche skills under `optional-skills/`. Verify actual import/resolution behavior before activating previously unused code.

## Local validation

Use `scripts/run_tests.sh <relevant tests>` for Python changes; it isolates credentials, state, locale, and worker count. For TUI changes, use the applicable `ui-tui` type-check, lint, build, or test scripts. Test behavior and invariants rather than snapshots of changing catalogs. Broaden checks for integration risk; reuse valid results when code and environment are unchanged. Report checks not run and why.

Do not add, enable, or trigger hosted CI for PRs, pushes, or schedules, or require hosted merge checks. Existing tag-triggered artifact build/sign releases are the exception. Check workflow triggers before pushing. Run the applicable gates locally.
