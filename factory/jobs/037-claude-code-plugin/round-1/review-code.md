VERDICT: PASS

## Findings
- [follow-up] src/setup.rs (`FallBack { plugin_later: None }`): the invalid-JSON and unwritable-file fallbacks print no plugin commands. The spec lists this as out of scope. A later job could send them through the same "run later" path as the git-risk fallback.

## Checked
- Read: `git diff main...factory/037-claude-code-plugin` in full: `src/setup.rs` (constants, `plugin_later`, `Claude` state, `install_plugin`, `plugin_line`, `find_claude`, `pin_marketplace`, `marketplace_pinned`, `plugin_enabled`, `final_check`, `NotWritten::FallBack`), `src/machine.rs` (`npm_prefix_bin`, macOS `claude_dirs`), `CLAUDE.md`, `tests/machine.rs`, and the test list and helpers in `tests/setup.rs`.
- Ran: `cargo test`: all suites ok, 0 failed. `cargo clippy -- -D warnings`: clean. `cargo fmt --check`: clean.
- Criteria:
  - AC1: the `pl_ac1a`, `pl_ac1b`, `pl_ac1c` and `pl_ac1d` tests (1d is Windows only) cover the lookup order. The `ac1e_*` tests in `tests/machine.rs` cover `npm_prefix_bin`. `ac2_claude_dirs_end_with_the_usual_folders` covers the macOS list. All would fail without the change.
  - AC2: `pl_ac2a` to `pl_ac2d` cover the pin and the skipped add.
  - AC3: `pl_ac3a` and `pl_ac3b` cover the project folder and the single lookup and pin per run.
  - AC4: `pl_ac4a` covers the re-pin, and `assert_never_removes` checks that no command removes the marketplace.
  - AC5: `pl_ac5a` to `pl_ac5d` cover a missing `claude`, a failing `claude` and the message contents.
  - AC6: `pl_ac6a` to `pl_ac6c` cover the plugin line.
  - AC7: the two `pl_ac7_*` tests cover the git-risk path.
  - AC8: the tests compare the full recorded command lists, and the code matches that.
  - AC9: all three checks above pass.
