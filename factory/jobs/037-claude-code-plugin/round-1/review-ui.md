VERDICT: PASS

## Findings
- [follow-up] src/setup.rs (final_check, plugin_line): with two Claude Code projects the final check prints two identical `plugin: installed` or `plugin: not installed` lines with no project folder, so a warning cannot be tied to a project. The constants are fixed by the spec. A later job could add the folder, for example `plugin: not installed (/path)`.

## Checked
- Read: the full diff of `src/setup.rs` (the `PLUGIN_*` constants, `plugin_later`, `install_plugin`, `plugin_line`, the git-risk fallback and the final check) and the spec's goal, context and AC1/AC2. I did not read `tests/` or `build.md` in depth, since the change renders no new prompts.
- Rendered surfaces, judged from the code and not run: the "run these later" message and the `plugin:` line of the final check.
  - The "run these later" message is a header line ending in the escaped project folder, then two command lines. Each line is well under 80 columns apart from the folder path. It reads the same with colour off, and it is printed only when the plugin step did not succeed or git blocked the write.
  - The `plugin:` line is a short plain-text warning, not a failure. It sits with the `whoami --text` lines before the next steps.
  - The folder goes through `escape_controls`, and `claude` output is never shown, so no token or noise leaks.
- No `--help` or `-h` page and no error `message` is touched by this diff.
