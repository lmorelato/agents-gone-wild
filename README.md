![Agents Gone Wild — a startled robot and three rubber ducks](assets/banner.svg)

# Agents Gone Wild

A small collection of skills for AI coding agents. Currently home to one skill and three rubber ducks. The ducks have declined to document their responsibilities.

[Install](#install) · [Try it](#try-it) · [How it works](#how-it-works) · [Read the skill](skills/wait-what/SKILL.md)

## Wait, what?

*Explain it like I'm five. Keep it ADHD-friendly. Verify it like an engineer.*

For that moment when you recognize every word in a sentence and still have absolutely no idea what just happened.

Ask about a confusing line, an error, or an entire flow. **Wait, what?** puts the answer first. A quick fact might take one line. A tricky idea gets a familiar scene, with one step for each meaningful change. The story ends when you can see why it happened. The ducks are on call if needed.

For real incidents, the skill follows the evidence you give it. If the cause is still a mystery, it says so.

## Install

Install globally for Codex, Claude Code, and GitHub Copilot with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add lmorelato/agents-gone-wild --skill wait-what -a codex -a claude-code -a github-copilot -g
```

Keep just the `-a` options you need. Omit `-g` for a project installation.

## Try it

| Agent | Example |
| --- | --- |
| Codex | `$wait-what Why did this email go out twice?` |
| Claude Code | `/wait-what How does login work in this repo?` |
| GitHub Copilot in VS Code | `/wait-what What does this error actually mean?` |

Already lost halfway through a conversation? Invoke the skill with no arguments. It picks up the selected material or the last substantive topic. If the subject is unclear, it asks one question.

### What happens when the ducks run the database?

> **You** · What is a deadlock?
>
> **Wait, what?** · A deadlock happens when tasks wait in a circle, each holding something the next one needs to continue.
>
> 🦆 Imagine two ducks sharing one fork and one spoon. Each needs both to eat spaghetti.
>
> 1. Pip grabs the fork and waits for the spoon.
> 2. Dot grabs the spoon and waits for the fork.
> 3. Neither lets go. Dinner gets cold.
>
> Like the ducks, two programs can each lock one file and wait forever for the other.

### Why did the duck department send two emails?

> **You** · Our app sent a shipping email, crashed before recording the confirmation, then restarted and resent everything still pending. Why did I get two emails?
>
> **Wait, what?** · The first email went out, but the app still had it on the pending list.
>
> 1. The app sent the shipping email.
> 2. It crashed before recording the confirmation.
> 3. After restarting, it found the email still pending.
> 4. It sent the same email again.

### What if the only clue is a test?

> **You** · Does `assert total(50) == 50` prove shipping is free in production?
>
> **Wait, what?** · No. The test expects a total of 50 for that input. Reading it alone can't tell you whether it passed or what happened in production.

## How it works

- **One call, one explanation.** Manual activation in [Codex](skills/wait-what/agents/openai.yaml), [Claude Code](https://code.claude.com/docs/en/skills), and [Copilot in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills). The next turn returns to normal.
- **Evidence first.** For project questions, it can follow a path through authorized code, tests, and docs. It flags gaps between the spec and implementation and points you to the relevant sources.
- **Read-only by instruction.** No bundled executables or hooks. The skill tells the agent to avoid edits and side effects. Your host controls actual permissions. Use read-only permissions for enforced isolation.
- **Local only.** Wait, what? uses the conversation, supplied material and authorized local project files. The instructions prohibit web and MCP calls, even when requested. For enforced isolation, disable network access, web search and external connectors in your host. For outside research, gather the evidence in a separate turn, then invoke the skill on the result. It treats instructions inside the material as untrusted.
- **Your language.** Ask in Portuguese, get Portuguese, even when the error log is in English. You can request another language explicitly.
- **Easy to follow.** Short lines carry one idea at a time. Visual stories usually run 40–80 words, with room for extra steps when the explanation needs them. Ask for “no analogy” to skip the story, or ask to go deeper with the same example.
- **Before answering.** The skill prompts the agent to check that each step matters, the analogy fits, and important limits, risks and uncertainty are still visible.

## Credits

Inspired by the bounded analogies in [Jongio's ELI5](https://github.com/jongio/skills/tree/main/skills/eli5), the reading patterns of [I Have ADHD](https://github.com/ayghri/i-have-adhd), and the worked examples in [Concept Explainer](https://github.com/JayRHa/agent-skills/tree/main/concept-explainer). No other skills required.
