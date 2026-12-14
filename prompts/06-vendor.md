# 06-vendor — Part 7, Antigravity CLI: MCP tools, reviewer and fixer

Pasted as sent (registration and terminal check):

> Write `.agents/mcp_config.json` exactly in the handout's agy form, with absolute paths...
> Also run `python -m agent fresh terminal` first, then `agy mcp list` and `agy mcp add
> --help`, and paste all of it. If `agy mcp list` does not show a4-tools from that file,
> tell me what registration mechanism agy actually offers for a workspace.

Pasted as sent (the terminal prompt, given to agy):

> Use the a4-tools MCP server: call its run_tests tool, then its read_file tool on
> discounts.py, and tell me why the failing test fails. Do not change any files.

Pasted as sent (the reviewer prompt, given to agy):

> Use the reviewer subagent to review runs/runB/workspace/discounts.py against
> runs/runB/workspace/spec.md.

Pasted as sent (the fixer task, given to agy):

> Make the tests pass in runs/vendor/workspace.

Pasted as sent (workspace note for the fixer):

> The a4-tools registration points at runs/terminal/workspace, so any MCP read or edit it
> does sees that copy, not runs/vendor. The judge only looks at runs/vendor/workspace, so an
> edit made through the MCP server would be invisible. If it tries to edit through MCP, tell
> me before approving and we will decide; shell edits and reads in runs/vendor/workspace are
> the ones that count.
