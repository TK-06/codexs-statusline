# Codexs 0.173.0 compatibility port design

Date: 2026-12-02
Status: Approved by the user's request to continue inline implementation with executing-plans. The execution checklist is Task 11E in the master plan.

## Intent and approach

Keep codexs current while preserving the command footer, all currently supported truthful metrics and the ccstatusline-style editor. Global commands, caller-directory behavior and automatic verified updates remain the existing product goals.

The user selected freezing the tested 0.172.0 source as a reproducible checkpoint, then porting 0.173.0 before final bundle/release acceptance. The alternative was completing the whole 0.172.0 archive first: that adds a fully accepted fallback but spends another acceptance cycle on a superseded target.

Builder call: use the existing automated candidate-preparation path first. No new updater, provider architecture, UI or formatter change is proposed. A genuine compatibility failure is repaired in its owning seam with observed regression evidence.

## Verified inputs

Repositories: TK-06/codexs owns native/controller source on the existing automation/update-controller-initial controller branch. TK-06/codexs-statusline owns formatter/documentation; documentation stays on statusline-command.

| Input | Immutable identity |
| --- | --- |
| Tested native checkpoint | e1c49e6745915540d5ea369e79eb1e9d4ada999d, Codex 0.172.0 |
| Checkpoint upstream | 3d86e43b075adeba2193ec5c22ac92f55afd82e6 |
| Frozen checkpoint controller | f2c19807186b56e812f2bc27d0dbce2d1ad1355c |
| Checkpoint overlay | 67 paths; 501,984 bytes; SHA256 de8e9670f24fa9c14a8fb631e349f921ea038ae1540cdae9e2b23d8b05044b4a |
| Official target tag | rust-v0.173.0 |
| Annotated tag object | 1920a2494b8717bb64337a9b49a3fac4af586109 |
| Target source commit | fcff6f6317b59220fa4a928b10c8f75cc706960d |
| Target workspace version / Rust | 0.173.0 / 1.99.1 |
| Formatter | 14f08198418da204a1bedf846f725c41df8ab4ef, version 2.2.32 |
| Product version | 1.0.0 |

Official npm metadata for @openai/codex 0.173.0 and its 0.173.0-win32-x64 helper passed the existing selectUpstream identity/layout/integrity checks. Their SHA512 integrities are recorded in the private planning proof and must be independently revalidated before preparation; no package was installed.

| Official package | Verified integrity |
| --- | --- |
| @openai/codex 0.173.0 | sha512-DmeLXq5gNEktKqi4k3/VolB8oS5g36gtGbd5Oovuwj7wk5pRbtRb90KOvtUz4+2nZPh2GKC0apNxkVyYz/OD1A== |
| @openai/codex 0.173.0-win32-x64 | sha512-17keDGye1/cshxAZrRfFaiJObm6WaEjzXw91Knp/l4G2RMQIsFSch35sG2Sz5YXFAkiFDV37KNrsU5rqkQ/w7g== |

Native CI 46784411447 passed full TUI (6,421 passed, zero failed, seven ignored), config (430 passed) and build/quick checks on controller a434b3c7dc. The checkpoint owner suites passed 431 tests with no failures/skips/cancellations/todos under the normal Windows user context. These results establish a source/native checkpoint, not a signed bundle or acceptance of 0.173.0. Current-checkpoint regeneration and publication are recorded in the master plan.

0.173.0 was observed as latest stable during readiness inspection. Before execution, recheck current stable and resolve the tag, source, manifest, toolchain and package identities. A newer stable release or changed identity stops for a target decision; do not silently retarget or label an older build current.

## Inspection findings and risks

The complete local Git diff found 752 changed upstream paths, including 88 TUI paths; the GitHub compare file list was capped and is not the scope authority. Thirteen of our 67 overlay paths changed upstream. A per-file cached dry run applied 66 paths cleanly to the target; Cargo.lock was the only textual conflict. Applicability does not prove compilation or behavior.

prepareCandidate already excludes Cargo.lock from patch application and refreshes declared workspace versions against the selected official source. A read-only execution of readWorkspacePackages and refreshWorkspaceVersions found 178 target workspace packages, preserved all 1,324 external source-bearing lockfile blocks byte-for-byte and was idempotent. Preserve the new official dependency graph; never transplant the old lockfile or perform a general dependency update.

Review the upstream daemon-update policy/signature changes, cloud inventory/icon changes, SidebarDocumentLoaded tab identity, composer image/slash-input refactors and hook/status fixture changes. Preserve those upstream changes. The navigation-owner and command-metric/runner files have no upstream delta in this comparison; their regressions still need to pass.

## Candidate preparation and ownership

Use the frozen checkpoint descriptor with the existing selectUpstream, prepareCandidate and verifyCandidate interfaces in an owned isolated codexs-candidate-* workspace. Preparation fetches exact commits, applies the non-lock overlay, refreshes workspace-only versions and creates its normal automation/upstream/0.173.0-<controller-prefix> branch with provenance trailers. Ordinary task Git/GitHub writes follow the standing AGENTS authorization.

