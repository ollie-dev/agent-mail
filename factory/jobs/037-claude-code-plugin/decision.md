APPROVE
All four round-2 reviews pass, F61 is closed as the human asked (child processes no longer get AGENT_MAIL_TOKEN, with a test), and every criterion has a test; the Windows-only one still needs its first CI run.

## Acceptance criteria
I ran these in the worktree at 463a485 (clean tree): `cargo test` gave 667 passed, 0 failed, 6 ignored. `cargo clippy -- -D warnings` and `cargo fmt --check` were clean.
- AC1: pass on macOS (`pl_ac1a_first_claude_on_the_search_path_is_used`, `pl_ac1b_a_failing_candidate_moves_on_to_the_next`, `pl_ac1c_missing_candidates_are_not_run`, `ac1e_npm_prefix_bin_reads_an_absolute_prefix`, `ac1e_npm_prefix_bin_refuses_anything_else`, `ac2_claude_dirs_end_with_the_usual_folders`). AC1d has a test, `pl_ac1d_windows_tries_claude_exe_then_claude_cmd`, but it is `cfg(windows)` and has not been compiled or run yet.
- AC2: pass (`pl_ac2a_marketplace_is_added_at_user_scope_pinned_to_the_version`, `pl_ac2b_already_pinned_skips_the_add`, `pl_ac2c_another_pin_no_ref_or_another_repo_is_not_the_pin`, `pl_ac2d_list_output_that_is_not_a_json_array_counts_as_not_registered`)
- AC3: pass (`pl_ac3a_install_runs_in_the_chosen_project_folder`, `pl_ac3b_two_projects_look_up_and_pin_once_install_twice`)
- AC4: pass (`pl_ac4a_a_different_pin_is_added_again_never_removed`, and `assert_never_removes` in every `pl_*` test)
- AC5: pass (`pl_ac5a_no_claude_keeps_the_token_and_prints_the_commands`, `pl_ac5b_every_candidate_failing_counts_as_no_claude`, `pl_ac5c_a_failing_claude_step_prints_the_commands`, `pl_ac5d_the_failure_message_names_no_token_and_no_claude_output`)
- AC6: pass (`pl_ac6a_final_check_shows_plugin_installed_after_whoami`, `pl_ac6b_plugin_missing_or_disabled_is_a_warning_only`, `pl_ac6c_configure_myself_gets_no_plugin_line_and_runs_no_claude`)
- AC7: pass (`pl_ac7_git_risk_skips_the_plugin_step_and_prints_the_commands`, `pl_ac7_git_risk_after_a_reveal_points_above_then_prints_the_commands`)
- AC8: pass (`assert_commands` compares the full command list and checks that no reply is left, in every `pl_*` test)
- AC9: pass (the full test, clippy and fmt runs above)
- Human feedback, F61: pass (`run_removes_the_token_variable_and_keeps_the_rest`, through a real child process). The builder and the security reviewer each saw it fail with the `env_remove` line taken out; I did not repeat that.

The diff stays in scope: `src/setup.rs`, `src/machine.rs`, `tests/setup.rs`, `tests/machine.rs` and `CLAUDE.md`. It adds no dependency. No review in either round has a `[fix-now]` finding, so there was no nit pass to check. The branch merges into `main` without conflicts.

## For the human
Nothing needs a decision before the merge. The points that made round 1 escalate now stand like this:
- **Token in the child environment:** fixed. `PlatformMachine::run` removes `AGENT_MAIL_TOKEN` for every program it starts, and it is the only place in `src/` that starts one.
- **Pin to a git tag:** this is what the feature spec asks for. `human-notes.md` keeps tag protection as a follow-up. A SHA pin is not possible, because the feature spec records that Claude Code accepts only branch and tag names. A tag ruleset on `v*` is a repository setting you can add at any time, ideally before the next release.
- **Child `PATH` and the Windows current folder:** `human-notes.md` keeps these as follow-ups.
- **Real `claude` behaviour:** still unconfirmed for a marketplace from GitHub, and kept as a follow-up.

After the merge, watch the first Windows CI run. It is the first build of the `claude.exe`/`claude.cmd` lookup and `pl_ac1d`, and the first Windows run of the new environment test.

This job closes F61 in `follow-ups.md`. It also meets the condition in F62: every argument passed to `claude` is a constant or the binary's version.

## Follow-ups
- security · src/machine.rs:94 (`PlatformMachine::run`): `claude` runs in the chosen project folder with the raw `PATH`. On Windows, a `claude.cmd` npm shim can pick up a `node.exe` or `node.cmd` planted in an untrusted project; on macOS, a relative `PATH` entry such as `.` allows the same → set `NoDefaultCurrentDirectoryInExePath=1` on Windows and pass the child only absolute `PATH` entries, with tests.
- security · src/setup.rs:91 (`marketplace_source`): the plugin pin is the git tag `v<version>`, which can be moved or recreated on GitHub → add a tag ruleset that protects `v*` in the repository. A SHA pin is not an option, because Claude Code accepts only branch and tag names.
- [pattern] security/ux · src/setup.rs (`pin_marketplace`, `marketplace_pinned`): no one has seen the `repo` and `ref` field names of a GitHub entry in `marketplace list --json`, or what `marketplace add` does when a marketplace named `agent-mail` already points to another source. If it exits 0 without replacing it, `plugin install` would use that other source. The same kind of finding (behaviour of an external tool assumed but never observed) is logged in 018 (F20), 026 (F46) and 029 (F54) → add the opt-in, ignored-by-default real-`claude` test for both cases. Rule to stop it recurring: every "unconfirmed fact" in a spec gets an opt-in test against the real tool, or a named manual check recorded before the merge.
- code/ux · src/setup.rs (`NotWritten::FallBack { plugin_later: None }`): the invalid-JSON and unwritable-file fallbacks print no plugin commands → send them through the same "run later" path as the git-risk fallback.
- ui · src/setup.rs (`final_check`, `plugin_line`): with two Claude Code projects, the `plugin:` lines name no folder, so a warning cannot be tied to its project → add the folder, for example `plugin: not installed (/path)`.
- ux · src/setup.rs (`install_plugin`): the wizard prints nothing while `marketplace add` and `plugin install` fetch from GitHub, so it can look hung → print one short "Installing the agent-mail plugin..." line before the first `claude` command.
