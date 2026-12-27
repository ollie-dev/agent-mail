# Setup wizard: Claude Code destination installs the plugin

## Goal
After `agent-mail setup` writes the Agent Token into a Claude Code project's `.claude/settings.local.json`, the wizard also installs the agent-mail Claude Code plugin for that project. The plugin is pinned to the running binary's release, so the skill and the MCP server match the binary. If no `claude` is found, or a `claude` command fails, the token stays written. The wizard then prints the two plugin commands to run later, and the final check shows "plugin: not installed" as a warning, not a failure. (Ticket `.scratch/setup-wizard/issues/04-claude-code-plugin.md`, feature spec `.scratch/setup-wizard/spec.md`, user stories 43–46 and 60, Further Notes Q5b.)

## Context
- Stack: Rust, one binary crate `agent-mail` (ADR-0001). Test: `cargo test`. Lint: `cargo clippy -- -D warnings` and `cargo fmt --check`.
- `src/setup.rs` is the main change:
  - After `Wizard::claude_code` has written the file, it runs the plugin step for that destination: the `claude` lookup, the marketplace pin and the local-scope install.
  - `Wizard::final_check` gains one plugin line per written Claude Code destination.
  - The git-risk fallback prints the two plugin commands.
  - New prompt and message texts are exported as `pub const`, as the module does today, so tests use the constants. Suggested names:
    - `PLUGIN_INSTALLED` = `"plugin: installed"`
    - `PLUGIN_NOT_INSTALLED` = `"plugin: not installed"`
    - `MARKETPLACE_REPO` = `"ollie-dev/agent-mail"`
    - `PLUGIN_ID` = `"agent-mail@agent-mail"`
    - `PLUGIN_LATER`, the first line of the "run these later" message
    - a `pub fn marketplace_source() -> String` that returns `format!("{MARKETPLACE_REPO}#v{}", env!("CARGO_PKG_VERSION"))`, for example `ollie-dev/agent-mail#v0.1.0` at today's version.
- `src/machine.rs`:
  - The wizard uses `Machine::claude_dirs()` and `Machine::run` as they are.
  - `PlatformMachine`'s macOS list of usual folders gains npm's global bin (see AC1).
  - `ScriptedMachine` already answers `claude` from its script and records each call. Its `claude_dirs()` is `[<root>/path-bin, <root>/home/.local/bin]`.
  - The wizard tries only candidate files that exist, so no `claude` command is recorded unless a test creates a `claude` file in one of those folders. Existing 036 tests keep passing without new replies because they create no such file. They now see the "run these later" message and the `PLUGIN_NOT_INSTALLED` line, and their assertions on exact message lists may need updating.
- Commands. `<claude>` is the absolute path of the `claude` the lookup found, and `<v>` is `env!("CARGO_PKG_VERSION")`. Each is run without a shell through `Machine::run`. Every command runs in the destination's project folder, and the lookup runs in the folder of the first Claude Code destination:
  1. lookup: `<candidate> --version`
  2. `<claude> plugin marketplace list --json`
  3. `<claude> plugin marketplace add --scope user ollie-dev/agent-mail#v<v>` (skipped when already pinned)
  4. `<claude> plugin install agent-mail@agent-mail --scope local`
  5. final check: `<claude> plugin list --json`
- The lookup and the marketplace step (2–3) run at most once per wizard run. The install (4) runs once for each Claude Code destination that was written. The plugin check (5) runs once for each written Claude Code destination in the final check, when a working `claude` was found.
- `tests/setup.rs` gets the new tests, using the existing helpers (`setup_on`, `claude`, `claude_default`, `project`, `settings`, `git_repo`, `git`, `assert_token_once`, `assert_token_never_shown`, `next_claude`). Add a helper `claude_cmd(program: &Path, args: &[&str], dir: &Path) -> RecordedCommand` next to `git`, and a helper that creates an empty `claude{EXE_SUFFIX}` file in a given folder. `tests/machine.rs` gets the npm folder test.
- `CLAUDE.md`: update the `src/setup.rs` and `tests/setup.rs` descriptions to name the plugin step: the `claude` lookup, the marketplace pin, the local-scope install and the plugin line of the final check. `tests/release.rs` reads this file.
- Glossary terms: Agent App, Agent Token, Mandate, destination (one place the wizard writes a token).

## Acceptance criteria
These are carried over from the ticket in the same order, with concrete inputs and outputs added. Unless a criterion says otherwise, every test runs this setup:
- the Mandate step is the existing `script(...)` Gmail flow against the fake IMAP server, with an empty `InMemoryStore`;
- the human picks `A Claude Code project` and accepts the default folder `<root>/project`, which is outside any git repository, so no `git` command runs;
- the human then answers No to "Connect it somewhere else too?".

