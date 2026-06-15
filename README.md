# Essay Editor Agent

This is a command-driven editorial workspace for AI-assisted essay editing.

Place essay drafts in `inputs/drafts/`.
Place style references in `inputs/style_references/`.
Place sources or source notes in `inputs/sources/`.
You may place the essay writing guide in `inputs/guide/`.

Run the process by giving named commands in chat, such as:

```text
COMMAND: INITIAL PASS
```

Codex must always read `AGENTS.md` before executing any command.

Original input files must never be modified. All outputs should be written to
`outputs/current/`. Replaced or superseded outputs should be moved or copied to
`outputs/archive/`.
