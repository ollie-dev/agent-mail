# Build: 037-claude-code-plugin

## Round 1
**Changed:**
- `src/setup.rs`: after a Claude Code destination is written, the plugin step runs: `find_claude` (existing `claude` files in `Machine::claude_dirs()`, `claude` on Unix, `claude.exe` then `claude.cmd` on Windows, first `--version` exit 0 wins), `pin_marketplace` (`marketplace list --json`, then `marketplace add --scope user ollie-dev/agent-mail#v<version>` unless already pinned), then `plugin install agent-mail@agent-mail --scope local` in the project folder. The lookup and pin are cached in `Wizard::claude` and run at most once per run. The install runs once per newly written project; writing the same project twice does not install twice. No `remove` is ever run.
- On failure (no `claude`, or any `claude` step fails) one `Message` is printed, `plugin_later(folder)`: `PLUGIN_LATER <folder>:` followed by the two commands. It shows no `claude` output, and there is no reveal and no exit-code change. The git-risk fallback (`NotWritten::FallBack { plugin_later: Some(folder) }`) prints the same message after the reveal or `SHOWN_ABOVE` and runs no `claude`. The invalid-JSON and unwritable-file fallbacks do not print it (out of scope).
- The final check adds one `PLUGIN_INSTALLED`/`PLUGIN_NOT_INSTALLED` line per written Claude Code project, after the whoami lines and before the next steps. It runs `claude plugin list --json` only when a working `claude` was found. New public items: `PLUGIN_INSTALLED`, `PLUGIN_NOT_INSTALLED`, `MARKETPLACE_REPO`, `MARKETPLACE_NAME`, `PLUGIN_ID`, `PLUGIN_LATER`, `marketplace_source()`, `plugin_later()`.
- `src/machine.rs`: the new `pub fn npm_prefix_bin(npmrc)` reads the last non-comment `prefix`, which must be absolute, and gives `<prefix>/bin`. The macOS `usual_claude_dirs` appends it from `<home>/.npmrc` when it is not already listed. npm is never run.
- Tests: there are 20 new `pl_ac*` tests in `tests/setup.rs`, using the helpers `claude_cmd`, `put_claude`/`put_file`, `assert_commands` (full `assert_eq!` on commands, `remaining() == 0`, and the no-remove check) and `assert_not_installed`. There are 2 new tests in `tests/machine.rs`, and the macOS `ac2_claude_dirs_end_with_the_usual_folders` now expects the npm folder last. The 036 test `cc_ac9a` was updated for the new plugin line (whoami is now at `n - 3`).
- `CLAUDE.md`: the descriptions of `src/setup.rs`, `machine.rs`, `tests/setup.rs` and `tests/machine.rs` now name the plugin step and `npm_prefix_bin`.
- Unconfirmed fact: I checked a real `claude` 2.1.347 here. `plugin list --json` gives `id`, `scope` and `enabled`, which matches the spec. `marketplace list --json` gave `[]` because no marketplace is registered on this machine, so the GitHub-source field names `repo` and `ref` remain the spec's assumption. I did not register a marketplace to check them, because that would change the user's Claude Code state. If the names differ, the pin is not recognised and `add` runs again, which AC2c/AC4a show is safe.

**Commits:** a8d90bd

**Tests:** `cargo test` gave 664 passed, 0 failed across all suites; `tests/setup.rs` gave `test result: ok. 80 passed; 0 failed`, and `tests/machine.rs` gave `test result: ok. 24 passed; 0 failed`. `cargo clippy -- -D warnings` and `cargo clippy --all-targets -- -D warnings` were clean, and `cargo fmt --check` was clean. The Windows target is not installed here, so the `cfg(windows)` test `pl_ac1d` was not compiled or run locally.

