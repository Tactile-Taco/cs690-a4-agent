# 03-reflexion-server — Part 4 judge and Reflexion, Part 5 MCP server

Pasted as sent (Part 4):

> Part 4, checkpoint 6. My decisions: keep LESSON_PROMPT and LESSON_SYSTEM exactly as
> given, so the lesson stays two plain sentences; the lesson cap is the 600 characters in
> the comment and the lesson is one line; and "improved" means the judge passes on a later
> attempt, not that the visible tests change, because the judge is the only check of all
> five rules.
>
> I read judge/acceptance_test.py against fixture/tests/test_discounts.py myself: rule 4
> (last day and the day after) is only in the judge, and it also pins rule 2 for Welcome5
> and rule 5 for 999, which the visible suite never touches. Confirm that in one line for
> me.
>
> Now write judge, write_lesson and reflexion in agent/reflexion.py exactly per the comments
> above them. Read NOTES.md fresh at the start of every attempt, stop on a run_agent "error"
> without retrying, and stop on AIError from write_lesson. Then run: source
> .venv/bin/activate && pytest tests/test_reflexion.py -q and paste the full output. Do not
> commit yet.

Pasted as sent (Part 5):

> Reflexion reads right to me: notes re-read at each attempt, no retry on "error", the
> lesson appended with a newline guard, and the 600-character single line. 5 tests green.
>
> Part 5: write server.py. Keep it about 15 lines: `mcp = MCPServer("a4-tools")` at module
> level, `for fn in tools.TOOLS: mcp.add_tool(fn)`, and main() using argparse with one
> required `--workspace` option, then tools.use_workspace(args.workspace), then
> mcp.run(transport="stdio"). Nothing must start at import time.
>
> Then run these three, in this order, and paste all output verbatim:
> 1. pytest tests/test_server.py -q
> 2. pytest -q
> 3. python -m agent check-mcp
>
> In check-mcp's tools/list reply, tell me which description it shows for read_file, and
> whether it matches the docstring exactly. Do not commit yet.

Pasted as sent (commit):

> Then commit C3 with exactly `part 4-5: reflexion and mcp server`, including
> agent/reflexion.py, server.py, LEDGER.md and prompts/00-setup.md so the tree is clean, and
> paste `git status --short` and `git rev-parse HEAD`. That SHA freezes agent/*.py and
> server.py: from now on no edits there at all.
