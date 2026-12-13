# Matteto · Matt Pocock Skills vs pstack

[Install](#install) · [The duplicate skill test](examples.md#which-teach-does-my-agent-see) · [简体中文](README.zh-CN.md)

**Already use both packs?** Matteto is a skill router for [Matt Pocock Skills](https://github.com/mattpocock/skills) and [Poteto’s pstack](https://github.com/cursor/plugins/tree/main/pstack). Describe a task in Codex, Claude Code or [another client](#install). Your model checks the installed instructions, recommends one skill and explains what would change the answer. **You decide whether to run it.**

## Which `teach` did you install?

You have ten minutes before a meeting to understand the cache. Both packs offer `teach`. One of them will start a course in your working directory.

| What you want | Where to start | Why |
| --- | --- | --- |
| “Teach me SQL over four weeks.” | [Matt’s `teach`](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) | Saves lessons and progress for next time. |
| “Explain this cache and why we built it.” | [pstack’s `teach`](https://github.com/backnotprop/pstack/blob/main/skills/teach/SKILL.md) | Combines a walkthrough with the history behind the design. |
| “Trace one cache miss before my meeting. No files.” | [pstack’s `how`](https://github.com/backnotprop/pstack/blob/main/skills/how/SKILL.md) | Follows the request path. A third skill fits best. |

**We swapped the two packs’ `teach` and `tdd` folders between user and project scope.** Pi kept showing `/skill:teach`. The description changed with the project copy. [See what Pi, Copilot CLI, OpenCode and Codex listed](examples.md#which-teach-does-my-agent-see).

### Try one question

```text
$matteto Walk me through one cache miss. Just explain it here. No files.
```

Here’s one possible reply in Codex with both packs available.

> **Try pstack’s `$how`.** You want the path of one request. Matt’s `$teach` would fit if you wanted to save lessons and pick up where you left off.
>
> `$how Trace one cache miss from lookup to response. Explain it in chat without creating files.`

Matteto stops here. The suggestion should match your client. Pi uses `/skill:how`. A Claude Code plugin might expose `/pstack:how`. If the source is unclear, Matteto should flag the ambiguity and withhold the command.

<a id="install-in-codex"></a>

## Install

Already have Matt Pocock Skills and pstack? Add just Matteto to your project with the [skills CLI](https://github.com/vercel-labs/skills). This example uses Codex.

```sh
npx skills add lennney/matteto --skill matteto -a codex --copy
```

Replace `codex` with your client below, or use `-a codex claude-code` for both. Add `-g` for a user-level install. If your client already sees Matteto, skip the second install.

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

**Starting fresh?** A comparison needs access to both packs’ instructions. See [Matt’s setup guide](https://github.com/mattpocock/skills#installation-30-second-setup) and [pstack’s standalone installer](https://github.com/backnotprop/pstack#install). Check which `teach` and `tdd` you want before installing skills with overlapping names. If you only use one pack, its own `ask-matt` or `poteto-help` may be enough.

## Same diff, different question

A teammate changed how discounts round. You have time for one check before review.

| Ask `$matteto` | Suggested skill | What it checks |
| --- | --- | --- |
| “Did we implement every rounding rule in the ticket?” | Matt · `$code-review` | Compare the change with the original requirements. |
| “The ticket is covered. Can a customer still get the wrong refund?” | Poteto · `$blast-radius` | Follow the amount into the refund path and check the downstream assumption. |

Try both prompts on the same change. A useful answer tells you what changed the recommendation and keeps limits like “read only” in the prompt. [See more examples](examples.md).

## Can I keep both packs installed?

Yes. Update each pack through its original installer. Matteto reads the local guides, including `ask-matt` and `poteto-help`. It cannot recover an overwritten file, rename a skill or change which copy your client loads. If you already know which pack you want, ask its guide directly.

## How it chooses

Matteto asks your current model to read both local guides and check the closest candidates’ instructions. Matt’s skills often help you clarify a decision, reproduce a bug or check a spec. Poteto’s often help you trace runtime behavior or test a downstream assumption. Both cover more. Your goal, the evidence you have and the models available in your session can change the answer.

The router is [one SKILL.md](skills/matteto/SKILL.md) plus [Codex menu metadata](skills/matteto/agents/openai.yaml). Each pack updates independently. Recommendations can be wrong. If the client hides a skill, two names collide, or neither option fits, Matteto should tell you. It cannot enforce permissions or switch models.

**Got the wrong pick?** [Report the choice](https://github.com/lennney/matteto/issues/new?template=wrong-pick.yml) with a short, anonymized example and the detail that should have changed the answer.

Independent project. The examples use Matt Pocock’s engineering and productivity skills and the [backnotprop mirror](https://github.com/backnotprop/pstack) of Lauren Tan’s pstack.
