# Provenance Ledger

Write one entry per reviewable change or experiment, when the work is done. Use exactly
the schema in HANDOUT.md. Put the prompts you typed into AI tools in `prompts/` and name
the file in the entry's `prompts` field.

For a run, most of the entry comes straight from its trace: what the agent did and in
what order, the commands that checked it, and the result. You add what only you know:
how you reviewed it, what you rejected, and what is still uncertain.

## Worked example (not graded; leave it here and add your entries under "My entries")

This shows the level of detail expected. The commit SHAs, dates, steps and numbers are
made up, and so is the practice run.

```
## Entry 2
artifact:  agent/loop.py, run_agent, at commit 9c3a71e
tool:      Claude Code, model Claude Sonnet 5.5, 2026-11-01
prompts:   asked for the loop body from the comment above run_agent;
           prompts/loop-01.md
review:    read every line against the comment. It returned as soon as is_stuck was
           true, which skipped the tool results for the other calls in the same turn;
           moved the stuck check after the for loop as the comment says. Rejected its
           suggestion to import a framework's message classes; kept the dicts from
           core.py
checks:    pytest tests/test_loop.py: 9 passed
evidence:  HANDOUT Part 3; the comment above run_agent, steps 4 and 5
risk:      no test of mine has three tool calls in one turn

## Entry 4
artifact:  runs/try1, a practice run, agent code at commit 4b9e2d1
tool:      my agent (python -m agent run try1), anthropic claude-haiku-5-5, 2026-11-02
prompts:   the default task and BASE_SYSTEM in agent/loop.py; prompts/try1-task.md
review:    read every event in trace.jsonl. At attempt 1, steps 4 and 6, the model
           copied old_text with the read_file line numbers, and edit_file refused both
           times. At step 7 it made an edit that changed nothing the tests check, and
           at step 8 the stuck rule stopped it. I approved the step 7 edit without
           reading it closely
checks:    python -m agent check-trace try1: complete
evidence:  HANDOUT Part 1 (tool descriptions) and Part 2 (is_stuck)
risk:      one practice run; a better description may still not stop the copying
dataset:   fixture/ at commit 4b9e2d1, task "Make the tests pass."
result:    stopped stuck after 8 model calls, 14,880 input tokens, about $0.002;
           runs/try1/trace.jsonl
changed:   wrote "copy it without the line numbers" into the read_file and edit_file
           descriptions, and read every diff before approving
```

## My entries

## Entry 1
artifact:  work/.env (mode 600, gitignored), at commit 3c23dd9; no code changed.
           Provider openai through the Bifrost router, model opencode-go/deepseek-v4.1-flash,
           $0.15 per million input tokens and $0.60 per million output tokens
tool:      omp (agent), 2026-12-13
prompts:   prompts/00-setup.md
review:    I checked the six .env lines myself, saw the fixture/judge hash match, and
           confirmed the ping asked for the ping tool; I accepted the router's list prices
           as estimates.
checks:    python -m agent check-setup: All checks passed, exit 0; fixture/judge hash
           8aaab9373de615a5; .env resolves to provider openai, model
           opencode-go/deepseek-v4.1-flash; prices $0.15 in / $0.6 out per Mtok;
           tool calling works (ping, 294 in / 31 out)
evidence:  HANDOUT.md, Part 0
risk:      opencode-go is a subscription behind a Bifrost router, so the prices are that
           route's list prices: summary's cost is an estimate, not a bill. The virtual key
           expires 2026-12-15.

## Entry 2
artifact:  agent/tools.py and agent/policy.py, commit 87ad77b
tool:      omp (agent), DeepSeek V4.1 Flash (opencode-go through the Bifrost router), 2026-12-13
prompts:   prompts/01-tools-policy.md — the four schemas and descriptions from
           drafts/tools.md, and gate_for / budget_stop / is_stuck from the comments
