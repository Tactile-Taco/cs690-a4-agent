# 02-loop — Part 3, the ReAct loop

Pasted as sent:

> Parts 0-2 are done and committed in work/: .env with the Bifrost key (model
> opencode-go/deepseek-v4.1-flash, $0.15 in / $0.60 out per Mtok), check-setup green, and
> commit 87ad77b "part 1-2: tools and policy" with agent/tools.py and agent/policy.py
> written. So we are at Part 3, the ReAct loop.
>
> Read agent/core.py first, then the marked moves in OpenAIProvider in agent/provider.py
> (that is the provider I use). Then write build_system_prompt and run_agent in
> agent/loop.py exactly per the comment above run_agent, plain Python, no framework and no
> SDK loop helper. Keep the stuck check after the for loop over tool calls, not inside it.
>
> When done run: source .venv/bin/activate && pytest tests/test_loop.py -q and paste the
> full output. Do not touch anything else yet, and do not commit.

Pasted as sent (review and commit):

> I read every branch of run_agent myself. One I would have written differently: the
> no-tool-call finish accepts an empty turn.text and stops "done" with nothing to show; I
> would have made an empty final text its own error stop so the trace always has a sentence
> to cite. It is a small thing, so leave the code as it is.
>
> Two more things I checked and agree with: denial writes a tool event with gate "deny" and
> is_error true, and a rejection's reason goes back in the tool result text. Good.
>
> Now commit C2 with message `part 3: react loop`, but first show me `git status --short`
> so I can see only agent/loop.py changed, and then `git log --oneline -3` after the
> commit. Paste both.
