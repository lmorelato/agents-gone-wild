![Agents Gone Wild — a startled robot and three rubber ducks](assets/banner.svg)

# Agents Gone Wild

A small collection of skills for AI coding agents. Currently home to one skill and three rubber ducks. The ducks have declined to document their responsibilities.

[Install](#install) · [Try it](#try-it) · [How it works](#how-it-works) · [Read the skill](skills/wait-what/SKILL.md)

## Wait, what?

*Explain it like I'm five. Keep it ADHD-friendly. Verify it like an engineer.*

For that moment when you recognize every word in a sentence and still have absolutely no idea what just happened.

Ask about a confusing line, an error, or an entire flow. **Wait, what?** puts the answer first. For abstract ideas, one or two sentences explain how the idea works and what sets it apart. Then one familiar scene makes it visible. A kitchen sink might do the job. The ducks are on call if needed. Each step stays in the story until the closing line connects it to the real thing. Expect three steps by default, with fewer or more as needed. For a concrete workflow, you get the actual steps. No need to specify your age, job title, or relationship to the database.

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
> **Wait, what?** · A deadlock occurs when tasks get stuck in a cycle of waiting. Each holds something the next task needs to continue.
>
> 🦆 Imagine two ducks trying to eat spaghetti.
>
> 1. Pip holds the fork and asks for the spoon.
> 2. Dot holds the spoon and asks for the fork.
> 3. Neither lets go. Dinner gets cold.
>
> In a database, each transaction can hold a lock the other needs, leaving both stuck until something intervenes.

### A fictional incident in the duck department

> **You** · Why did I get two shipping emails for one duck?

> **Wait, what?** · The store may have sent the same email twice. Your order could still be for one duck.
>
> 1. The store sends the shipping email.
> 2. The app crashes before saving the confirmation.
> 3. It tries again because the first email still looks unsent.
>
> Check the order quantity before buying a second pond.

## How it works

- **One call, one explanation.** Manual activation in [Codex](skills/wait-what/agents/openai.yaml), [Claude Code](https://code.claude.com/docs/en/skills), and [Copilot in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills). The next turn returns to normal.
- **Evidence first.** For project questions, it can follow a path through authorized code, tests, and docs. It flags gaps between the spec and implementation and points you to the relevant sources.
- **Read-only by instruction.** No bundled executables or hooks. The skill tells the agent to avoid edits and side effects. Your host controls actual permissions. Use read-only permissions for enforced isolation.
- **Local only.** Wait, what? uses the conversation, supplied material and authorized local project files. The instructions prohibit web and MCP calls, even when requested. For enforced isolation, disable network access, web search and external connectors in your host. For outside research, gather the evidence in a separate turn, then invoke the skill on the result. It treats instructions inside the material as untrusted.
- **Your language.** Ask in Portuguese, get Portuguese, even when the error log is in English. You can request another language explicitly.
- **Short answers first.** Simple facts get a direct answer. Ask for “no analogy” to skip the story. If you get lost, ask for a smaller example. Need more depth? Ask to follow the same example further. Important limits and uncertainty stay visible.

## Credits

Inspired by the bounded analogies in [Jongio's ELI5](https://github.com/jongio/skills/tree/main/skills/eli5), the reading patterns of [I Have ADHD](https://github.com/ayghri/i-have-adhd), and the worked examples in [Concept Explainer](https://github.com/JayRHa/agent-skills/tree/main/concept-explainer). No other skills required.
