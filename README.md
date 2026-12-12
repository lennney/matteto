# Matteto · Matt Pocock Skills or pstack?

[简体中文](README.zh-CN.md)

**Describe your task once.** Matteto checks [Matt Pocock Skills](https://github.com/mattpocock/skills) and [Poteto’s pstack](https://github.com/cursor/plugins/tree/main/pstack) in Codex, recommends one skill and waits for you to decide.

## Two skills called `teach`

You’re new to a codebase. You want someone to trace a cache miss before your next meeting. You type `$teach`.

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

Matteto stops at the suggestion. Send the prompt only if you want the walkthrough.

## Install in Codex

Already use both packs? Add just the router with the [skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add lennney/matteto --skill matteto -a codex -g
```

For a single project, omit `-g`. For a manual install, copy [skills/matteto](skills/matteto) into `~/.agents/skills/` once. Check [Codex skill discovery](https://developers.openai.com/codex/skills/) if the command doesn’t appear.

Matteto needs the local skill instructions to compare them. Keep your existing installations. If you’re starting fresh, see [Matt’s installation guide](https://github.com/mattpocock/skills#installation-30-second-setup) and [pstack for Codex](https://github.com/backnotprop/pstack#install). If you use just one pack, start with its own `$ask-matt` or `$poteto-help`.

## Same diff, different question

A teammate changed how discounts round. You have time for one check before review.

| Ask `$matteto` | Suggested skill | What it checks |
| --- | --- | --- |
| “Did we implement every rounding rule in the ticket?” | Matt · `$code-review` | Compare the change with the original requirements. |
| “The ticket is covered. Can a customer still get the wrong refund?” | Poteto · `$blast-radius` | Follow the amount into the refund path and check the downstream assumption. |

Try both prompts on the same change. A useful answer tells you what changed the recommendation and keeps limits like “read only” in the prompt. [See more examples](examples.md).

## How it chooses

Matteto asks Codex to read both local guides and check the closest candidates’ actual instructions. It considers your current goal, available evidence, model constraints and which command your project resolves. If a skill is missing or ambiguous, Matteto should tell you. If neither fits, it can suggest skipping both.

The whole router is [one SKILL.md](skills/matteto/SKILL.md) and [menu metadata](skills/matteto/agents/openai.yaml). Each upstream pack updates independently. Matteto neither installs nor renames their skills. The recommendation is model judgment, so it can be wrong. A changed upstream layout can affect discovery.

**Got the wrong pick?** [Report the choice](https://github.com/lennney/matteto/issues/new?template=wrong-pick.yml) with a short, anonymized example and the detail that should have changed the answer.

Independent project. The examples use Matt Pocock’s engineering and productivity skills and the [backnotprop mirror](https://github.com/backnotprop/pstack) of Lauren Tan’s pstack.