Keep the tested 0.172.0 and user checkouts intact. Reuse an existing candidate only when current provenance proves it identical. An overlay conflict, unknown source-less lock entry, unsupported manifest or unexpected path remains a hard failure for review. No validation bypass or overwrite of an unrelated branch is allowed.

If adaptation is necessary, use a separate 0.173.0 checkout in the dedicated automation namespace. Retain the official target code and carried feature assertions. Observe RED before repairing a genuine changed behavior; record already-passing carried tests without manufacturing a failure. Any path beyond the exact map below needs a concrete scope expansion before editing.

Freeze the actual resulting native commit and complete diff against fcff6f6317b59220fa4a928b10c8f75cc706960d. Regenerate the overlay, SHA256, accepted_sha and sorted actual paths, preserving schema, formatter pin and required feature/full/config/build suites. Commit IDs and path counts are outputs; do not guess them or force redundant deltas into the descriptor.

Verify owner suites and exact regeneration, then freeze the final controller before complete hosted acceptance. Avoid a preliminary full 0.173.0 run under the old controller solely to repeat it after metadata freezing. If failures require another source change, revalidate the resulting exact identities without weakening receipt binding.

## Behavior to preserve

- The command owns the footer while enabled; the saved official MCP provider remains selected and resumes upstream behavior when the command is removed.
- Command output stays on one row, including retained side panes, with truthful width accounting, agent separators and independent warning rows. Built-in/provider wrapping stays upstream.
- Preserve every currently mapped metric: model/reasoning, context usage/window, input/output/cached/thread totals, cached-input ratio, rate limits/resets, speed over matched active-time intervals, clocks and compaction count. Missing data stays missing; no fabricated cost or new metric schema.
- Preserve late/reset token baselines, visit/session resets, replay, trust gating, timeouts/cancellation and owned process-tree cleanup.
- Preserve the editor appearance, branding, customization and Claude-hook isolation; caller directories, argument forwarding and normal authorized access outside the starting directory.
- Preserve retained-side navigation and the distinction between cached and physical screen-size fixtures.

## Proposed exact File Map

These are the existing 67 native overlay paths in the immutable checkpoint descriptor. Design approval authorizes only needed adaptations here; other upstream code is read-only input. The unused retired rate_limits.rs path from the older 68-path map is not carried as editing authority.

```text
codex-rs/Cargo.lock
codex-rs/cli/src/main.rs
codex-rs/config/src/project_trust.rs
codex-rs/config/src/project_trust_tests.rs
codex-rs/tui/Cargo.toml
codex-rs/tui/src/app.rs
codex-rs/tui/src/app/agent_center/rows.rs
codex-rs/tui/src/app/agents_overview_tests.rs
codex-rs/tui/src/app/composer_hints_tests.rs
codex-rs/tui/src/app/config_persistence.rs
codex-rs/tui/src/app/daemon_menu.rs
codex-rs/tui/src/app/daemon_menu_tests.rs
codex-rs/tui/src/app/empty_state_animation_tests.rs
codex-rs/tui/src/app/event_dispatch.rs
codex-rs/tui/src/app/owned_transcript_follow_tests.rs
codex-rs/tui/src/app/owned_transcript_input_tests.rs
codex-rs/tui/src/app/owned_transcript_tests.rs
codex-rs/tui/src/app/startup.rs
codex-rs/tui/src/app/test_support.rs
codex-rs/tui/src/app/tests.rs
codex-rs/tui/src/app/tests/active_reconnect_tests.rs
codex-rs/tui/src/app/tests/background_exit_tests.rs
codex-rs/tui/src/app/tests/safety_buffering.rs
codex-rs/tui/src/app/tests/session_lifecycle_requests.rs
codex-rs/tui/src/app/tests/startup_defaults_tests.rs
codex-rs/tui/src/app/tests/startup_frame_tests.rs
codex-rs/tui/src/app/tests/startup_warnings_tests.rs
codex-rs/tui/src/app/thread_routing.rs
codex-rs/tui/src/app/turn_tips_tests.rs
codex-rs/tui/src/app_event.rs
codex-rs/tui/src/bottom_pane/chat_composer.rs
codex-rs/tui/src/bottom_pane/chat_composer/reconnect_tests.rs
codex-rs/tui/src/bottom_pane/chat_composer/status_surface.rs
codex-rs/tui/src/bottom_pane/chat_composer/vim_search_tests.rs
codex-rs/tui/src/bottom_pane/command_popup.rs
codex-rs/tui/src/bottom_pane/mod.rs
codex-rs/tui/src/bottom_pane/status_line.rs
codex-rs/tui/src/chatwidget.rs
codex-rs/tui/src/chatwidget/constructor.rs
codex-rs/tui/src/chatwidget/protocol.rs
codex-rs/tui/src/chatwidget/session_flow.rs
codex-rs/tui/src/chatwidget/status_controls.rs
codex-rs/tui/src/chatwidget/status_line_command_glue.rs
codex-rs/tui/src/chatwidget/status_line_command_integration_tests.rs
codex-rs/tui/src/chatwidget/status_surfaces.rs
codex-rs/tui/src/chatwidget/statusline_reader.rs
codex-rs/tui/src/chatwidget/tests/app_server.rs
codex-rs/tui/src/chatwidget/tests/helpers.rs
codex-rs/tui/src/chatwidget/tests/history_replay.rs
codex-rs/tui/src/chatwidget/tests/plan_mode.rs
codex-rs/tui/src/chatwidget/tests/popups_and_settings.rs
codex-rs/tui/src/chatwidget/tests/slash_commands.rs
codex-rs/tui/src/chatwidget/tests/status_and_layout.rs
codex-rs/tui/src/custom_terminal.rs
codex-rs/tui/src/history_cell/notices.rs
codex-rs/tui/src/history_cell/session.rs
codex-rs/tui/src/history_cell/tests.rs
codex-rs/tui/src/lib.rs
codex-rs/tui/src/local_settings.rs
codex-rs/tui/src/startup_draft_layout_tests.rs
codex-rs/tui/src/startup_draft_tests.rs
codex-rs/tui/src/status/card.rs
codex-rs/tui/src/status/tests.rs
codex-rs/tui/src/status_line_command.rs
codex-rs/tui/src/status_line_command_smoke.rs
codex-rs/tui/src/status_line_command_tests.rs
codex-rs/tui/src/update_prompt.rs
```

