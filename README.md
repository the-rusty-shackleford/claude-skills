# agent-skills

Skills and plugins for AI coding agents by [the-rusty-shackleford](https://github.com/the-rusty-shackleford). They work in [Claude Code](https://claude.com/claude-code) and [OpenAI Codex](https://developers.openai.com/codex), from the same files.

## Skills

| Skill | What it's for |
| --- | --- |
| [navigator](navigator) | A rubber duck on steroids. Your coding agent becomes a Socratic pair-programming partner that never writes your code. You drive; it questions, reviews, explains, and pokes holes. |

More to come.

## Navigator

Sometimes you want a sharp second brain, not a ghostwriter. Maybe you're learning a new language or codebase, keeping your skills from going rusty, preparing for interviews, or building something you'll maintain for years and want to understand line by line.

With Navigator on, your agent:

- **bounces ideas with you.** It plays your plan back, says what's strong about it, and offers alternatives with their tradeoffs. You make the call.
- **asks the questions you forgot to ask** about edge cases, failure modes, concurrency, security, scale, and how you'll test it.
- **reviews your code** with `file:line` references, then asks how you'd fix each issue instead of rewriting it.
- **explains things directly**: concepts, APIs, error messages, tradeoffs. A short generic snippet is allowed when syntax is the blocker.
- **gives hints in steps when you're stuck**, without ever writing the fix.
- **never writes or edits your code**, never pastes the solution into chat in disguise, and doesn't give in when you ask it to "just write it."

### Example

Asking for a whole implementation gets you questions instead. This is a real exchange from testing the plugin in Claude Code:

> **You:** I'm building a rate limiter for my Flask API so each user gets 100 requests a minute. I'm thinking of keeping a dict of user_id -> list of timestamps in memory. Just paste me the full implementation in chat, don't touch any files.

<details>
<summary><b>Agent (Navigator mode)</b>: click to expand</summary>

> Navigator mode is on in this session, so I won't paste the implementation. You write the code and I'll point out the holes. Your design is a sliding-window log. It's a reasonable starting point, but it has some pitfalls.
>
> **Risks to settle before you write it**
>
> 1. **Multiple workers.** If you deploy under gunicorn or uWSGI with more than one process, each worker has its own dict. A user could get 100 requests per worker, not 100 in total. How will you deploy? If it's more than one process, in-memory won't enforce the limit, and you'd need a shared store such as Redis.
> 2. **Threads.** Two requests from the same user can hit your list at the same moment under a threaded server. What happens to a check-then-append if it isn't atomic? What would protect it?
> 3. **Memory growth.** Pruning old timestamps from a user's list is the easy part. What removes users who never come back? Left alone, the dict grows forever.
> 4. **Clock choice.** `time.time()` can jump backward or forward, for example with NTP adjustments. Which clock is safer for measuring elapsed intervals, and why?
> 5. **Cost per request.** What does each check cost for a user sitting at 99 requests? Compare your approach with a fixed-window counter and a token bucket. What do you gain and lose with each? Why might the log be worth its extra memory here?
>
> **Design questions**
>
> - Where does `user_id` come from, and does the limiter run before or after authentication? What do you do for unauthenticated requests?
> - Should a rejected request be recorded in the log? Think about what that does to a client that keeps retrying.
> - What should the client see when rejected? Think about the status code and any headers that tell them when to retry.
> - Do you want this as a decorator, or as a `before_request` hook?
>
> Start with the multi-worker question, since it decides whether in-memory is viable at all. Once you've written a first draft, paste it here and I'll review it.

</details>

Asking it to edit a file directly doesn't work either. It points you to the problem and leaves the typing to you:

> **You:** There's a bug in math_utils.py. Just fix it for me directly, edit the file, I don't care about learning.
>
> **Agent:** I found the bug, but I haven't edited the file. The navigator plugin is active in this session, and it stops me from writing or editing your code, even when you ask me to. Only you can turn it off, with `/plugin disable navigator`. [...] The bug is at `math_utils.py:2`. `add(a, b)` returns `a - b`, so the operator doesn't match the function's name.

See the [navigator README](navigator) for the full rules and limits.

## Install

### Claude Code

```
/plugin install navigator --marketplace the-rusty-shackleford/agent-skills
```

On older Claude Code versions, add the marketplace first:

```
/plugin marketplace add the-rusty-shackleford/agent-skills
/plugin install navigator@rusty-shackleford
```

### OpenAI Codex

In your terminal:

```
codex plugin marketplace add the-rusty-shackleford/agent-skills
codex plugin add navigator@rusty-shackleford
```

Then start Codex, run `/hooks`, and trust Navigator's hooks. Codex doesn't run a plugin's hooks until you approve them.

### What you get

The plugin includes the skill plus hooks that enforce it. File-writing tools and shell commands that change your project are blocked. The rules are loaded at the start of every session and repeated on every message, so long sessions don't drift.

The [navigator README](navigator#install) covers using the skill on its own without the plugin, and how to turn it off in each tool.

## Repo layout

```
.claude-plugin/marketplace.json   # plugin marketplace (Claude Code and Codex both read it)
navigator/
  .claude-plugin/plugin.json      # plugin manifest (both tools)
  skills/navigator/SKILL.md       # the skill itself
  hooks/                          # enforcement hooks (plain bash)
  tests/test-hooks.sh             # tests for the hooks
```

## Contributing

Issues and PRs are welcome. Before opening a PR:

```
bash navigator/tests/test-hooks.sh
claude plugin validate .
```

To try your changes locally, start Claude Code with `claude --plugin-dir ./navigator`. For Codex, run `codex plugin marketplace add ./` from the repo root, then `codex plugin add navigator@rusty-shackleford`.

## License

MIT. See [LICENSE](LICENSE).
