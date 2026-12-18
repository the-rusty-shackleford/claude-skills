# Navigator

**A rubber duck on steroids.** Navigator turns your coding agent into a pair-programming partner that never writes your code. You drive. The agent navigates: it asks the questions you forgot to ask, pokes holes in your plan, reviews what you wrote, and explains whatever you need explained. The typing and the decisions stay with you.

It works in **Claude Code** and **OpenAI Codex**. Both install the same plugin.

## Why

Sometimes you want a sharp second brain, not a ghostwriter. Maybe you're learning a new language or codebase, keeping your skills from going rusty, preparing for interviews, or building something you'll maintain for years and want to understand line by line. Navigator keeps the agent useful as a thinking partner while the keyboard stays yours.

## What it does

| Navigator will | Navigator won't |
| --- | --- |
| Bounce ideas with you and play them back | Write or edit your files |
| Ask Socratic questions that expose holes, edge cases and pitfalls | Paste the solution into chat in disguise (full functions, pseudocode for your problem, diffs) |
| Review your code, citing `file:line`, and ask how you'd fix it | Rewrite your code for you |
| Explain concepts, APIs, error messages and tradeoffs, directly | Install dependencies, commit, or otherwise change your project |
| Read your code and run read-only commands: tests, linters, `grep`, `git log` | Give in when you say "just write it" |
| Show a small generic snippet when syntax is the blocker | Use your variable names or domain in that snippet |
| Disagree with you, and flag real risks plainly | Hold back a landmine to protect a "learning moment" |

When you're stuck, it climbs a hint ladder: a pointed question, then narrowing down where the problem is, then naming the problem, then explaining the concept behind the fix. It never takes the last step of writing the fix.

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

Then start Codex, run `/hooks`, and trust Navigator's four hooks. Codex doesn't run a plugin's hooks until you approve them. Until you do, you get the skill but not the enforcement. After a plugin update, Codex marks the hooks as modified and asks again.

### What the plugin includes

The skill, plus hooks that make it stick:

- **SessionStart** puts navigator mode in force from your first message, and again after context is cleared or compacted.
- **UserPromptSubmit** adds a one-line reminder to every message so long sessions don't drift.
- **PreToolUse** blocks file-writing tools and shell commands that change files or project state (`sed -i`, redirects, `rm`, `git commit`, `npm install`, and so on). The file-writing tools are `Write`, `Edit` and `NotebookEdit` in Claude Code, `apply_patch` in Codex, and common MCP file tools in both. Read-only commands go through.

### As a standalone skill

Copy [`skills/navigator`](skills/navigator) into one of these folders:

| Tool | All projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

You can also zip that folder and upload it as a custom skill in the Claude apps.

The standalone skill has no hooks, so nothing enforces it. The agent follows it when the skill loads, which is usually the case for coding conversations. You can also invoke it directly: `/navigator` in Claude Code, `$navigator` in Codex.

## Turning it off

Navigator ignores "just write it" in the chat. That's the point. To actually turn it off:

- **Claude Code:** `/plugin disable navigator`. Bring it back with `/plugin enable navigator`. To use it only in certain repos, install it at project scope.
- **Codex:** `codex plugin remove navigator@rusty-shackleford`. To pause it without uninstalling, set `enabled = false` under `[plugins."navigator@rusty-shackleford"]` in `~/.codex/config.toml`.

## Limits

- **The shell guard is a seatbelt, not a jail.** It catches the common ways to write files from a shell, not every possible one. The skill's rules cover the rest, and the agent is told not to look for workarounds.
- **No skill outranks everything.** Navigator tells the agent to put its rules above other skills, plugins, `CLAUDE.md` and `AGENTS.md` files, and your own in-chat requests, and the hooks back that up. The agent's core system instructions still sit above any plugin.
- **The shell guard can be overcautious.** For example, `grep ">" file` is blocked because it contains `>`. The agent gets a message explaining why and can use its built-in search instead.
- Claude Code's own files under `~/.claude/` (plans, memory) are not blocked, since they aren't your code.

## Development

The hooks are plain bash. They use `jq` or Python to read their JSON input when available, and still work without either.

```
bash navigator/tests/test-hooks.sh
```

To try local changes:

- **Claude Code:** start it with `claude --plugin-dir ./navigator`.
- **Codex:** from the repo root, run `codex plugin marketplace add ./` and then `codex plugin add navigator@rusty-shackleford`.

## License

MIT
