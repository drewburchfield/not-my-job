# Changelog

All notable changes to the not-my-job marketplace.

---

## [2.13.0] - 2026-12-02

### Changed
- braintrust 1.17.1: cross-model diff audit guidance; cancel and timeouts stop everything a seat or the probe started; private per-user probe profiles and PTY helper; probe failures surface instead of reusing an old cache; safer release tagging; plugin description synced
- project-bootstrap 1.5.2: quality-gate and the Review Suite SPEC flag unrequested defensive drift; unused quality-gate scripts removed
- happenstance-navigator 1.0.2: bundles the Happenstance MCP server (`https://happenstance.ai/mcp`) that its skills call, under the plugin-scoped tool names
- helpscout-navigator 1.1.1: the skill calls the bundled server's tools by their plugin-scoped names
- openclaw-1password 2.0.2: setup runs on the macOS system bash (the migrate step used bash 4 associative arrays), and prompts no longer leak into captured answers
- Every plugin entry now pins its release tag with `ref`, so installs get the tagged release instead of the head of the plugin's default branch
- helpscout-navigator and openclaw-1password entries now carry their plugin.json descriptions

### Releases between 2.6.6 and 2.12.0 (backfilled from git history)
- 2.12.0 (2026-11-21): braintrust 1.17.0, peerpanel CLI, fixed brief, preflight ping
- 2.11.0 (2026-11-21): braintrust 1.16.0, gemini-4-neon-high, gpt-6.2-astra, OpenCode 2.x
- 2.10.1 (2026-10-23): braintrust 1.15.1, harness refresh, all pins hold
- 2.10.0 (2026-10-16): braintrust 1.15.0, gemini-4-argon-high, `claude -p --safe-mode`
- 2.9.0 (2026-10-07): braintrust 1.14.0, harness refresh, gpt-6.1-sol fallback, agy hooks
- 2.8.0 (2026-09-22): braintrust 1.13.0, xAI via Cursor CLI, Opus 5.5 peer
- 2.7.0 (2026-09-16): braintrust 1.12.0, identity isolation, gpt-6-astra, opus-4.8-1m peer

Earlier gaps: 1password-management 1.3.0 landed on 2026-08-03 (before 2.6.6) without a marketplace version bump, and a 2026-07-10 commit had already used 2.7.0 for 1password-management 1.2.1 before later releases restarted at 2.6.3.

---

## [2.6.6] - 2026-08-22

### Changed
- Bumped marketplace metadata to 2.6.6
- Updated braintrust plugin reference to 1.11.0

### braintrust
#### 1.11.0
- Claude consult default `opus`; agy pin `gemini-3.7-flash-high` with JSON print output
- Grok default `grok-4.6`; OpenCode `--variant max` when the resolved model contains `glm-5.3`
- Codex remains `gpt-5.6-sol`; harness invocation refresh (agy JSON, Grok `--no-auto-update`, Codex `error`/`turn.failed`)

---

## [2.6.2] - 2026-07-10

### Changed
- Bumped marketplace metadata to 2.6.2
- Updated 1password-management to 1.2.0

### 1password-management
#### 1.2.0
- Hybrid skill: auth, agent hygiene, item create, secrets runtime
- Service accounts, multi-account, vaults/documents, shell plugins
- op run / inject / read first-class

---

## [2.6.1] - 2026-07-10

### Changed
- Bumped marketplace metadata to 2.6.1
- Updated 1password-management plugin reference to 1.1.0 (agent auth, run/inject/read, item create)

### 1password-management
#### 1.1.0
- Hybrid skill: auth ladder, service accounts, agent hygiene
- `op run` / `op inject` / `op read` and secret references first-class
- Item create recipes in references/item-create.md
- OpenClaw remains openclaw-1password plugin

---

## [2.6.0] - 2026-07-10

### Changed
- Bumped marketplace metadata to 2.6.0
- Updated project-bootstrap plugin reference to 1.5.0 (multi-harness Review Suite)

### project-bootstrap
#### 1.5.0
- Portable Review Suite (SPEC, six lenses, host adapters for Claude/Codex/Grok/OpenCode/agy)
- quality-gate hybrid rewrite: capability probe, tier honesty, no unconditional Devin sleep
- ship-loop and supervision-loop wire to same suite; supervision genericized (operator)
- Deterministic evals with v1.4.0 A/B baselines (77 checks green)

---

## [2.5.0] - 2026-07-09

### Changed
- Bumped marketplace metadata to 2.5.0
- Archived three plugins from the installable catalog (repos remain live and independently maintained):
  - `linkedin-message-triage` (1.0.8)
  - `markdown-to-confluence` (1.0.7)
  - `cre-property-research` (1.0.7)