| AC | Test | Status |
|----|------|--------|
| AC1a | `pl_ac1a_first_claude_on_the_search_path_is_used` | pass |
| AC1b | `pl_ac1b_a_failing_candidate_moves_on_to_the_next` (exit 1 and `NotStarted`) | pass |
| AC1c | `pl_ac1c_missing_candidates_are_not_run` | pass |
| AC1d | `pl_ac1d_windows_tries_claude_exe_then_claude_cmd` (`cfg(windows)`) | not run here (Windows CI) |
| AC1e | `tests/machine.rs`: `ac1e_npm_prefix_bin_reads_an_absolute_prefix`, `ac1e_npm_prefix_bin_refuses_anything_else`, `ac2_claude_dirs_end_with_the_usual_folders` (macOS) | pass |
| AC2a | `pl_ac2a_marketplace_is_added_at_user_scope_pinned_to_the_version` | pass |
| AC2b | `pl_ac2b_already_pinned_skips_the_add` | pass |
| AC2c | `pl_ac2c_another_pin_no_ref_or_another_repo_is_not_the_pin` | pass |
| AC2d | `pl_ac2d_list_output_that_is_not_a_json_array_counts_as_not_registered` | pass |
| AC3a | `pl_ac3a_install_runs_in_the_chosen_project_folder` | pass |
| AC3b | `pl_ac3b_two_projects_look_up_and_pin_once_install_twice` | pass |
| AC4 / AC4a | `assert_never_removes` (inside `assert_commands`, in every `pl_*` test); `pl_ac4a_a_different_pin_is_added_again_never_removed` | pass |
| AC5a | `pl_ac5a_no_claude_keeps_the_token_and_prints_the_commands` | pass |
| AC5b | `pl_ac5b_every_candidate_failing_counts_as_no_claude` | pass |
| AC5c | `pl_ac5c_a_failing_claude_step_prints_the_commands` (list exit 1, list `NotStarted`, add exit 1, install exit 1) | pass |
| AC5d | `pl_ac5d_the_failure_message_names_no_token_and_no_claude_output` | pass |
| AC6a | `pl_ac6a_final_check_shows_plugin_installed_after_whoami` | pass |
| AC6b | `pl_ac6b_plugin_missing_or_disabled_is_a_warning_only` (5 replies) | pass |
| AC6c | `pl_ac6c_configure_myself_gets_no_plugin_line_and_runs_no_claude` | pass |
| AC7 | `pl_ac7_git_risk_skips_the_plugin_step_and_prints_the_commands`, `pl_ac7_git_risk_after_a_reveal_points_above_then_prints_the_commands` | pass |
| AC8 | every `pl_*` test calls `assert_commands` (full `assert_eq!` plus `remaining() == 0`) | pass |
| AC9 | full `cargo test`, clippy, fmt | pass |

**Review findings:** none, this is round 1.

## Round 2
**Changed:** (human feedback of 2026-12-27: close F61)
- `src/machine.rs`: `PlatformMachine::run` calls `env_remove(crate::TOKEN_VAR)`, so no program it runs (`claude`, `git`) gets `AGENT_MAIL_TOKEN` from the shell. The rest of the environment is inherited as before. The `Machine::run` doc comment says so.
- `tests/machine.rs`: `run_removes_the_token_variable_and_keeps_the_rest` starts the test binary with a placeholder in `AGENT_MAIL_TOKEN`. That process (`run_token_probe_parent`) asserts it has the variable, then starts a real child through `PlatformMachine::run` (`run_token_probe_child`), which reports whether it sees it. The child reports only when it inherited the probe variable, so the test also fails if the whole environment is cleared. The two probe tests do nothing in a normal run. No shell is used, so the same test is meant for macOS and Windows.
- Checked that the test catches the problem: with the `env_remove` line taken out, it failed with `child-sees-token=true`.
- `CLAUDE.md`: the `machine.rs` and `tests/machine.rs` descriptions name the removed variable.
- `ScriptedMachine` is unchanged: it starts no process, and the removal applies to every program, so there is nothing per command to record.
- Not touched, as asked: `NoDefaultCurrentDirectoryInExePath`, the child's `PATH`, tag protection or a SHA pin, the real-`claude` test, and the UX/UI follow-ups.

**Commits:** 463a485

**Tests:** `cargo test --locked` gave 667 passed, 0 failed, 6 ignored across all suites; `tests/machine.rs` gave `test result: ok. 27 passed; 0 failed`. `cargo clippy -- -D warnings`, `cargo clippy --all-targets -- -D warnings` and `cargo fmt --check` were clean. Nothing was compiled or run for Windows here.

| AC | Test | Status |
|----|------|--------|
| F61 (human feedback) | `tests/machine.rs`: `run_removes_the_token_variable_and_keeps_the_rest` | pass |
| AC1a-c, AC1e, AC2-AC8 | unchanged, the tests listed in Round 1 | pass |
| AC1d | `pl_ac1d_windows_tries_claude_exe_then_claude_cmd` (`cfg(windows)`) | not run here (Windows CI) |
| AC9 | full `cargo test`, clippy, fmt | pass |

**Review findings:** round 1 had no `[blocking]` or `[fix-now]` findings. The token part of the security follow-up on `PlatformMachine::run` (F61) is fixed; its `PATH` and Windows current-folder parts stay follow-ups.
