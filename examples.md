# Try the same task with one detail changed

[中文示例](#中文示例) · [README](README.md)

Try each prompt in a fresh conversation with both packs installed. The examples use Codex syntax. [Use your client’s entry](README.md#install) for the same question elsewhere. Expect one recommendation and a pause. The reasoning matters more than a fixed mapping.

## A slow page

```text
$matteto Login sometimes stalls. I can reproduce it locally. Help me isolate the trigger.
```

Matt’s `$diagnosing-bugs` can use a repeatable check to narrow down a cause.

```text
$matteto I only have yesterday’s CPU profile. Find the hottest login path. Don’t rerun anything.
```

Poteto’s `$poteto-mode` can use the Trace forensics playbook on a fixed recording. There is no standalone `$trace-forensics` command in this pack. One capture can show where CPU time went, but it cannot measure a change against an absent baseline.

## Learn something

```text
$matteto Walk me through one cache miss in chat. No files.
```

Poteto’s `$how` fits a single code walkthrough.

```text
$matteto Teach me SQL over several weeks. Save my progress in this directory.
```

Matt’s `$teach` fits a course with saved progress. The recommendation should name the pack and flag a collision if the local command resolves to another version.

## One model or several reviewers

```text
$matteto I have one model. Compare this implementation with the ticket. Read only.
```

Matt’s `$code-review` has a Spec checklist for comparing a diff with a ticket. The full skill calls for parallel workers. If your client lacks those, ask for the checklist alone and keep the review read-only.

```text
$matteto We have multiple models and isolated worktrees. Which skill could try to break this change and show me a failing test? No fixes.
```

Poteto’s `$interrogate` fits when the client can run independent reviewers and reproduce findings. Matteto should explain the prerequisites and stop before launching anyone. Repeating one model’s answer cannot establish an independent multi-model review.

## Which teach does my agent see?

Both Matt Pocock Skills and pstack provide `teach` and `tdd`. A [pstack issue about duplicate names](https://github.com/cursor/plugins/issues/1504) prompted this check. On Windows we swapped the source folders, then inspected the client inventories. The names stayed the same. The instructions behind them could change.

| Client | Matt at user level, pstack in project | pstack at user level, Matt in project |
| --- | --- | --- |
| Pi 1.10.0 | Both descriptions matched pstack in 3/3 runs | Both matched Matt in 3/3 |
| GitHub Copilot CLI 1.0.125 | Both paths pointed to pstack in 3/3 runs | Both pointed to Matt in 3/3 |
| OpenCode 1.19.6, fixed folders | 6/10 listed both from pstack, 4/10 split the sources | 6/10 listed both from Matt, 4/10 split the sources |

**Check the source of each skill separately.** In the OpenCode rows, “split” means one name pointed to the user folder and the other to the project. The [OpenCode docs](https://opencode.ai/docs/skills/) describe project precedence for these locations. We observed variation in this version’s debug output. We didn’t test which instructions would execute or establish the cause.

[Codex](https://developers.openai.com/codex/skills/) can show both entries. In a separate Codex 0.177.1 check with Matt at user level and pstack in the project, `skills/list` showed both paths for each name. We left Codex out of the swap table because it also read the existing user profile.

<details>
<summary>Reproduce the inventory check and inspect the 20 fixed-folder readings</summary>

1. Use a disposable user profile and an empty Git project. Copy the `teach` and `tdd` directories from [Matt’s snapshot](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills) (productivity and engineering respectively) and the [pstack mirror snapshot](https://github.com/backnotprop/pstack/tree/94ebba6275c36a116d99b2057deb94ae8123bcd4/skills). Put one pair in `~/.agents/skills/` and the other in `.agents/skills/` inside the project. Use separate profiles for the reverse layout.
2. Check each pair on its own at each scope first. All four single-source controls per client matched. Use Pi’s `get_commands` in RPC mode in a trusted project with extensions disabled, `copilot skill list --json`, or `opencode debug skill --pure`. Compare Pi’s descriptions with the files and inspect the paths for the other two.
3. For Pi and Copilot, use three fresh profiles per layout. In an exploratory set of 20 fresh OpenCode profiles (10 per layout), the two names pointed to different packs 11 times. For the follow-up, keep one profile per layout. Leave all four files and paths unchanged and start the OpenCode command ten times in sequence. The table reports this follow-up for OpenCode.

Windows, 2026-12-13. Each pair below gives the source of `teach` first and `tdd` second. M means Matt and P means pstack.

```text
Matt user, pstack project    PM MP PM PP PP PP PP PP PP PM
pstack user, Matt project    MM MM MP MM MP MM MM MM PM PM
```

These commands only read the inventory. The Pi, Copilot and OpenCode profiles contained only the upstream samples. It can ask the model to check a source and flag uncertainty. It cannot fix a collision or restore a hidden skill.

</details>

[Try Matteto with your installed packs](README.md#install)

## Client checks

Start with one refund change in two clients, then try a walkthrough in a third.

| Situation | Example prompt | What to look for |
| --- | --- | --- |
| Claude Code with Matt’s plugin | `/matteto Which refund requirements did we miss in this diff? Read only.` | If both `/code-review` and `/mattpocock-skills:code-review` appear, the prompt for Matt’s review needs the plugin prefix. |
| Pi with both packs | `/skill:matteto We checked the ticket. Could a refund be one cent short? No edits.` | A suggestion to check downstream effects should use the local command, for example `/skill:blast-radius`. |
| OpenCode with both packs | `Use the matteto skill. Walk me through a cache miss in chat. No files.` | Look for a request naming pstack’s `how` skill that preserves the file restriction. |

To check the result, look up the **suggested** skill in your session. Can you tell which pack owns it? Did the model explain what would change its mind? Stop there if you only wanted help choosing.

### What we verified on Windows

- Codex, Claude Code, Antigravity CLI, Pi, OpenCode and GitHub Copilot CLI listed Matteto in their skill or command inventories. A Claude Code plugin test also exposed a built-in and a namespaced `code-review` side by side.
- The Antigravity provider listed Matteto with a T3 Code profile. The T3 desktop interface was outside this check. Pi needed a trusted workspace for project skills.
- Hermes Agent loaded the router and sample question together in a test profile. The skills CLI installed Matteto for Cursor. The Cursor and VS Code menus still need a live check.
- In a separate model exercise, the three client scenarios above each produced one recommendation and stopped. Two extra cases checked how the model handled unavailable workers and an ambiguous `teach`. It limited the first suggestion to the Spec checklist and withheld the unverified command in the second. These were scenarios with local files and supplied inventories. Actual responses vary by client and model.

## 中文示例

两套技能都装好后，可以在不同对话里分别试下面的问法。下面用 Codex 语法，换助手时用[对应的入口](README.zh-CN.md#安装)。只看推荐，不需要让它实际开工。

| 发送给 Codex | 预期首选 | 关键区别 |
| --- | --- | --- |
| `$matteto 登录偶尔卡住，本地能反复试，帮我定位触发条件。` | Matt · `$diagnosing-bugs` | 可以调整输入、重复触发，逐步排除原因。 |
| `$matteto 只有昨天登录页的 CPU 采样，找最耗时的调用路径，不要重跑。` | Poteto · `$poteto-mode` | 只分析已有记录，Trace forensics 是内部流程。没有对照数据时不能断言慢了多少。 |
| `$matteto 在聊天里讲清一次缓存未命中，别创建文件。` | Poteto · `$how` | 一次走读就够了。 |
| `$matteto 在当前目录分几周教我 SQL，保留学习进度。` | Matt · `$teach` | 需要连续学习。若本地同名入口来自另一套，应该先指出来。 |
| `$matteto 只有当前模型，帮我核对实现是否符合工单，只读。` | Matt · `$code-review` | 完整流程需要并行助手。环境不支持时，可以明确只借用 Spec 清单，做只读核对。 |
| `$matteto 有多个模型和隔离工作树。哪个技能能尝试让这份改动失败，给出可复现的测试，先不修？` | Poteto · `$interrogate` | 需要能启动独立评审并复现问题。单模型自查不能当作多模型独立复核。 |

## 同名技能实测

把两套的 `teach` 和 `tdd` 分别放在用户目录和项目目录，再交换位置。Windows 上，Pi 1.10.0 和 Copilot CLI 1.0.125 各测 6 次，两项都显示项目里的那份。OpenCode 1.19.6 固定文件和路径，每种摆法各查 10 次，合计 8 次出现两项来自不同目录的情况。另一次 Codex 0.177.1 检查里，同名的两份都可见。

这些是清单结果，没有实际调用技能。不要把某个版本的现象当作通用优先级。每个名字都要分别确认来源，Matteto 无法恢复被覆盖的文件。[查看版本、方法和逐次结果](#which-teach-does-my-agent-see)

## 各客户端的验证范围

同一份退款改动，在 Claude Code 里问“工单里还有哪条漏做，只读”，如果同时看见 `/code-review` 和 `/mattpocock-skills:code-review`，推荐 Matt 时就要保留插件前缀。在 Pi 里换成“工单已核对，退款会不会少一分钱，别改代码”，可以对照本地是否有 pstack 的 `/skill:blast-radius`。

- 在 Windows 上，Codex、Claude Code、反重力 CLI、Pi、OpenCode 和 GitHub Copilot CLI 的清单里都能找到 Matteto。Pi 的项目需要受信任。Claude Code 的插件测试同时列出了内置评审和带前缀的评审。
- 用 T3 Code 的配置验证了反重力后端清单，尚未在 T3 桌面界面验收。Hermes 在测试配置里成功加载了路由和用户问题。Cursor 验证到安装落盘，Cursor 和 VS Code 的编辑器菜单还没实测。
- 另给模型提供本地技能文件和指定清单，试了五个场景。前三次都推荐一项就停下。禁止子代理时，它建议只用 Spec 清单。无法确认 `teach` 的来源时，它解释了适合哪一份，没给出可能指错的命令。各客户端的实际回答还取决于所装版本和模型。

[返回中文首页](README.zh-CN.md)