- Recorded them under `metadata.archived` in marketplace.json (not installable; for bookkeeping)
- README: active plugin table reflects catalog; archived section documents repos + reason
- pre-commit: skip version sync for plugins listed in `metadata.archived`

### Active catalog (8)
- braintrust, project-bootstrap, openclaw-1password, happenstance-navigator, helpscout-navigator, subscription-cleanse, readme-craft, 1password-management

---

## [2.4.0] - 2026-07-09

### Changed
- Bumped marketplace metadata to 2.4.0
- Updated braintrust plugin reference to 1.9.0 (multi-harness hybrid skill, no Gemini CLI, OpenCode, durable evals)

### braintrust
#### 1.9.0
- Hybrid always-on skill (eval-backed); deep docs in references/ on demand
- Remove Gemini CLI; Google path is agy only
- Add OpenCode with user-default model discovery (no hardcoded vendor id)
- Grok default model grok-4.5; Codex clean CODEX_HOME + --ignore-user-config
- Multi-host matrix: Claude Code, Codex, Grok, OpenCode, agy
- Probe/PTY scripts as real assets; durable matrix evals under evals/
- Minor version bump

---

## [2.3.0] - 2026-06-17

### Changed
- Bumped marketplace metadata to 2.3.0
- Updated braintrust plugin reference to 1.8.0 (grounded protocol, Goal Cards with session scoping, etc.)

### braintrust
#### 1.8.0
- Integrate Skeptical Colleague / grounded protocol (6-step: goal restatement, assumptions audit, evidence mandate, fidelity check, honesty review, explicit GROUNDED/NOT GROUNDED verdict)
- Add Goal Cards with `session_anchor` for thread/session scoping; default history search limited to same session (per preference)
- Goal Cards stored at `.braintrust/goal-cards/` (standard location next to sessions)
- Active context curation in orchestrator; replaces variable host-agent context packaging
- Grok leg prefers `/grounded-colleague` routing when available
- Updated all invocation strategies, protocol docs, templates, examples, and saving format
- Minor version bump

---

## [2.0.0] - 2026-02-26

### Changed
- Transformed from monorepo to marketplace registry
- Each plugin now lives in its own GitHub repo
- marketplace.json uses external git URL refs instead of bundled source
- Plugin changelogs now live in their respective repos

---

## Pre-2.0.0 plugin history

History from when plugins were bundled in this repo. Future changes are tracked in each plugin's own repo.

### braintrust

#### 1.8.0
- Integrate Skeptical Colleague / grounded protocol (6-step: goal restatement, assumptions audit, evidence mandate, fidelity check, honesty review, explicit GROUNDED/NOT GROUNDED verdict)
- Add Goal Cards with `session_anchor` for thread/session scoping; default history search limited to same session (per preference)
- Goal Cards stored at `.braintrust/goal-cards/` (standard location next to sessions)
- Active context curation in orchestrator; replaces variable host-agent context packaging
- Grok leg prefers `/grounded-colleague` routing when available
- Updated all invocation strategies, protocol docs, templates, examples, and saving format
- Minor version bump

#### 1.3.0 (2026-02-16)
- Add context packaging template for project-aware outbound queries
- Add session persistence: save consultation results to `.braintrust/sessions/`

#### 1.2.0 (2026-02-16)
- Add MCP noise parsing to all Gemini examples
- Address cross-model review findings

#### 1.1.7 (2025-01-24)
- Add self-critique prompt pattern for improved consultation quality
  - Validated via A/B testing: 100% compliance, +40% issue discovery
  - New section in SKILL.md with usage guidance and examples

#### 1.1.6
- Clarify braintrust:consult command instructions

#### 1.1.5
- Add strict mode and versions
- Rename commands for clarity

#### 1.1.4
- Add explicit "consult all three" default behavior
- Fix critical documentation gaps from reverse logic validation

#### 1.1.3
- Enable all 3 CLIs as braintrust (including Claude subagent from Claude Code)
- Remove multi-harness appendix, keep only Claude subagent docs

#### 1.1.2
- Make health checks optional (only run diagnostics on failure)
- Add instruction to run all CLI invocations as background tasks

#### 1.1.1
- Fix slow health checks

#### 1.1.0
- Initial release

### helpscout-navigator

#### 1.0.5
- Improve setup diagnostic flow
- Clarify setup instructions with step-by-step flow

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.2
- Add complete metadata to plugin manifest

#### 1.0.1
- Initial release

### subscription-cleanse

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.1
- Initial release

### cre-property-research

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.1
- Initial release

### linkedin-message-triage

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.1
- Initial release

### markdown-to-confluence

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.1
- Initial release

### readme-craft

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.1
- Initial release

### 1password-management

#### 1.0.4
- Add strict mode and versions

#### 1.0.3
- Add author, category, homepage to marketplace entries

#### 1.0.1
- Initial release
