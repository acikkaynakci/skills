# Calling Codex

Written from the official documentation, not yet tried in a full installation.

- Run `codex exec` for each question. Check the flags with `codex exec --help` first; leave out what is not listed.
- Flags: `--sandbox read-only --skip-git-repo-check --ignore-user-config --json --output-schema <schema with reply and reaction> --output-last-message <temporary file>`. Next questions: `codex exec resume <session>`; open a new one when it is not found.
- Give the question through stdin, never on the command line: the text of `character.md`, then JSON with time, last messages, sender, question, quoted message. Use `spawn` without a shell.
- Turn web search on in the configuration. Turn the command tool off: even read-only it can read files of the computer. Find out how in the official Codex documentation; if it cannot be turned off, tell the user and stop.
- Run in an empty `workspace` folder with the saved ChatGPT sign-in. Remove `OPENAI_API_KEY` and `CODEX_API_KEY` from the environment, otherwise the API may be billed instead of the plan. Stop after 4 minutes.
