# Codexs 0.174.0 port and activation-readiness design

Date: 2026-12-08
Status: Approved for inline implementation on 2026-12-08 by the user after reviewing the written proposal, including the300/330-minute overall budget adjustment. Preserve0.173.0 as the fallback. Production activation remains a separate gate.

## Outcome and boundaries

Port the existing command footer and editor to official Codex 0.174.0, accept its real Windows bundle, and prepare a tested controller descended from current main. Preserve the existing metrics, customization, caller-directory behavior and updater trust boundaries. This extends the approved automatic-updates architecture; it does not introduce a new provider, UI or distribution protocol.

0.173.0 is an accepted unsigned historical checkpoint: controller40e6c29f1b8313cbe2a8fa3855c091787d3e4467, native5117a41fa48a722553d60b3ce43387266f94cbb7, upstreamfcff6f6317b59220fa4a928b10c8f75cc706960d. Its cached archive is173482370bytes, SHA2567cdfa7ccd0a99fee182358372425f4b969afa9e842bd3be007e95a266c8a3058. Keep its source, branches, receipts and bytes intact. Its original native binary artifact expires2026-12-09T16:04:39Z; expiration does not invalidate the cached historical proof, but blocks fresh receipt reuse. No old receipt may certify 0.174.0.

## Verified target and controller inputs

| Input | Identity |
| --- | --- |
| Official stable | 0.174.0; rust-v0.174.0; published2026-12-04T02:05:06Z |
| Annotated tag object | 1aa9d8b4d3737552402b954ea6cd8a83e8307605 |
| Official source | 2d42293d1d32079068f1e4ed8aa70fdbf146ec01 |
| Workspace / Rust | 0.174.0 / 1.99.1 |
| Existing reviewed controller | 40e6c29f1b8313cbe2a8fa3855c091787d3e4467 |
| Main observed for integration | 9b67ddf24c9c8642ceca2f263d4a3f23c14b8798 |
| Formatter | 14f08198418da204a1bedf846f725c41df8ab4ef / 2.2.32 |
| Product | 1.0.0 |

Official npm @openai/codex0.174.0 integrity: sha512-lPOTUPn9688OtXstkfYbllzTrvOjdQQO5n6Z9k6+H6R4G8Yn6ZIJULBlDoDCEmZkQkRhJB0eohT2i7PjjYjxTQ==

Official npm platform helper0.174.0-win32-x64 integrity: sha512-mtEih+wFTZwiWqY+zpuf7PIknEDUUAob5s3Cr5uRu4YeNYUZr9kJrNEZGLmYLs23gUj4Xu4kja1MpKiEr7DlEQ==