review:    I read each tool description against drafts/tools.md and accepted the
           "exact text, appears once" wording for edit_file because it is the only thing
           the model sees. I checked the tests/ deny by hand for "tests", "tests/x.py",
           "./tests/x.py", "tests\x.py" and "src/../tests/x.py"; all normalise to tests/
           or start with it. I left GATES alone, so edit_file is the only ask, and kept
           the 20-second timeout and 200-line read cap the comments give.
checks:    pytest tests/test_tools.py: 16 passed; pytest tests/test_policy.py: 7 passed
evidence:  HANDOUT.md Parts 1-2; RUBRIC.md A1 (6) and A2 (4)
risk:      only the public cases ran; a path like "tests//x.py" or start=0 follows the
           comment but no test I read pins it.

## Entry 3
artifact:  agent/loop.py, build_system_prompt and run_agent, commit f9f6862
tool:      omp (agent), DeepSeek V4.1 Flash (opencode-go through the Bifrost router), 2026-12-13
prompts:   prompts/02-loop.md
review:    I read every branch of run_agent against the comment above it. I would have
           made an empty final text its own error stop and said so; we kept the code as
           written. I verified the budget check runs before the model call, a denial
           writes gate "deny" with is_error true, the preview-is-None path runs the tool
           unprompted so its teaching error reaches the model, and the stuck check sits
           after the for loop so every call in the turn still reports.
checks:    pytest tests/test_loop.py: 9 passed
evidence:  HANDOUT Part 3; RUBRIC A3
risk:      no test of two run_tests calls in one turn, so that ordering is reasoned, not
           tested.

## Entry 4
artifact:  agent/reflexion.py and server.py, commit dd6f7d3
tool:      omp (agent), DeepSeek V4.1 Flash (opencode-go through the Bifrost router), 2026-12-13
prompts:   prompts/03-reflexion-server.md
review:    I decided the lesson prompt stays as given, the cap stays 600 characters on one
           line, and "improved" means the judge passes later, not that visible tests
           change. I read judge, write_lesson and reflexion: NOTES re-read each attempt,
           "error" not retried, newline guard on the append. I read server.py: module-level
           mcp, tools registered in TOOLS order, main only under __main__. In the
           check-mcp tools/list I compared read_file's description with its docstring:
           the raw __doc__ keeps the indentation and inspect.getdoc() strips it.
checks:    pytest tests/test_reflexion.py: 5 passed; tests/test_server.py: 3 passed;
           pytest: 40 passed; python -m agent check-mcp: all checks passed
evidence:  HANDOUT Parts 4-5; RUBRIC A4, A5, B5
risk:      a lesson is a claim and nothing checks it; agy later read the server from its
           user registry, not .agents/mcp_config.json.

## Entry 5
artifact:  runs/runA, experiment, agent code at dd6f7d3
tool:      my agent (python -m agent run runA), opencode-go/deepseek-v4.1-flash, 2026-12-13
prompts:   prompts/04-runA.md — the default task, my reject reason at step 3, my approval
           at step 4
review:    I read all 10 trace events. At step 2 it read discounts.py, spec.md and
           tests/test_discounts.py; at step 3 I rejected the edit to demand a spec-rule
           comment; at step 4 I approved the rewrite; at step 5 the visible tests passed
           4 of 4; at step 6 it stopped done. I did not re-record the run.
checks:    python -m agent check-trace runA: complete, 10 events;
           python -m agent replay runA: matches its trace, 10 events
evidence:  RUBRIC B1, B2, B3
risk:      the run stopped on the visible suite and the judge failed rule 4; that failure
           is reported as it happened, and no code was changed afterwards.
dataset:   fixture/ at commit dd6f7d3, task "Make the tests pass."
result:    6 model calls, 8 tool calls, 10,725 input / 1,321 output tokens, $0.0024,
           judge 1: FAIL (rule 4); runs/runA/trace.jsonl
