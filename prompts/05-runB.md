# 05-runB — Run B, MCP tools, Reflexion on

Pasted as sent (checkpoint 10):

> Run A is recorded: step 2 read the files, step 3's edit was rejected, step 4 redid it with
> the rule-2 comment, step 5 passed 4 of 4, step 6 stopped done, judge failed rule 4. Leave
> it alone; no re-record.
>
> Before Run B, run `python -m agent check-trace runA` and `python -m agent replay runA` and
> paste both results. Then checkpoint 10, runB — I approve this exact run, once:
>
> command: python -m agent run runB --tools mcp --judge
> model: opencode-go/deepseek-v4.1-flash
> tools: mcp (the a4-tools server), Reflexion on
> attempts: 2; limits 15 model calls and 150,000 tokens per attempt
>
> First confirm NOTES.md is still 0 bytes, since Reflexion appends the lesson there. Capture
> the console to evidence/console_runB.txt. At the first edit_file prompt, show me the step
> and diff and wait for my answer.

Pasted as sent (attempt 1, step 4, approved):

> Step 4 approved: y. The placement after the empty check is fine, rule 1 still holds.
>
> Run A checks are good: check-trace complete, replay matches 10 events.
>
> Continue runB. Attempt 1 will probably pass the visible tests and fail the judge on rule
> 4; let the lesson be written and attempt 2 start. Stop at attempt 2's first edit_file
> prompt with its step and diff — do not answer it.

Pasted as sent (attempt 2, step 3, approved):

> Step 3 approved: y. `today > last_day` is right — the last day still works, the next day
> raises.
>
> Let attempt 2 finish and the judge run. Then paste, in one block:
> 1. `python -m agent check-trace runB`
> 2. `python -m agent replay runB`
> 3. `python -m agent summary`
> 4. `cat NOTES.md`
>
> Do not commit yet.
