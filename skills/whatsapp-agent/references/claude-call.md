# Calling Claude Code

- Run `claude -p` for each question. Check the flags with `claude --help` first; leave out what is not listed.
- Flags: `--model sonnet --effort low --output-format json --json-schema <fields reply and reaction> --tools "WebSearch,WebFetch" --allowedTools "WebSearch,WebFetch" --permission-mode dontAsk --strict-mcp-config --disable-slash-commands --safe-mode --system-prompt-file character.md --system-prompt-snapshot off`.
- Next questions: `--resume <session>`; open a new one when it is not found. The answer is in `structured_output` of the JSON.
- `--safe-mode` keeps the user's personal settings out of the group. `--system-prompt-snapshot off` lets old sessions follow a changed character.
- Give the question through stdin as JSON (time, last messages, sender, question, quoted message), never on the command line. Use `spawn` without a shell. On Windows find the real `claude.exe` if `claude` does not start directly.
- Run in an empty `workspace` folder. Remove variables starting with `ANTHROPIC_` from the environment, otherwise the API may be billed instead of the plan. Stop after 4 minutes.
