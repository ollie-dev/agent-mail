## 2026-12-27

(Written by the orchestrator. The human answered "ja" to its recommendation to rework this job to close F61.)

Close F61 now: `claude` and `git` must not inherit `AGENT_MAIL_TOKEN` from the shell.

- Remove `AGENT_MAIL_TOKEN` from the child's environment in `PlatformMachine::run`, for every program it runs. The rest of the environment stays as it is.
- Add a test that fails without the fix: a real child process started through `PlatformMachine::run` does not see the variable although the parent has it set. Use a placeholder value, never a real token.
- Say in the `Machine::run` doc comment that the token variable is removed, and update `CLAUDE.md` if its description of `machine.rs` or `tests/machine.rs` needs it.

Out of scope, these stay follow-ups: `NoDefaultCurrentDirectoryInExePath`, filtering the child's `PATH`, tag protection or a SHA pin, the opt-in real-`claude` test, and the UX/UI follow-ups in `decision.md`.
