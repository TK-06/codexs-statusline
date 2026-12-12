# Codexs 0.177.3 compatibility port and sidebar design

Date: 2026-12-12
Approval basis: the user approved the carried next-port design, asked to continue, requested their own editor repository link and explicitly selected current stable 0.177.3. Retain the established fork/metric contracts, 71 native owners, hosted-only verification and separate activation gates. This records the updated immutable target and sidebar-specific obligations before execution; no broader controller or installation authority is inferred.

## Intent and approaches

Bring the existing Codexs footer and editor integration onto official Codex 0.177.3 while preserving its metrics, customization, caller-directory behavior and updater safeguards. Keep the verified 0.174.0 archive as an unsigned historical fallback. This stage prepares and validates a compatible candidate; production activation and laptop enrollment follow separately.

The selected approach carries the existing native fork forward. This preserves the complete command and metric contract and follows the user's earlier architecture choice. It reuses the tested controller, formatter and Windows launchers, while requiring new native acceptance.

The alternative is an adapter for Codex's official MCP status-line provider. Official 0.177.3 still selects a saved MCP provider and manages its reader. Replacing our command integration would require a separate equivalence experiment covering metrics, payloads and lifecycle. The user previously chose the fork to preserve metrics; this port does not reopen that decision.

This stage adds no metrics, payload schema, multiline footer, editor redesign or additional formatter source change. It makes no dependency changes beyond adopting the official 0.177.3 graph. Main integration, signing, release publication, recurring enablement, global installation, PATH/profile/config changes and local native execution remain outside this scope.

## Immutable inputs and fallback

| Input | Identity |
| --- | --- |
| Official target | 0.177.3 / rust-v0.177.3; published 2026-12-11T23:26:08Z |
| Annotated tag object | 2fa942ab837a7506bdaba759072956717f496a9d |
| Official source | 58a34cdec07973026e933ce8ee6d436df11d22b9 |
| Workspace version / Rust | 0.177.3 / 1.99.1 |
| Reviewed controller base | 2df453dc0cd06bd0b182ffbd65572ec1cd1b9d70 |
| Accepted native 0.174 | b70850b7b7f713f85dea4c856979c666f32802b5 |
| Main observed | 9b67ddf24c9c8642ceca2f263d4a3f23c14b8798 |
| Formatter | d564eb31520b7715f10939869ec77db19726f887 / 2.2.32 |
| Product | 1.0.0 |

Official npm main integrity:
sha512-BsV11FZ+jcJCSurNPJjNBellFaer9zdc9V4U5JWDnxWuwxIyk7BiC3oVY8GSk4qF0Byewn3qf55TEDUqb98LPw==

Official npm win32-x64 helper integrity:
sha512-g/Z110M+NO7JN0xbQlGmR5WnTWIDSmzReURfSeJ6T7SW96DLQfvYF4GWL8Bh6asHrnAIlUYHugz44W9AFswIfg==

