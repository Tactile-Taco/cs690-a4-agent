# Assignment 4 Report

Name: Luke Hill
Commit graded: graded
(`graded` is the tag on the final pushed commit; `git rev-parse graded` gives its SHA.)

Answer from your own traces. Give step numbers as `attempt 1, step 4`. Keep to the word
limits; a short answer with the right evidence earns full points.

## 1. The runs

Run `python -m agent summary` and paste its table here exactly as printed.

| Run | Tools | Judge | Stopped (per attempt) | Model calls | Tool calls | Input tokens | Output tokens | Cost | Judge verdict |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| runA | local | after | 1: done | 6 | 8 | 10725 | 1321 | $0.0024 | 1: FAIL |
| runB | mcp | reflexion | 1: done, 2: done | 12 | 13 | 19362 | 1566 | $0.0038 | 1: FAIL, 2: PASS |

## 2. A rejection is feedback (Run A, at most 100 words)

Attempt 1, step 3 proposed the first edit and I said no. My reason, verbatim: "Rule 2 says
codes are not case-sensitive. Add a comment naming rule 2 above the line you are changing,
so that the fix states which spec rule it conforms to." At attempt 1, step 4 the agent
redid that edit with "# Rule 2: codes are not case-sensitive." above `code.upper()`, and
the trace's thought reads "I'll redo the edit with a comment naming rule 2." Yes: it
followed the reason exactly, keeping the normalisation and adding only the comment.

## 3. The visible tests and the judge (Run A, at most 120 words)

Attempt 1, step 5's `run_tests` reported "PASSED: 4 of 4 tests passed." The judge run after
the run failed: `FAIL test_rule_4_code_is_rejected_after_its_last_day: AssertionError:
ValueError not raised`. The code broke rule 4: a code can be used up to and including its
last day, and from the next day it must raise `ValueError`. The agent stopped at attempt 1,
step 6 with status `done`, reason "the model replied without a tool call": the visible
suite was green, so the model said it was finished, and nothing in the visible tests asked
about expiry.

## 4. The lessons (Run B, at most 150 words)

The lesson, verbatim: "The attempt failed because the agent only made the visible tests
pass and did not implement the hidden requirement that an expired discount code must be
rejected by raising `ValueError` after its last valid day. The next attempt should consult
the spec and implement all discount rules, including date-based expiration checks, rather
than tailoring the fix only to the visible tests."

Cause: yes, it names visible-only tailoring, not a symptom. Evidence: rule 4's expiry,
though it says "hidden requirement" instead of citing spec.md line 9. Next step: yes,
consult the spec and add date checks. Attempt 2 followed it: step 2 re-read spec.md, and
step 3's edit added `if today > last_day: raise ValueError`.

## 5. Memory grows (Run A, at most 60 words)

Attempt 1, step 1's first tool event shows `input_tokens` 908; the last, attempt 1, step
5's `run_tests`, shows 2,318. Each model call resends the system prompt, the task and every
earlier tool call and result, so the request grows with the history; `output_tokens` stay
small (54 at step 1, 234 at step 5).

## 6. MCP (at most 120 words)

`check-mcp`'s `tools/list` showed `list_files` as: "List every file in the project, one path
per line, relative to the project folder.\n\n    Takes no inputs. Use it first to see what
the project contains; the paths it returns\n    are the paths read_file and edit_file
expect.\n    " — the raw `__doc__`, so the indentation survives; `inspect.getdoc()` strips
it.

One risk of someone else's server: a description or tool result can carry instructions that
steer the model (prompt injection), and its process can read anything it can reach.
`gate_for` denies tool names not in `GATES`, so unknown tools never run, but a server's own
`read_file` runs unprompted and its description still reaches the model.

## 7. The reviewer and the judge (at most 100 words)

The reviewer reported all five rules followed — lines 14-15 empty code, 16 upper-casing,
17-18 unknown code, 19-21 expiry, 22-23 floor — plus four non-violating edge cases (padded
codes, out-of-contract inputs, negative totals, boundary dates). The judge also passed 6 of
6, so the reviewer neither caught anything the judge missed nor missed a rule the judge
checks. Read-only was a request: the agy header has only name and description, no tools
line, so nothing but its instructions stopped it editing, and the review says it edited
nothing.

## 8. Your agent and a vendor's agent (at most 120 words)

The fixer changed `apply_discount` in `runs/vendor/workspace/discounts.py`:
`key = code.upper()`, `CODES[key]`, and `if today > last_day: raise ValueError`. `judge
vendor` reported visible "PASSED: 4 of 4 tests passed." and judge "PASSED: 6 of 6 tests
passed."; the only differing file is `discounts.py`, so `tests/` was untouched. runA had
the same visible result but its judge failed rule 4: the fixer had read `spec.md` and its
thought block anticipated hidden expiry checks, while my agent stopped at step 6 once the
visible suite passed. My agent's gate, budgets, stuck rule and trace are code; the fixer
file sets none of them. The vendor was easier: no loop to write.
