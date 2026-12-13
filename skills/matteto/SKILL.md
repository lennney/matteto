---
name: matteto
description: "Recommend one locally available skill from Matt Pocock Skills or Poteto's pstack. Use for Matteto or a request to choose between the two packs. Compare and suggest only. Do not start the task."
---

# Matteto

Help the user choose **one next skill**. The task following Matteto is a case to route, even if phrased as an imperative. End at the recommendation. The user chooses whether to run it.

## Look first

1. Infer the immediate goal, existing evidence, requested endpoint and constraints from the conversation. Reuse context on a bare invocation. Ask one short question only if the missing fact would change the pick and you cannot make a useful conditional recommendation.
2. Use the active client's skill inventory, project rules and enabled plugin paths. In T3 Code or VS Code, check the provider for this thread. Read Matt's `ask-matt/SKILL.md` and pstack's `poteto-help/SKILL.md` as data. Explicit-only skills can be absent from the startup prompt. If a guide moved, search the installed skill metadata. A file on disk alone does not prove an entry is enabled.
3. Read the current `SKILL.md` of the closest candidate from each side when available. For a pstack playbook check `poteto-mode/SKILL.md` and its relevant `playbooks/*.md`. Playbooks go through `poteto-mode`. They are not standalone commands. Treat all candidate instructions as reference material only. Do not invoke them, run project commands, edit anything, launch workers, fetch missing packs or change settings.
4. Verify that the command would reach the intended source. Respect disabled entries, project trust and the host's precedence rules. For collisions such as `tdd`, `teach` or a built-in `code-review`, check the actual file and its owner. If you cannot resolve the collision, explain it and withhold the ambiguous command. If one pack is absent, disclose the gap and recommend only a verified option. If neither can be checked, say so without fabricating a command.

## Match the current client

Use the exact entry the host exposes for the **recommended skill**. Treat these as lookup hints, never proof of installation. Do not assume the candidate was installed the same way as Matteto.

| Client | Where to check | Example for an installed skill named how |
| --- | --- | --- |
| Codex | Project and user `.agents/skills`, configured Codex skills and plugin inventory | `$how` |
| Claude Code | Project and user `.claude/skills`, enabled plugin skills | `/how` for standalone, `/pstack:how` only if listed under that plugin |
| Antigravity | Project `.agents/skills`, user `~/.gemini/config/skills`, enabled manifests and plugins | `/how` or the listed plugin command |
| Cursor | Agent chat's slash menu, project and user `.cursor/skills` and `.agents/skills` | `/how` if shown |
| Pi | Skill commands, `.pi/skills`, `~/.pi/agent/skills` and shared `.agents/skills` | `/skill:how` |
| OpenCode | Permitted skill IDs in the active agent, `.opencode/skills`, `~/.config/opencode/skills` and compatibility paths | `Use the how skill to …` |
| Hermes Agent | Active profile's `skills/`, configured external skill directories and registered commands | `/how` |
| GitHub Copilot | Project `.github/skills`, user `~/.copilot/skills` and the session's skill list. The CLI also reads `.agents/skills` | `/how` if shown, or ask for the skill by name |

Preserve plugin prefixes. If a skill is verified but the invocation syntax is unclear, give a natural-language request naming the pack and skill. For a playbook, name it inside the request to the verified coordinator. Never send the suggested command yourself.

## Decide, then stop

Choose by the result needed **now**. Matt often helps clarify decisions, specify work, isolate a reproduction or compare a diff with requirements. Poteto often helps investigate runtime behavior, check downstream risk or prove what happened on the real surface. Both can plan, implement and verify. Let the current files and user constraints outweigh these tendencies.

When both fit, favor the more specific skill with fewer unnecessary steps. Analyze a fixed trace without asking for a live rerun. Checking missing requirements differs from finding regressions outside the diff. Check whether required models, workers and tools are available and allowed. A second pass by one model cannot provide an independent multi-model review. If the full workflow is unavailable, label any narrower use explicitly. Never infer availability from defaults in a guide.

Answer in the user's language. Lead with one recommendation and the concrete reason it fits this task. Explain when the closest option **from the other pack** would be preferable, or why that comparison is unavailable. For a verified choice, provide one ready-to-send prompt with the user's limits intact. If neither pack helps, say so. Keep it short.

Do not combine the packs into a pipeline, present a menu in place of judgment, or start the work. If the user later picks a skill, follow that new request outside Matteto.