These inputs came from the [official release](https://github.com/openai/codex/releases/tag/rust-v0.177.3), exact Git objects and official registry metadata through the existing selectUpstream owner. Revalidate stable, raw tag type/object, independently peeled source, both npm identities and main before preparation and immediately before every acceptance transition. A changed target, same-source retag, annotated-to-lightweight replacement, package change, moved main or failed lookup stops the affected transition. Never silently retarget or invent a historical observation.

The accepted 0.174 archive is 165959424 bytes, SHA256 12f55317cd6e1c4156615f3f68406a7af977a9da6e611c7c39c241e1d57ab711. Its [exact-evidence run](https://github.com/TK-06/codexs/actions/runs/48652308363) produced artifact 16462210041 on the controller/native identities above. All eight suites and the actual archive bytes passed. Preserve its bytes, branches, original receipts and final review, as well as the cached 0.173 fallback. Expired source artifacts cannot support fresh acceptance; no 0.174 receipt certifies 0.177.3.

## Compatibility findings

The official 0.174-to-0.177.3 diff changes 2670 paths, including 52 of the 71 overlay paths. A read-only alternate-index check of the 70 non-lock paths found 54 textual passes and these 16 patch-application failures:

```text
codex-rs/cli/src/main.rs
codex-rs/tui/src/app/agent_center/rows.rs
codex-rs/tui/src/app/event_dispatch.rs
codex-rs/tui/src/app/owned_transcript_follow_tests.rs
codex-rs/tui/src/app/owned_transcript_input_tests.rs
codex-rs/tui/src/app/tests.rs
codex-rs/tui/src/app/tests/background_exit_tests.rs
codex-rs/tui/src/app/tests/session_lifecycle_requests.rs
codex-rs/tui/src/app/thread_routing.rs
codex-rs/tui/src/app/turn_tips_tests.rs
codex-rs/tui/src/bottom_pane/chat_composer.rs
codex-rs/tui/src/bottom_pane/command_popup.rs
codex-rs/tui/src/chatwidget.rs
codex-rs/tui/src/chatwidget/status_surfaces.rs
codex-rs/tui/src/chatwidget/statusline_reader.rs
codex-rs/tui/src/custom_terminal.rs
```

These are applicability findings, not observed semantic test failures. Audit all 52 intersections, including cleanly applied hunks, against both upstream changes and the reviewed fork delta. Reconcile the 16 owners deliberately. The unattended updater retains its OVERLAY_CONFLICT hard stop; this work adds no automatic conflict repair.

Official 0.177.3 declares 180 workspace packages and 1342 external source-bearing Cargo.lock blocks. The existing in-memory workspace-only refresh preserves those external blocks byte for byte and is idempotent. Exclude Cargo.lock from patch application and refresh only declared workspace versions to 0.177.3. Do not transplant the older lockfile, run a general dependency update or replace the official external graph.

## Native responsibilities

- CLI: retain upstream argument/feature expansion, root/subcommand override precedence, cloud/exec behavior, removed-command semantics and arg0 helper routing. Carry the strict hidden codexs-smoke route with its bounded runner, formatter, cleanup, synthetic inputs and helper-alias protection. Account for the new terminal-resume credential: stripping must happen before helpers or threads start.
- App and routing: preserve 0.177.3's consolidated thread state, ThreadViews/current-view access, parked-thread recovery, permission reconciliation and interrupt-failure events. Attach command refresh/reset/cancel/width updates to the displayed widget. Do not transplant old App fields or delete upstream events to obtain compilation.
- Status reader: retain focus-gated provider reads and the last footer in captured panes. Preserve command precedence and saved MCP selection; removing the command restores upstream provider behavior. Verify per-thread tokens, clocks and compaction state across replay, side chats and parent selection.
- Footer and terminal: preserve composer/command-popup behavior and independent physical-backend sizing. Command output stays on one row with truthful remaining width. Built-in/MCP wrapping and independent warning rows follow upstream. Retain narrow-width, Unicode, ANSI, capture and side-pane navigation assertions.
- Fixtures: adapt types, explicit session fields, factories and scoped version/time/clipboard inputs to 0.177.3. Preserve every carried command assertion/function and the official 0.177.3 expected snapshots. Keep heap construction in the heavy sidebar test and captured tmux child output. Never reintroduce stack overflow or nested harness summaries.

A new behavioral gap requires a synthetic regression, observed failure and minimal correction. Expected snapshots, assertions and ignores cannot be weakened to obtain GREEN. Ordinary member names, borrow/layout details and conflict formatting are builder choices within these contracts. A required owner outside the File Map needs its exact expansion reviewed before editing; new upstream owners may be inspected read-only.

## Metrics and user behavior

Preserve model, reasoning, context window, input/output/cached tokens, thread totals, cache-hit ratio, rate limits and resets, speed, session clock and compaction data. Missing data remains missing. Speed tokens and active elapsed time cover the same interval; late/reset speed baselines do not reset unrelated totals. Preserve editor customization, unknown settings, extra saved lines and Codex save isolation from Claude hooks.

Keep the short footer launcher, explicit child executable paths, argument/environment forwarding, percent/space-safe PowerShell companions and owned process cleanup. Calling codexs starts in the caller's directory unless the user overrides cwd. Codex's permissions still govern access outside that directory; the wrapper introduces no cwd fence or approval-mode change.

## Sidebar compatibility obligations

The user specifically requested preserving the new docked task/sidebar interface. In the actual 0.177.3 source, ThreadViews::select calls ChatWidget::leave_focus; constructor.rs park_view marks a retained view as parked and clears its official statusline reader. selected_statusline_provider separately refuses reads when view_focused is false. side_pane.rs measures a retained footer against its own FooterLayout status bounds, and the command-center renderer owns grouping/search/navigation. Preserve all of those upstream owners and their expected snapshots.

The carried command scheduler has no focused-view fence. Source inspection identifies a required integration change, not an observed runtime failure: parking must cancel its owned active work/timer and reject queued pre-park output, while retaining the last accepted captured line. Refocusing may restart only from the current widget/thread payload and measured pane width. It must wait for owned cleanup before replacement work, preserve per-thread token/speed/clock/compaction baselines, and leave command-disabled built-in/MCP behavior unchanged.

Add three synthetic native regressions in the mapped integration-test file: status_line_command_park_cancels_and_keeps_captured_line, status_line_command_park_rejects_queued_output_and_tick, and status_line_command_refocus_uses_current_thread_and_width. Use the real park_view/focus transitions with the existing injected scheduler/cleanup channels. Retain and adapt the existing captured-single-row resize and command-disabled upstream-wrapping tests to the actual retained status_line_content interface. Exercise narrow/expanded pane bounds, focused/unfocused rendering and stale callbacks. Existing official command-center grouping, search, input and navigation tests also remain in the unfiltered full gate.

These new behavior regressions must run and fail on hosted Rust before their production correction unless the user explicitly approves a test-ordering exception. Default execution uses one feature-only RED candidate, then the minimum correction and a fresh final source acceptance on new C/N identities. A failed compile/import/resource guard is not the intended behavioral RED. No local native execution or snapshot acceptance is permitted.

## Controller and reproducible provenance

Start an isolated automation/update-controller-0.177.3 branch from the reviewed 0.174 controller, preserving its ancestry from unchanged main and all 45 controller file bytes except generated overlay.json/overlay.patch. Retain the 0.174 branch. Rust remains 1.99.1, so no workflow, toolchain, parser, installer or runtime-policy edit is proposed. Any required controller edit needs its concrete owner and reason reviewed first.

Use an owned official 0.177.3 checkout. Apply the audited non-lock overlay, resolve mapped owners and refresh workspace versions. Create a private seed P with direct parent 58a34cdec07973026e933ce8ee6d436df11d22b9. Generate the raw binary/full-index patch and sorted actual path list.

Create metadata preparation checkpoint B. Unchanged prepareCandidate/verifyCandidate generates native N on automation/upstream/0.177.3-<Bprefix>; final controller C pins N. Independently prepare a proof-only native under C and require the same tree, raw patch, lock invariants and correct provenance. B, C, N and the proof-only candidate have distinct roles; never substitute one into another's receipts. Freeze all 45 controller hashes before acceptance.

Current-target validation uses ordinary live-stable selection plus a tested private pre-POST check of the exact annotated tag type/object and independently peeled source. Record the raw tag in observations. Existing private 0.174 historical exceptions remain proof tools for that checkpoint; none grants current-port source or release authority. Create receipts only after fresh target/source/packages/main/retention admission. Reconcile uncertain POST responses through exact GETs, never another POST.

## Verification and acceptance

Rust runs only on hosted runners with --release --locked, one Cargo job, LTO off, debug 0, TUI optimization 1, serial full/baseline tests, INSTA_UPDATE=no and existing resource guards. Keep full/baseline at 240 minutes, other native jobs at 180, quick at 30, formatter at 20, bundle at 30 and evidence at 10. Keep acceptance at 300 and outer orchestration at 330 minutes. Test/process/resource/CI limits do not change. Do not run local Cargo, rustfmt or the native executable.

Existing regressions are the contract. Text conflict resolution and fixture/type adaptation are not semantic RED evidence. New behavioral fixes require an actual failing assertion first; any hosted RED ordering exception must be approved concretely. A known textual conflict does not justify a redundant RED-only native build.

Run the complete 15-file local Node gate and unchanged archive/coordinator/enrollment/installer suites in the normal user context. Require positive per-suite discovery and zero failed, cancelled, skipped or todo results. Preserve execution policy. Audit exact scope, assertions, synthetic fixtures, external lock blocks, raw patch, ancestry and independent regeneration.

Dispatch feature, cleanup (unfiltered full/config/build) and formatter/quick requests in parallel on final C/N identities. Require their original exact-source receipts. All 154 carried feature test identities must also pass in the unfiltered full suite; actual 0.177.3 discovery may increase. Do not force historical passing counts. Only previously approved Windows/manual ignore identities are preauthorized; compare the actual 0.177.3 roster with upstream source and execution. New ignores need exact-target baseline evidence and review.

If baseline comparison is needed, a diagnostic baseline may refresh only the official 180 workspace lock versions to 0.177.3 while preserving all 1342 external blocks. This baseline is never a feature candidate or release. Preserve expected snapshots and failure output.

Use unchanged collectPreBundleEvidence on the six original source references. Then run real extracted Windows bundle/update/recovery/privacy/width/cleanup acceptance using those artifacts. Recheck at least three hours of retention before reuse. Append the actual bundle reference/distribution without replacing original source references. Hash actual archive bytes and require identical canonical hosted/local evidence, manifest and archive records, with all eight suite bindings.

Finally dispatch one fresh whole-change reviewer; fix and verify material findings and adjudicate every declined judgment before calling 0.177.3 accepted. The user watches CI completion; inspect initial resolver admission once and provide exact links. Any product commit change requires acceptance tied to the new exact identities.

## Exact File Map

The 45 controller paths below are preservation/verification inputs. Only overlay.json and overlay.patch may change in this port:

```text
.gitattributes
.github/workflows/codexs-release.yml
.github/workflows/codexs-statusline.yml
.github/workflows/codexs-upstream.yml
AGENTS.md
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
```

Native adaptation authority is exactly these 71 paths. Descriptor paths are the actual changed subset, not permission to edit any other owner:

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

Formatter link scope, already authorized and implemented as Task 11G0, is src/tui/App.tsx, src/tui/components/MainMenu.tsx and src/tui/__tests__/App.test.ts; the resulting formatter pin above is distinct from the accepted 0.174 archive formatter. Codex menu/confirmation/failure fallback point to TK-06/codexs-statusline, and ordinary Claude mode retains its upstream URL. Actual App37/37, lint and build pass. Full Windows Bun after resolving its real executable has3189 passed/19 existing skips/one unchanged symlink EPERM failure; hosted pinned formatter acceptance remains required.

Documentation scope covers this design, its implementation plan after approval, the existing master docs/superpowers/plans/2026-10-31-codexs-automatic-updates.md and a brief completion note in the existing 0.174 design. Private task11-port1773-* planning/port/proof files and owned checkouts remain in the master's existing ignored workspace. Preserve unrelated user files. Never commit real captures, home data, session IDs, personal fixture paths, pending snapshots or secret material.

## Delivery, decisions and later gates

After approval, the implementation plan covers admission/isolation, mapped port and lock audit, reproducible freeze/local gates, exact-source hosted acceptance, real bundle/archive acceptance and final review/handoff. Keep the selected inline executing-plans method and one final whole-change reviewer.

Builder choices proposed here: preserve the reviewed controller and formatter, edit only overlay metadata on the controller, use the current 71-path native scope, validate actual target discovery rather than force old counts, and retain every existing resource/deadline policy. Any new owner or substantive policy change returns for concrete review.

Completion produces an unsigned current-version candidate and a concrete activation proposal. Task 11 Steps 5-6 still require separately approved exact main integration, Ed25519 trust and fingerprint, signing/public-key provisioning, first signed manual-initial publication and recurring enable flags. Task 12 remains global enrollment, real caller-directory/editor/footer observations and a second unattended signed adoption.

Read-only readiness found both enable flags and signing/public-key configuration absent. Nothing in this design claims that automatic publication or global enrollment is enabled.


Builder check (2026-12-12): fresh-context /root/builder_check_1773_design reported "nothing important left". Existing architecture and target were approved by the user; implementation continues inline through the master Task11G. Standard hosted behavioral RED remains required before the new focus correction.


## Reviewed repair scope, 2026-12-12

After the interim audit, the user explicitly requested the necessary patches. The concrete smoke-startup repair additionally owns codex-rs/arg0/src/lib.rs, reviewed before editing in task11-port1773-r3-smoke-scope-review.md. The repair File Map is the existing71native paths plus that sole owner (72allowed paths); the test-only RED scaffold still has71actual changed paths until the native correction is implemented. Controller changes additionally own the existing .github/workflows/codexs-statusline.yml and codexs/release/workflow.test.cjs for the actual process-boundary isolation fixture, plus the two generated overlay metadata owners. All remain in the existing45-file controller inventory. No other owner, dependency, lock graph, snapshot, ignore, limit, runtime permissions or activation gate changes.

The isolated entry must reuse the exact existing credential purge/Linux hardening and controlled-stack runtime, avoid dotenv and alias setup, preserve ordinary helper routing including Linux descriptor recognition before --, preserve SMOKE_RUNTIME for setup errors and propagate typed smoke failures. Stronger tests must distinguish real dock focus from parked views, synchronous stale callback fencing and nonzero metric baselines. The complete native correction remains gated on actual hosted behavioral RED. CI149 was only formatting failure with native jobs skipped, so it supplies no such exception. The previous71path/52intersection observations and all old receipts remain historical facts; future manifests must bind their actual repair path set.