changed:   kept the failing run; the step 3 rejection and the judge failure feed REPORT
           sections 2 and 3, and neither was re-recorded for a nicer result.

## Entry 6
artifact:  runs/runB, experiment with MCP tools and Reflexion, agent code at dd6f7d3
tool:      my agent (python -m agent run runB --tools mcp --judge),
           opencode-go/deepseek-v4.1-flash, 2026-12-13
prompts:   prompts/05-runB.md
review:    I read all 18 events. Attempt 1: approved the case fix at step 4, visible 4 of
           4 at step 5, stopped done at step 6, judge FAIL rule 4. I read the lesson in
           NOTES.md. Attempt 2: read spec.md at step 2, added the expiry check at step 3,
           visible 4 of 4 at step 4, stopped done at step 5, judge 6 of 6 PASS. NOTES.md
           is left exactly as Run B wrote it.
checks:    check-trace runB: complete, 18 events; replay runB: matches, 18 events;
           summary row runB: mcp | reflexion | 12 calls | 13 tools | 19,362 / 1,566 |
           $0.0038 | 1 FAIL, 2 PASS
evidence:  RUBRIC B4, C4
risk:      one lesson only, and its "hidden requirement" wording is imprecise: rule 4 is
           in spec.md, not hidden.
dataset:   fixture/ at commit dd6f7d3, task "Make the tests pass.", tools from the
           a4-tools MCP server
result:    12 model calls, 13 tool calls, 19,362 input / 1,566 output tokens, $0.0038,
           judge 1: FAIL, 2: PASS; runs/runB/trace.jsonl
changed:   approved the case-only fix and let the lesson carry attempt 2 to the expiry
           check; kept the lesson as evidence rather than editing NOTES.md.

## Entry 7
artifact:  .agents/agents/fixer/agent.md, evidence/fixer.md, runs/vendor/judge.txt at
           commit e9f4f62
tool:      Antigravity CLI 1.5.30, model Gemini 4 Hydrogen (High), 2026-12-13
prompts:   prompts/06-vendor.md — MCP registration, "Make the tests pass in
           runs/vendor/workspace.", the reviewer prompt, and the terminal prompt
review:    I approved eight MCP calls one at a time after reading the inputs: list_files,
           run_tests, reads of discounts.py, spec.md and tests/test_discounts.py, the
           edit, a re-read and a re-run. The edit normalises with key = code.upper(),
           looks up CODES[key] and adds today > last_day. It left tests/ alone. The fixer
           read spec.md although its file never mentions it, and its thought block
           anticipated hidden expiry checks.
checks:    python -m agent judge vendor: visible 4 of 4, judge 6 of 6, only discounts.py
           differs; agy /mcp listed a4-tools with four tools
evidence:  RUBRIC B6, B7, C7, C9
risk:      agy ignores .agents/mcp_config.json and reads its user registry, so I had to
           point the registration at runs/vendor/workspace for the fixer and back
           afterwards; the file in the repo stays in the handout form.

## Entry 8
artifact:  evidence/terminal_mcp.md, evidence/review.md,
           .agents/agents/reviewer/agent.md
tool:      Antigravity CLI 1.5.30, model Gemini 4 Hydrogen (High), 2026-12-13
prompts:   prompts/06-vendor.md (same session; the terminal and reviewer prompts are
           quoted there)
review:    I approved run_tests (no inputs) and read_file {"path":"discounts.py"} after
           reading each. The answer blamed the un-normalised lookup at line 16, which the
           trace confirms. The reviewer reported all five rules followed plus four edge
           cases and edited nothing. I read its file: no tools line, so read-only is a
           request, not a lock.
checks:    /mcp: a4-tools with list_files, read_file, edit_file, run_tests;
           2 MCP calls in evidence/terminal_mcp.md; review saved verbatim
evidence:  RUBRIC C6, C7
risk:      agy has no per-agent tools list, so the reviewer's read-only rule cannot be
           enforced by the file.