Controller production edits are limited to codexs/upstream/overlay.json and codexs/upstream/overlay.patch. Workflow, updater, release/evidence implementations and tests are read-only owners unless a demonstrated incompatibility receives a scope expansion.

Documentation is this design and the existing docs/superpowers/plans/2026-10-31-codexs-automatic-updates.md. The execution checklist will extend that master plan after approval. Private prefixed support proofs stay in the existing ignored plan workspace and are never committed fixtures or release inputs.

## Verification and acceptance

Run the existing owner suites on the new descriptor, then the complete recursively enumerated release/upstream/update Node gate and existing PowerShell/installer wrappers on final controller sources. Require positive discovery and zero failed/cancelled/skipped/todo cases. Use the normal Windows user context; do not alter execution policy or treat a sandbox access failure as a pass.

All Rust/native builds, tests and formatting remain hosted only. Keep --release --locked, one Cargo job per runner, LTO off, debug=0, TUI optimization level 1, serial full tests, INSTA_UPDATE=no and existing containment/resource/cleanup guards. Full/baseline caps stay 240 minutes, other native caps 180 minutes, and other job limits stay unchanged. No local Cargo or native CLI execution.

Use existing independent feature/full/config/build plus formatter/quick scopes for the exact final native/controller/base/formatter identities. Read actual 0.173.0 discovery rather than assuming 0.172.0 totals. Require zero failures and no lost carried regressions. New full-suite ignore identities need verified target-baseline evidence and explicit policy review; no blanket ignores or filtered full/config acceptance.

Expected snapshots from official 0.173.0 are read-only input. Official changes between upstream versions are inherited from that commit; never edit/regenerate/accept our own snapshot deltas, .snap.new or .pending-snap. Synthetic fixtures only: no real payload captures, home configuration, session IDs or user absolute paths in committed fixtures.

After source-bound evidence passes, use the existing public pre-bundle collector and bundle/evidence scopes for the real extracted Windows distribution, installed update/adoption/recovery behavior, privacy/resource guards and exact archive. Preserve original reference identities and artifact retention headroom. Do not mix replacement binaries into accepted bytes or reuse 0.172.0 receipts as 0.173.0 evidence.

Complete the existing whole-change review and fresh stable-version check. Success produces a verified current release candidate and activation proposal. Main merges, signing keys/secrets, publication, enable switches, global enrollment, PATH/profile/config edits and installation remain separate Task 11 Steps 5-6 and Task 12 approvals.

## Non-goals and failure conditions

No multiline footer, widget/UI redesign, new provider architecture, local Rust build, new codexs runtime dependency or broad refactor. Official upstream dependency changes are inherited unchanged.

The slice is incomplete if metrics/customization regress, input or cleanup fails, expected snapshots are changed, assertions disappear, provenance cannot reproduce the candidate, required evidence is missing, or a superseded release is promoted as latest. Preserve older verified source, proof and installations; check artifact availability before relying on a download. No force push or destructive cleanup is included.

## Builder discretion and next approval

The builder chooses private helper names and ordinary implementation details within the map, using current workflow parallelism. Immutable inputs, behavior/data contracts, resource limits and acceptance requirements are fixed.

Fresh Rust/Windows CLI and release-engineering builder check completed on 2026-12-02: nothing important left. This checked planning ambiguities; native 0.173.0 compile/runtime verification remains an implementation gate.

The user approved this written design and requested inline implementation. Writing-plans produced the Task 11E execution checklist in the master plan before candidate preparation; executing-plans preserves that inline method and the scope and verification gates above.
