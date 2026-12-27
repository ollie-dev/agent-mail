VERDICT: PASS

## Findings
- [follow-up] src/setup.rs:`install_plugin`: the plugin step is silent while `marketplace add` and `plugin install` run (a GitHub fetch can take several seconds), so the wizard looks hung. A later job could print one short "Installing the agent-mail plugin..." line before the first `claude` command.
- [follow-up] src/setup.rs:`pin_marketplace`: the `repo` and `ref` field names in `marketplace list --json` are still unconfirmed against a real GitHub-source entry (the builder says so too). If they differ, the pin check never matches and `add` runs every time, which is safe but wasteful. The opt-in real-`claude` test should confirm the names.
- [follow-up] src/setup.rs:`plugin_later`: the invalid-JSON and unwritable-file fallbacks do not print the "run later" message, as the spec allows. Print it there too through the same code path.

## Checked
- Read: `spec.md`, the full `git diff main...factory/037-claude-code-plugin` for `src/setup.rs`, `src/machine.rs` and `CLAUDE.md`, and `build.md`. I skimmed the test diff stats only.
- Ran: `cargo test --test setup --test machine` in the worktree: 80 and 24 passed, 0 failed. These cover the flows in the spec: happy path, no `claude`, failing steps, the final-check plugin line, the git-risk fallback and the two-destination run.
- Ran: `claude plugin marketplace add --help`, `claude plugin marketplace --help` and `claude plugin install --help`. `--scope user`, the `<repo>#<ref>` source and `plugin install <id> --scope local` exist as the wizard uses them. This matches the commands the message prints.
- Read the "run later" text: `To add the agent-mail plugin, run these in <folder>:` followed by two copy-paste commands. It shows no `claude` output and never reveals the token. Failure keeps exit code 0 and `plugin: not installed` is a warning.
