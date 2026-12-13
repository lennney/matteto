# Matteto · Matt Pocock Skills or pstack?

[Install](#install) · [Examples](examples.md) · [简体中文](README.zh-CN.md)

**Describe your task once.** Matteto checks your local copies of [Matt Pocock Skills](https://github.com/mattpocock/skills) and [Poteto’s pstack](https://github.com/cursor/plugins/tree/main/pstack). It recommends one skill, explains when the other pack would fit better, and stops. You decide what runs.

## Two skills called `teach`

You’re new to a codebase. You want someone to trace a cache miss before your next meeting. In Codex, you type `$teach`.

[Matt’s version](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) treats the directory as a classroom. It keeps lessons and progress so you can pick up where you left off. [Poteto’s version](https://github.com/backnotprop/pstack/blob/main/skills/teach/SKILL.md) explains how the code works and why it was built that way.

The name alone can’t tell you which one your project will load. For a quick walkthrough, **a third skill might be a better fit.**

```text
$matteto Walk me through a cache miss in this repo. Just explain it here. No files.
```

> **Try `$how` from pstack.** You want the path of one request. In this setup, `$teach` belongs to Matt and saves learning materials. Pick that one if you want to come back for another lesson.
>
> Suggested next message
>
> `$how Trace one cache miss from lookup to response. Explain it in chat without creating files.`

Send that prompt only if you want the walkthrough. On Pi, the suggested prompt would start with `/skill:how`. In Claude Code, it might start with `/pstack:how` if that’s how your plugin exposes it.

<a id="install-in-codex"></a>

## Install

Use the [skills CLI](https://github.com/vercel-labs/skills) to add Matteto to a project. Pick your client after `-a`. For example, to use both Codex and Claude Code in the same repo, run this once.

```sh
npx skills add lennney/matteto --skill matteto -a codex claude-code --copy
```

Use just `-a codex` for Codex alone. Add `-g` for a user-level install. If your client already sees Matteto, skip the second install.

| Client | Use after `-a` | How to ask |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `codex` | `$matteto` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `claude-code` | `/matteto` |
| [Antigravity](https://antigravity.google/docs/skills/) | `antigravity` | `/matteto` |
| [Pi](https://docs.pi.dev/latest/skills) | `pi` | `/skill:matteto` in a trusted project |
| [OpenCode](https://opencode.ai/docs/skills/) | `opencode` | `Use the matteto skill to help me choose …` |
| [Hermes Agent](https://hermesagent.com/docs/user-guide/features/skills) | `hermes-agent -g` | `/matteto` in the default profile |
| [Cursor](https://cursor.com/docs/skills) | `cursor` | Select `matteto` in the `/` menu |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | `github-copilot` | `/matteto` after checking `/skills list` |

In **T3 Code**, use the row for the provider in your thread. In [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) with Copilot, copy [skills/matteto](skills/matteto) into `.github/skills/` and select `matteto` in the `/` menu. For a custom Hermes profile, copy it into that profile’s `skills/` directory. [See what was tested](examples.md#client-checks).

**Already have both packs?** Keep them. Matteto adds only the router. The current session needs access to both packs’ instructions for a comparison. If you’re starting fresh, see [Matt’s setup guide](https://github.com/mattpocock/skills#installation-30-second-setup) and [pstack’s standalone installer](https://github.com/backnotprop/pstack#install). Check which `teach` and `tdd` you want before installing skills with overlapping names. If you only use one pack, its own `ask-matt` or `poteto-help` may be enough.

## Same diff, different question

A teammate changed how discounts round. You have time for one check before review.

| Ask `$matteto` | Suggested skill | What it checks |
| --- | --- | --- |
| “Did we implement every rounding rule in the ticket?” | Matt · `$code-review` | Compare the change with the original requirements. |
| “The ticket is covered. Can a customer still get the wrong refund?” | Poteto · `$blast-radius` | Follow the amount into the refund path and check the downstream assumption. |

Try both prompts on the same change. A useful answer tells you what changed the recommendation and keeps limits like “read only” in the prompt. [See more examples](examples.md).

## How it chooses

Matteto asks your current model to read both local guides and check the closest candidates’ instructions. Matt’s skills often help you clarify a decision, reproduce a bug or check a spec. Poteto’s often help you trace runtime behavior or test a downstream assumption. Both cover more. Your goal, the evidence you have and the models available in your session can change the answer.

The router is [one SKILL.md](skills/matteto/SKILL.md) plus [Codex menu metadata](skills/matteto/agents/openai.yaml). Each pack updates independently. Recommendations can be wrong. If the client hides a skill, two names collide, or neither option fits, Matteto should tell you. It cannot enforce permissions or switch models.

**Got the wrong pick?** [Report the choice](https://github.com/lennney/matteto/issues/new?template=wrong-pick.yml) with a short, anonymized example and the detail that should have changed the answer.

Independent project. The examples use Matt Pocock’s engineering and productivity skills and the [backnotprop mirror](https://github.com/backnotprop/pstack) of Lauren Tan’s pstack.
