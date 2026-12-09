# Codexs 0.174.0 child-test output capture design

Date: 2026-12-10
Status: Approved 2026-12-10. The user selected option 1, approved this written design and requested immediate implementation; option 2 remains the fallback.

## Intent and observed failure

Finish the approved 0.174.0 historical checkpoint using hosted validation only, then plan 0.175.0. Source CI runs 48324545349, 48324591438 and 48324638655 succeeded, but the unchanged public evidence collector rejects the full-suite artifact with EVIDENCE_OUTCOME.

The upstream test pets::image_protocol::tests::auto_protocol_requires_virtual_placements_inside_tmux launches its own test executable twice using Command.status(). Inherited output inserts two filtered child summaries into the otherwise unfiltered full log. The primary library passed 6581 tests; other primary targets passed 10, with seven approved ignores overall. The wrapper counted two additional child passes. Authenticated artifact 16313031292 proves this failure; its SHA256 is c269025a6bd817125aed9fec2937c255fa5a635377555a1fb4587f2b8ae4ecdc. This is an output-ownership problem, not a failed tmux assertion.

## Approaches

1. Capture the child output in the owning test (selected, recommended). Follow the existing theme-picker test pattern: Command.output(), assert the child exit status, and include captured stdout/stderr in failure diagnostics. This is a small test-only change, but requires new native source acceptance.
2. Teach the evidence collector to validate nested test runs. This might permit artifact reuse after a separately reviewed provenance exception, but adds parsing and trust complexity. The user selected this as the fallback if option 1 fails; it is not part of this implementation.

If fresh validation fails, first establish whether this repair failed or a separate problem occurred. A persistent child-summary/evidence incompatibility returns to option 2 planning. Do not silently weaken the collector or reinterpret another failure as permission to bypass it.

## Behavior and constraints

Preserve both independent TMUX and TMUX_PANE cases, the child-recursion guard, removal of the other tmux variable, the exact selected test identity, and the existing RequiresVirtualPlacement assertion. Both child processes must still succeed. Successful child output stays captured; a failing child must report its variable name, exit status, stdout and stderr through the parent assertion. A process-spawn failure remains a failure.

Production image detection and terminal behavior stay unchanged. The tmux detection path returns before terminal probing, so capturing the child's output does not alter the decision under test. Preserve expected snapshots, all existing assertions, approved ignores, process limits, resource guards, CI caps and strict source/receipt bindings. No dependency, formatter, evidence-parser, installation, signing, PATH or activation change is included.

## Exact scope

Approval adds only codex-rs/tui/src/pets/image_protocol.rs to the existing native adaptation map, increasing its authority from 70 to 71 paths. Only the named test changes in that file. Existing controller overlay.json/overlay.patch may be regenerated through the approved preparation process; no new controller implementation owner is added.

Documentation scope is this design, its matching implementation plan, and progress/approval entries in docs/superpowers/plans/2026-10-31-codexs-automatic-updates.md and docs/superpowers/specs/2026-12-08-codexs-0-174-port-design.md. Private proof helpers stay in the existing ignored workspace. Preserve unrelated user files.

## Verification and completion

Use the already observed authenticated collector rejection as the failing behavior before the repair; approval accepts that evidence instead of another RED-only Rust run. Inspect the small diff and regenerate/freeze the candidate with the 71-path allowlist, unchanged external lockfile dependencies, carried assertions and formatter pin.

Run required local controller checks without local Cargo, rustfmt or native execution. Publish new exact controller/native identities and run fresh hosted feature, full/config/build and formatter/quick gates. Keep --release --locked, one Cargo job, LTO off, debug=0, TUI optimization 1, serial full tests and INSTA_UPDATE=no.

Acceptance requires the tmux test still passing, no leaked filtered child summaries, the unchanged collector accepting the original new artifacts, and wrapper totals matching primary test summaries. With unchanged discovery, the expected primary total is 6591 passed plus seven ignored; child assertions still run but no longer inflate the parent log.

Only after source acceptance continue real extracted bundle acceptance, exact archive evidence and final review under the existing plan. Retain historical-checkpoint/source/package guards and the user's hosted-only choice. Do not claim release readiness from green CI alone, reuse old-source receipts, or automatically activate/install anything.

## Builder discretion

Use ordinary Rust formatting and the established output-capture pattern. Choose no new helper abstraction or production refactor. Keep the selected inline execution method; a fresh whole-change reviewer remains at the existing final gate.