"The happy script" is these `ScriptedMachine` replies, in order:
- `Reply::exit(0, "2.1.0 (Claude Code)", "")` for `--version`
- `Reply::exit(0, "[]", "")` for `marketplace list`
- `Reply::exit(0, "", "")` for `marketplace add`
- `Reply::exit(0, "", "")` for `plugin install`
- `Reply::exit(0, r#"[{"id":"agent-mail@agent-mail","scope":"local","enabled":true}]"#, "")` for `plugin list`

1. AC1: `claude` is looked up on PATH, then in the usual install places (macOS: `~/.local/bin/claude`, `~/.claude/local/claude`, `/opt/homebrew/bin/claude`, `/usr/local/bin/claude`, npm's global bin; Windows: `%USERPROFILE%\.local\bin\claude.exe`, `%APPDATA%\npm\claude.cmd`). The first that runs `claude --version` is used (tests for the order).
   - The candidates come from the folders of `Machine::claude_dirs()`, in order. In each folder the file names tried are `claude` on Unix, and `claude.exe` then `claude.cmd` on Windows. A candidate is tried only when it exists as a file. It "runs" when `--version` exits with code 0. A non-zero exit or `NotStarted` moves on to the next candidate.
   - (a) Create `claude` in both `<root>/path-bin` and `<root>/home/.local/bin`, with the happy script. The first recorded command is `<root>/path-bin/claude --version`. Every later `claude` command uses `<root>/path-bin/claude` as its program, and the second folder is never run.
   - (b) Same files, with first reply `Reply::exit(1, "", "")`, then the happy script. The recorded commands begin with `path-bin/claude --version`, then `home/.local/bin/claude --version`. Every later command uses `<root>/home/.local/bin/claude`. A first reply of `Reply::not_started()` gives the same result.
   - (c) Only `<root>/home/.local/bin/claude` exists: no command names `path-bin`, and the first recorded command is `home/.local/bin/claude --version`.
   - (d) Windows only (`cfg(windows)`): only `<root>/path-bin/claude.cmd` exists, and it is used. When both `claude.exe` and `claude.cmd` exist in that folder, `claude.exe` is tried first.
   - (e) npm's global bin, macOS: `PlatformMachine::claude_dirs()` ends with `<home>/.local/bin`, `<home>/.claude/local`, `/opt/homebrew/bin`, `/usr/local/bin`. When `<home>/.npmrc` sets an absolute `prefix`, `<prefix>/bin` follows them. npm's default prefixes, `/opt/homebrew` and `/usr/local`, are already in the list. npm is never run.
     - A pure helper, for example `machine::npm_prefix_bin(npmrc: &str) -> Option<PathBuf>`, is unit-tested:
       - `"prefix=/Users/u/.npm-global\n"` gives `/Users/u/.npm-global/bin`;
       - `"; c\nprefix = /opt/npm\n"` gives `/opt/npm/bin`;
       - a relative value, a `~/` value, a missing `prefix` or an empty text gives `None`.
     - The existing `ac2_claude_dirs_end_with_the_usual_folders` test in `tests/machine.rs` expects the npm folder last when the real `~/.npmrc` gives one.
2. AC2: the marketplace is added at user scope as `ollie-dev/agent-mail#v<binary version>`. When it is already registered at that pin, the add is skipped.
   - (a) With the happy script, the recorded commands are exactly these, all with dir `<root>/project`:
     - `[claude --version]`
     - `[claude plugin marketplace list --json]`
     - `[claude plugin marketplace add --scope user ollie-dev/agent-mail#v<CARGO_PKG_VERSION>]`
     - `[claude plugin install agent-mail@agent-mail --scope local]`
     - `[claude plugin list --json]`

     The pin is computed in the test from `env!("CARGO_PKG_VERSION")`.
   - (b) "Already registered at that pin" means that `marketplace list --json` gives a JSON array holding an object with `"name":"agent-mail"`, `"repo":"ollie-dev/agent-mail"` and `"ref":"v<version>"`. With that reply, for example `[{"name":"agent-mail","source":"github","repo":"ollie-dev/agent-mail","ref":"v<version>"}]`, no `marketplace add` is recorded. The next command is `plugin install`.
   - (c) An entry named `agent-mail` with `"ref":"v0.0.1"`, with no `ref`, or with a different `repo` is not the pin: the add runs.
   - (d) A `marketplace list` stdout that is not a JSON array, for example `Configured marketplaces:`, counts as "not registered": the add runs.
3. AC3: the plugin is installed with `claude plugin install agent-mail@agent-mail --scope local`, run in the project folder.
   - (a) With the happy script and the folder answer `<root>/other`, an existing folder, the install command's dir is `<root>/other`, not the machine's current folder.
   - (b) Two destinations in one run: project, then "somewhere else too?" Yes, then `<root>/other`, then No. The replies are the happy script plus one more install reply and one more plugin-list reply. The recorded commands are, in this order:
     - `--version`
     - `marketplace list`
     - `marketplace add`
     - install in `<root>/project`
     - install in `<root>/other`
     - plugin list in `<root>/project`
     - plugin list in `<root>/other`

     The lookup and the marketplace step run once.
4. AC4: the marketplace is never removed, because removing uninstalls its plugins everywhere.
   - In every test of this job, no recorded `claude` command has `remove` or `rm` among its args. A shared assertion helper is called at the end of each plugin test.
   - (a) Re-pin case: `marketplace list` gives the `agent-mail` entry at `"ref":"v0.0.1"`. The commands are list, `add --scope user ollie-dev/agent-mail#v<version>`, then install, with no remove in between.
5. AC5: when no `claude` is found or a `claude` command fails, the token stays written, and the wizard prints the two commands to run later. The final check shows "plugin: not installed" as a warning, not a failure.
   - The "run later" message is one `Message` entry. Its first line is `PLUGIN_LATER` naming the folder, for example `To add the agent-mail plugin, run these in <folder>:`. The two lines after it are exactly:
     - `claude plugin marketplace add --scope user ollie-dev/agent-mail#v<version>`
     - `claude plugin install agent-mail@agent-mail --scope local`

     `<folder>` is shown with `Path::display` and `escape_controls`. The message shows no `claude` stdout or stderr.
   - (a) No `claude` file in any `claude_dirs` folder: `machine.commands()` is empty. The file holds the new token, and `written_token` opens the new Mandate. The message appears once. The final-check lines include `PLUGIN_NOT_INSTALLED` once. The last message is `next_claude(<root>/project)`. Exit code is 0, and `assert_token_never_shown` holds: no `Reveal`, and the token is in no entry and no output.
   - (b) Every candidate's `--version` fails (one candidate, `Reply::exit(1, ...)`): the same as (a), with only that one command recorded.
   - (c) A `claude` command fails at each later step in turn:
     - `marketplace list` exits 1, or `NotStarted`: no add and no install are recorded;
     - `marketplace add` exits 1: no install is recorded;
     - `install` exits 1.

     In each case the "run later" message is shown once, the file still holds the new token, and exit code is 0 with no reveal. The final check still runs `plugin list --json`. Its reply `[]` gives `PLUGIN_NOT_INSTALLED`.
   - (d) The failure message names no token, and a `claude` stderr of `boom-placeholder` appears in no entry.
6. AC6: the final check runs `claude plugin list` and confirms `agent-mail@agent-mail` is enabled.
   - The check runs `<claude> plugin list --json` in the project folder. It passes when stdout is a JSON array holding an object with `"id":"agent-mail@agent-mail"` and `"enabled":true`. Then the line is `PLUGIN_INSTALLED`, otherwise `PLUGIN_NOT_INSTALLED`.
   - There is one plugin line per written Claude Code destination, in destination order. The plugin lines come after the `whoami --text` lines and before the next-step lines.
   - (a) With the happy script: one `PLUGIN_INSTALLED` line, no `PLUGIN_NOT_INSTALLED` line, and the last message is `next_claude(<root>/project)`.
   - (b) Each of these `plugin list` replies gives `PLUGIN_NOT_INSTALLED` with exit code 0, no reveal and no "Final check failed" message:
     - `[{"id":"agent-mail@agent-mail","enabled":false}]`
     - `[{"id":"other@agent-mail","enabled":true}]`
     - `not json`
     - `Reply::exit(1, "", "")`
     - `Reply::not_started()`
   - (c) A "I'll configure it myself" destination gets no plugin line and runs no `claude` command.
7. AC7: the git-risk stop of ticket 03 also skips the plugin step and prints the two commands with the snippet.
   - Set-up: `git_repo`, a `claude` file in `<root>/path-bin`, and the single reply `Reply::exit(1, "", "")` for `check-ignore`.
   - The recorded commands are exactly `[git(&CHECK_IGNORE, project)]`, with no `claude` command.
   - The transcript shows, in this order: the "not ignored by git" warning, the reveal with both snippets, and then the "run later" message of AC5 naming `<root>/project`. `assert_token_once` holds.
   - The final-check lines contain no plugin line, and the last message is `NEXT_CONFIGURE_MYSELF`.
   - When the token was already revealed earlier in the run, the order is `SHOWN_ABOVE`, then the "run later" message.
8. AC8: tests assert the exact commands the test `Machine` recorded. Each test in AC1–AC7 compares `machine.commands()` with a full expected `Vec<RecordedCommand>` (program path, args, dir) using `assert_eq!`, not a subset check. At the end of each test, `machine.remaining()` is 0.
9. AC9: `cargo test`, `cargo clippy -- -D warnings` and `cargo fmt --check` pass. This includes every existing test in `tests/setup.rs`, `tests/machine.rs` and `tests/release.rs`, with the 036 tests updated only where they list exact messages.

## Out of scope
- Re-pinning on upgrade as part of the install and upgrade steps (tickets 07 and 09). This job adds the pin, or adds it again when the registered pin differs (AC4a). It does not look for marketplace registrations from earlier runs outside a Claude Code destination.
- The opt-in test against a real `claude` and two published tags, and the Q5b fallback (a `release` branch with `claude plugin marketplace update agent-mail`).
- Printing the plugin commands on "I'll configure it myself" when it is chosen directly, and in 036's invalid-JSON or unwritable-file fallbacks (see Notes).
- Claude Desktop (ticket 05), connecting an existing Mandate (06), the install steps (07, 09), the Windows elevated child (08) and the README and skill changes (10). On the Broker route, `setup` still refuses as it does today.
- Changing the plugin manifests, `plugin/.mcp.json`, the Claude Code sandbox's allowed domains, or any repository file of the project.
- A timeout for `claude` commands.

## Notes for reviewers
- Security:
  - The wizard now runs a `claude` found on PATH or in the usual folders. `claude_dirs` already drops relative PATH entries, so a `claude` planted in the project folder cannot be picked through `.`. The project folder is only the working folder and is never passed as an argument. Every argument is a constant or the version from `CARGO_PKG_VERSION`.
  - On Windows a `claude.cmd` runs through `cmd.exe` with Rust's batch-file argument escaping. That is safe here only because the arguments are fixed. Keep it that way.
  - Child processes inherit the environment, including any `AGENT_MAIL_TOKEN` in the human's shell. `Machine::run` has no way to remove a variable. Consider adding one, or accept it, since `claude` is the human's own tool.
  - `claude` output is untrusted. It is parsed only as JSON for `name`, `repo`, `ref`, `id` and `enabled`, and never shown.
  - No token reaches any `claude` command. The plugin's `.mcp.json` passes `${AGENT_MAIL_TOKEN:-}` from the settings file the wizard already wrote.
  - `marketplace add` fetches the pinned tag from GitHub. Pinning to the binary's release tag is the supply-chain control.
- Conflict to note, not a change:
  - User story 62 lists "a `claude` error" among the failures that reveal the token.
  - Ticket 04 says the token stays written and only the two commands are printed.
  - The spec follows the ticket: the token is already in the project's settings file, so it is not lost, and revealing it would put a secret on screen for no reason. AC5 asserts no reveal.
- Unconfirmed facts for the builder to check with a real `claude` (2.1.x was checked here):
  - The `marketplace list --json` entry shape for a GitHub source: `repo` and `ref` were assumed, because only a directory source (`name`, `source`, `path`, `installLocation`) could be observed. If the real field names differ, adapt the matcher and the AC2b fixture to them and record that in the job.
  - Whether `marketplace add` of an already-registered name at a new ref replaces it or exits non-zero. A non-zero exit lands in AC5c, which is safe.
  - `plugin list --json` gives `id` and `enabled`, which was confirmed.
- Suggestion, not an AC: 036's invalid-JSON and unwritable-file fallbacks could print the same "run later" message after the reveal, through one code path with the git-risk fallback.
- A `claude` command can block, for example `marketplace add` waiting on a git credential prompt. stdin is closed, and there is no timeout (out of scope).
- UX:
  - The operator is a human in their own terminal. The flow is the 036 flow. After the file is written, the plugin step runs silently on success. On failure there is one message with two copy-paste commands for the project folder.
  - The final check adds "plugin: installed" or "plugin: not installed" for each Claude Code destination, and then the next step "Restart Claude Code in <folder>, then ask it to list your mailboxes."
  - A missing or broken `claude` never changes the exit code and never reveals the token.
  - Message wording beyond the quoted ticket texts is a suggestion. Keep each line short.
- UI: terminal output only, through the `Terminal` port. There is one new multi-line message (the two commands) and one new final-check line per Claude Code destination. No new prompts, and no pages.