Sources: [official release](https://github.com/openai/codex/releases/tag/rust-v0.174.0), resolved tag and exact source Git objects, official npm metadata through the existing selectUpstream owner. Revalidate latest stable, tag/source and both packages before preparation and immediately before each acceptance transition. A new stable, retag, package change or failed lookup stops; do not silently retarget, fabricate a historical observation or retry an uncertain POST.

## Actual compatibility findings

The complete173-to174 Git diff has2282 changed paths. Fifty of67 native overlay paths intersect upstream changes. A read-only cached textual check passes45 of66 non-lock paths; the following21 require manual three-way conflict resolution. These are applicability failures, not observed Rust test failures or permission to discard upstream code.

```text
codex-rs/tui/src/app.rs
codex-rs/tui/src/app/agent_center/rows.rs
codex-rs/tui/src/app/agents_overview_tests.rs
codex-rs/tui/src/app/config_persistence.rs
codex-rs/tui/src/app/event_dispatch.rs
codex-rs/tui/src/app/owned_transcript_input_tests.rs
codex-rs/tui/src/app/startup.rs
codex-rs/tui/src/app/test_support.rs
codex-rs/tui/src/app/tests.rs
codex-rs/tui/src/bottom_pane/chat_composer.rs
codex-rs/tui/src/chatwidget.rs
codex-rs/tui/src/chatwidget/status_controls.rs
codex-rs/tui/src/chatwidget/tests/helpers.rs
codex-rs/tui/src/chatwidget/tests/plan_mode.rs
codex-rs/tui/src/chatwidget/tests/popups_and_settings.rs
codex-rs/tui/src/chatwidget/tests/slash_commands.rs
codex-rs/tui/src/chatwidget/tests/status_and_layout.rs
codex-rs/tui/src/history_cell/tests.rs
codex-rs/tui/src/local_settings.rs
codex-rs/tui/src/status/card.rs
codex-rs/tui/src/status/tests.rs
```

The official174 workspace contains182 packages. The existing in-memory workspace-only lock refresh preserves all1339 external source-bearing package blocks byte-for-byte and is idempotent. Preserve174's dependency graph; exclude Cargo.lock from overlay application and refresh only declared workspace versions. No general cargo update, copied173 lockfile or dependency pin change.

Use an owned isolated174 checkout for deliberate human-directed porting within the67-path map. Resolve the21 conflicts against both official upstream deltas and the reviewed fork delta. Carry every existing feature assertion and preserve upstream event/startup/composer/status/navigation behavior. A moved owner outside this map requires a concrete expansion before editing. No automatic unattended conflict-repair capability is added to the routine updater: its OVERLAY_CONFLICT hard stop remains.

## Controller integration before expensive acceptance

Current main and the173 controller diverge (80 ahead/165 behind), so the checkpoint cannot be fast-forwarded onto main. Prepare a new isolated automation/update-controller-0.174.0 branch descended from the freshly rechecked main SHA. Transfer only the45 enumerated controller paths below from the reviewed checkpoint. Main currently has only codexs-statusline.yml and .gitattributes among those paths; AGENTS.md and codexs/** are absent.

Copy controller-owned files byte-for-byte before the four deadline files and overlay metadata change. Preserve existing .gitattributes entries and append only codexs/upstream/overlay.patch -text. Create the existing standing Git/CI instruction in AGENTS.md when absent; if main gains instructions before execution, preserve them and append only that section. Never merge the old controller's unrelated Rust history, overwrite a moved main, force-push or change the default branch.

Freeze the final controller on this main-descended branch before hosted acceptance. Candidate provenance distinguishes the preparation controller, final descriptor controller, official source and native commit. A later separately approved fast-forward of unchanged main to this tested commit can preserve its identity. If main moves, stop and replan/revalidate the resulting controller before activation; no untested merge SHA inherits the receipts.

## Proposed bounded total-deadline correction

Observed successful stages, excluding human waiting gaps: initial parallel feature/cleanup/formatter189m55s; subsequent bundle50m17s; final evidence25m04s; combined265m16s. The existing runAcceptance total deadline is240minutes, so the same successful stages cannot finish automatically within that policy.

Propose exactly two policy values: runAcceptance's monotonic overall deadline240 ->300minutes, including its safe-integer overflow guard; codexs-release.yml acceptance orchestration job300 ->330minutes. Keep all native/full/baseline/quick/formatter/bundle/evidence job limits, test/process deadlines, assertions, resource guards and cleanup unchanged. This is an overall orchestration allowance, not extra Cargo concurrency or a promise that every maximum leaf duration fits. The synthetic budget tests must exercise one continuous267-minute successful chain and a300-minute timeout.

The330-minute job remains under GitHub-hosted's360-minute limit; [GitHub Actions limits](https://docs.github.com/en/actions/reference/limits). Approval of this proposal must explicitly include the300/330-minute change because the earlier plan fixed those budgets. No graph redesign, duplicate-gate bypass or acceptance reuse exception is proposed.

## Native behavior and acceptance contract

- Preserve command/provider ownership and the saved official MCP provider selection; command removal restores upstream provider behavior.
- Keep command output on one row, truthful width, retained side-pane navigation, agent separators and independent warning rows; built-in/provider wrapping follows upstream.
- Preserve all mapped model/reasoning/context/input/output/cached/thread/cache-ratio/rate-limit/reset/speed/clock/compaction data and customization. Missing data stays missing. Speed tokens and elapsed active time use matching intervals; late/reset baselines do not reset unrelated totals.
- Preserve session/replay/reset/config reload/trust handling, bounded timeout/cancellation and owned process-tree cleanup. Preserve caller cwd/arguments and normal authorized outside-directory access.
- Preserve branding/editor settings/Claude-hook isolation and extra saved lines. No multiline, new metrics/schema, UI redesign or formatter source change.
- Use synthetic fixtures only. Official174 snapshots are inherited read-only; never accept edited expected snapshots, .snap.new or .pending-snap to make a test pass.

Hosted Rust only: --release --locked, one Cargo job, LTOoff/debug0/TUIopt1, serial full/baseline tests, INSTA_UPDATE=no and existing guards. Full/baseline job cap240minutes, other native180, quick30, formatter20, bundle30, evidence10 remain fixed. No local Cargo, rustfmt or native binary execution. Local Node/PowerShell suites use the normal user context without changing or bypassing execution policy.

Run complete feature, unfiltered full TUI, config and CLI build/version checks plus formatter/quick on exact final identities. All154 carried173 feature identities must remain accounted for; actual174 discovery may increase. Required failures/guards/cancellations block acceptance. Only the existing seven approved full-suite ignores are preauthorized; any new ignore needs target-baseline evidence and review, not a blanket filter. Official baseline lock mismatch may use a separately reviewed workspace-only diagnostic; that baseline is never a feature candidate or release.

After source acceptance, collect the six original source-bound references, then real extracted Windows bundle/update/adoption/recovery acceptance and exact-archive evidence. Recheck at least three hours retention headroom before each reuse; never substitute a new binary into old references. Keep original receipts, distributions, archive hash/size and all eight suite bindings. Private dispatchers must execute the tested live-stable guard before creating a receipt/POST and record the observation, plus reconcile uncertain requests through exact GETs rather than redispatching.

## Exact File Map

Paths are relative to TK-06/codexs. The controller transfer authority is exactly45 paths. Beyond byte transfer, only controller.cjs, controller.test.cjs, codexs-release.yml and workflow.test.cjs receive the proposed budget changes; only overlay.json/patch receive port metadata regeneration. No other updater/publisher/installer implementation change is authorized by approving this plan.

```text
codexs/README.md
codexs/install.Tests.ps1
codexs/install.ps1
codexs/release/check-tests.cjs
codexs/release/check-tests.test.cjs
codexs/release/controller.cjs
codexs/release/controller.test.cjs
codexs/release/evidence.cjs
codexs/release/evidence.test.cjs
codexs/release/package.cjs
codexs/release/package.test.cjs
codexs/release/publish.cjs
codexs/release/publish.test.cjs
codexs/release/workflow.test.cjs
codexs/test-support/update-fixtures.cjs
codexs/update/archive.Tests.ps1
codexs/update/archive.ps1
codexs/update/bootstrap.cjs
codexs/update/bootstrap.test.cjs
codexs/update/coordinator.Tests.ps1
codexs/update/coordinator.ps1
codexs/update/e2e.test.cjs
codexs/update/enroll.Tests.ps1
codexs/update/enroll.ps1
codexs/update/http.cjs
codexs/update/http.test.cjs
codexs/update/launch.cjs
codexs/update/launch.test.cjs
codexs/update/paths.cjs
codexs/update/paths.test.cjs
codexs/update/protocol.cjs
codexs/update/protocol.test.cjs
codexs/update/stage.cjs
codexs/update/stage.test.cjs
codexs/update/state.cjs
codexs/update/state.test.cjs
codexs/upstream/overlay.json
codexs/upstream/overlay.patch
codexs/upstream/upstream.cjs
codexs/upstream/upstream.test.cjs
.github/workflows/codexs-statusline.yml
.github/workflows/codexs-upstream.yml
.github/workflows/codexs-release.yml
.gitattributes
AGENTS.md
```

Native adaptation authority is the original67 paths, the approved key_chords.rs test and the approved status_view.rs/status_command_tests.rs owners, for71 paths below. The original67 matched the frozen173 descriptor at initial execution. On2026-12-09 the user approved adding only key_chords.rs to address the hosted sidebar-test stack overflow with the existing boxed_future helper. Final descriptor paths are the actual diff subset; this expansion does not authorize production, snapshot, resource or deadline changes.

On2026-12-09 the user additionally approved codexs/update/launch.test.cjs for bounded transient-EBUSY polling regressions/fix, and codex-rs/tui/src/chatwidget/status_view.rs plus chatwidget/tests/status_command_tests.rs for consistent report-supplied version rendering and fixture normalization. The existing mapped status/card.rs exposes its stored version. Expected snapshots, production version values and all CI/resource deadlines remain unchanged.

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
codex-rs/tui/src/app/tests/key_chords.rs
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
codex-rs/tui/src/chatwidget/status_view.rs
codex-rs/tui/src/chatwidget/statusline_reader.rs
codex-rs/tui/src/chatwidget/tests/app_server.rs
codex-rs/tui/src/chatwidget/tests/helpers.rs
codex-rs/tui/src/chatwidget/tests/history_replay.rs
codex-rs/tui/src/chatwidget/tests/plan_mode.rs
codex-rs/tui/src/chatwidget/tests/popups_and_settings.rs
codex-rs/tui/src/chatwidget/tests/slash_commands.rs
codex-rs/tui/src/chatwidget/tests/status_and_layout.rs
codex-rs/tui/src/chatwidget/tests/status_command_tests.rs
codex-rs/tui/src/custom_terminal.rs
codex-rs/tui/src/history_cell/notices.rs
codex-rs/tui/src/history_cell/session.rs
codex-rs/tui/src/history_cell/tests.rs
codex-rs/tui/src/lib.rs
codex-rs/tui/src/local_settings.rs
codex-rs/tui/src/pets/image_protocol.rs
codex-rs/tui/src/startup_draft_layout_tests.rs
codex-rs/tui/src/startup_draft_tests.rs
codex-rs/tui/src/status/card.rs
codex-rs/tui/src/status/tests.rs
codex-rs/tui/src/status_line_command.rs
codex-rs/tui/src/status_line_command_smoke.rs
codex-rs/tui/src/status_line_command_tests.rs
codex-rs/tui/src/update_prompt.rs
```

Formatter documentation scope: this design and docs/superpowers/plans/2026-10-31-codexs-automatic-updates.md. Preserve other user modifications/untracked designs. Private task11-port174-* proof helpers/records remain in the master plan's existing ignored workspace, never committed fixtures or release inputs.

## Delivery sequence and later gates

Task11F in the master implements integration, budget RED/GREEN, bounded manual port, descriptor regeneration/freeze, exact-source hosted acceptance, then fresh whole-change review and activation handoff. Preserve the selected inline executing-plans method, with one fresh final reviewer and no per-task implementer/reviewer agents.

Completion here yields a verified unsigned current candidate and concrete activation proposal. It does not enable automatic updates. Separately approve Task11 Steps5-6: exact main publication, production Ed25519 key creation/provisioning and public fingerprint, CODEXS_RELEASE_SIGNING_KEY/CODEXS_RELEASE_PUBLIC_KEY, first signed manual-initial release and user observations, then recurring CODEXS_UPDATES_ENABLED/CODEXS_RELEASES_ENABLED flags. Task12 remains global enrollment/PATH/config review, real caller-directory/editor/footer observations and second unattended signed adoption. No production key is generated just to fill a planning screen.

The builder chooses ordinary code details within these contracts; unresolved conflicts, changed official target, moved main, unavailable evidence, new owners outside the map or unexplained missing assertions stop the affected action for review. The user approved this design and requested immediate inline execution. Initial admission revalidated the exact174 source/packages and main. Implementation now follows Task11F; no production main write, key, publication, installation or PATH/profile/config change is authorized by this slice.

Approved target decision2026-12-09: official stable advanced to0.175.0 while repair3 was being verified. The user chose to finish0.174.0 as a historical checkpoint, then plan0.175.0. Permit only the private checkpoint guard to verify frozen0.174.0 tag/source/npm pins while explicitly recording live0.175.0; fail closed for a later stable, retag, changed packages, missing release or read failure. This covers scoped source/bundle/evidence validation and necessary candidate preparation/automation-ref pushes only. Product latest-version selection, release publication, main activation and all existing test gates/limits remain unchanged. New receipts must identify historical-checkpoint mode and the user decision; never describe174 as current stable.

Approved repair4 (2026-12-10): the user approved the short child-output design and immediate inline execution. Add only codex-rs/tui/src/pets/image_protocol.rs (71native paths total) to capture the two tmux child test outputs, retaining their exit checks and failure diagnostics. Preserve the strict collector, assertions, snapshots and all limits; use authenticated artifact16313031292/filtered-summary rejection as the approved existing RED. The user selected hosted validation only and option2 planning if this approach fails.

Approved target decision2026-12-11: the user accepted the recommendation to finish frozen0.174.0 as a historical checkpoint while recording latest0.176.0,then prepare the0.176.0 port plan. A new private-only guard/approval may authorize bundle/evidence scopes only on the exact existing174source/npm/controller/native pins. Reject later/older stable observations, changed target/packages, missing approval/metadata and all release/publication/source-preparation/ref-push scopes. Preserve the previous175guard/approval and old receipts; product latest-selection/release policies,tests,snapshots,resource/CI deadlines,main/signing/flags/global-install boundaries remain unchanged. New receipts must record this176-specific user decision. This does not approve176implementation before its plan/design review.


Completion (2026-12-11): Task 11F source, real bundle, exact archive and final whole-change review are complete on controller 2df453dc0cd06bd0b182ffbd65572ec1cd1b9d70/native b70850b7b7f713f85dea4c856979c666f32802b5. Actual unsigned archive: 165959424 bytes, SHA256 12f55317cd6e1c4156615f3f68406a7af977a9da6e611c7c39c241e1d57ab711; evidence run 48652308363/artifact 16462210041. All eight suites passed. Two Important private admission findings were fixed with observed 57-case RED/GREEN and 121 passing complete private executions; frozen product source is unchanged, no Minor findings are deferred, and all six declined judgments have explicit rulings. Live stable is 0.176.0; retain 0.174 as an accepted historical fallback and proceed only to the separately reviewed 0.176 design. Main, signing, publication, flags and global enrollment remain unchanged and separately gated.
