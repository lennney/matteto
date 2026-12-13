# Matteto · Matt Pocock Skills 和 pstack 怎么选

[安装](#安装) · [同名技能实测](examples.md#同名技能实测) · [English](README.md)

**两套都装了，这次该问谁？** 在 Codex、Claude Code 等助手里说清任务，Matteto 会让当前模型查看本地 [Matt Pocock Skills](https://github.com/mattpocock/skills) 和 [Poteto 的 pstack](https://github.com/cursor/plugins/tree/main/pstack)，推荐一个技能，说明什么条件会让它改选另一套。**用不用，你决定。**

## 你看到的 `teach` 是哪一个？

十分钟后开会，你想看懂缓存代码。两套技能里都有 `teach`，其中一个会在当前目录里给你建一门课。

| 你现在想做什么 | 适合的技能 | 选它的原因 |
| --- | --- | --- |
| 分四周学 SQL | [Matt 的 `teach`](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) | 保存课程和进度，下次能接着学。 |
| 看懂缓存怎么工作、当初为什么这样设计 | [pstack 的 `teach`](https://github.com/backnotprop/pstack/blob/main/skills/teach/SKILL.md) | 结合运行流程和设计历史讲解。 |
| 会前跟一遍缓存未命中的请求，不写文件 | [pstack 的 `how`](https://github.com/backnotprop/pstack/blob/main/skills/how/SKILL.md) | 只需走读一次请求，第三个技能反而更合适。 |

**我们把两份 `teach` 在用户目录和项目目录之间调换了位置。** Pi 菜单里仍然是 `/skill:teach`，对应的说明却从连续课程变成了代码讲解。[对照四个客户端的清单](examples.md#同名技能实测)

### 试问一句

```text
$matteto 帮我看看缓存没命中时请求怎么走。只在聊天里解释，别建文件。
```

下面是 Codex 能读到两套技能时的一种回答。

> **推荐 pstack 的 `$how`。** 你只想跟一遍请求。如果想保存学习材料，分几次接着学，Matt 的 `$teach` 更合适。
>
> `$how 沿一次缓存未命中的请求，从查找讲到返回结果。只在聊天里解释，不创建文件。`

你觉得合适，再发出建议的指令。换成 Pi，入口是 `/skill:how`。如果 Claude Code 的插件把它注册成 `/pstack:how`，就要保留前缀。无法确认来源时，Matteto 应说明歧义，避免给出可能指错的命令。

## 安装

用 [skills CLI](https://github.com/vercel-labs/skills) 给当前项目加一个入口。下面以 Codex 为例。

```sh
npx skills add lennney/matteto --skill matteto -a codex --copy
```

把 `codex` 换成下表对应的客户端，同时用两个可以写 `-a codex claude-code`。用户级安装加 `-g`。已有入口的客户端不用重复装。

| 客户端 | `-a` 后面填什么 | 怎么问 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `codex` | `$matteto` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `claude-code` | `/matteto` |
| [Antigravity 反重力](https://antigravity.google/docs/skills/) | `antigravity` | `/matteto` |
| [Pi](https://docs.pi.dev/latest/skills) | `pi` | 在受信任的项目里用 `/skill:matteto` |
| [OpenCode](https://opencode.ai/docs/skills/) | `opencode` | `请用 matteto 技能帮我选一个……` |
| [Hermes Agent](https://hermesagent.com/docs/user-guide/features/skills) | `hermes-agent -g` | 默认配置里用 `/matteto` |
| [Cursor](https://cursor.com/docs/skills) | `cursor` | 在 `/` 菜单里选 `matteto` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | `github-copilot` | 用 `/skills list` 确认后输入 `/matteto` |

**T3 Code** 跟着这段对话选用的助手走。[VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) 的 Copilot 会话可把 [skills/matteto](skills/matteto) 复制到 `.github/skills/`，在 `/` 菜单里选 `matteto`。Hermes 用独立配置时，复制到对应配置的 `skills/` 目录。[查看实测范围](examples.md#各客户端的验证范围)

**两套都装好了？** 继续用现有安装。Matteto 只加一个路由入口，当前会话能读取两边的说明才能比较。还没安装可看 [Matt 的安装说明](https://github.com/mattpocock/skills#installation-30-second-setup) 和 [pstack 的独立安装版](https://github.com/backnotprop/pstack#install)。遇到 `teach`、`tdd` 这类重名项，先看清要保留哪一份。如果只用一套，自带的 `ask-matt` 或 `poteto-help` 通常就够了。

## 同一份改动，换个问法

同事改了优惠金额的舍入规则。你想在评审前再查一件事。

| 你问 `$matteto` | 首选 | 这次要查什么 |
| --- | --- | --- |
| 工单里写的舍入规则，有没有哪条漏做了？ | Matt 的 `$code-review` | 拿原始需求逐条对照改动。 |
| 规则都做到了，退款时会不会少退一分钱？ | Poteto 的 `$blast-radius` | 顺着金额追到退款流程，检查下游用的假设是否还成立。 |

你可以对同一份改动试问两次。看它能不能讲清楚，哪条信息改变了推荐，以及“只读”“别提交”这类限制有没有保留到下一条指令里。[查看更多场景](examples.md#中文示例)

## 两套可以继续分开更新吗？

可以。两套沿用各自的安装和更新方式。Matteto 会读本地的 `ask-matt` 和 `poteto-help`。它无法恢复已被覆盖的文件，也不会改名或改变客户端的加载顺序。已经确定用哪一套时，直接问那套的导航就够了。

## 它凭什么选

模型先看本地两套导航，再读双方最接近的技能原文。Matt 常用于厘清决策、复现问题、核对需求，Poteto 常用于追踪实际运行过程、检查改动对下游的影响。两边有重叠，具体选哪个要看你当下的目标、手里的证据和会话里可用的模型。

整个入口只有 [一份技能说明](skills/matteto/SKILL.md) 和 [Codex 菜单信息](skills/matteto/agents/openai.yaml)。两套技能依旧各自更新。模型可能选错。技能缺失、同名或两套都不合适时，Matteto 应当说明情况。它不能强制限制权限，也不会切换模型。

**推荐错了？** [发一个匿名例子](https://github.com/lennney/matteto/issues/new?template=wrong-pick.yml)，告诉我们它推荐了什么，以及哪条信息本该改变这个选择。

Matteto 是独立项目。示例使用 Matt Pocock 的工程与生产力技能，以及 [backnotprop 适配的 pstack](https://github.com/backnotprop/pstack)。pstack 原作者为 Lauren Tan（Poteto）。
