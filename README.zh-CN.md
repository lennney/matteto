# Matteto · Matt Pocock Skills 和 pstack 怎么选

[安装](#安装) · [示例](examples.md#中文示例) · [English](README.md)

**用一句话说清你要做什么。** Matteto 会查当前助手能用的 [Matt Pocock Skills](https://github.com/mattpocock/skills) 和 [Poteto 的 pstack](https://github.com/cursor/plugins/tree/main/pstack)，给一个首选，解释什么情况下另一套更合适。说到这里就停，用不用你决定。

## 两套里都有一个 `teach`

刚接手一个项目，十分钟后要开会。你想先弄懂一件事，缓存没命中时，请求到底去了哪里？

在 Codex 里看见 `$teach`，你可能就按了回车。

[Matt 的 teach](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) 会把当前目录当作学习空间，保存课程、练习和进度，方便下次接着学。[Poteto 的 teach](https://github.com/backnotprop/pstack/blob/main/skills/teach/SKILL.md) 则会讲清代码怎么工作、当初为什么这么设计。

光看名字，你不知道当前项目会调用哪一个。更有意思的是，**这次最合适的可能是第三个技能。**

```text
$matteto 帮我看懂这个项目里缓存没命中时，请求怎么走。在聊天里讲明白就好，别建文件。
```

> **推荐 pstack 的 `$how`。** 你现在只想跟一遍请求。这套环境里的 `$teach` 来自 Matt，会保存学习材料。如果想分几次系统学，再选它。
>
> 采纳后可以发这句
>
> `$how 沿一次缓存未命中的请求，从查找讲到返回结果。只在聊天里解释，不创建文件。`

你觉得合适，再把下一句发出去。换成 Pi，同一句建议就以 `/skill:how` 开头。如果 Claude Code 的插件把它注册成 `/pstack:how`，就要保留这个前缀。

## 安装

用 [skills CLI](https://github.com/vercel-labs/skills) 给当前项目加一个入口。`-a` 后面放你用的客户端。比如同一个项目用 Codex 和 Claude Code，一条命令就够了。

```sh
npx skills add lennney/matteto --skill matteto -a codex claude-code --copy
```

只用 Codex 就留 `-a codex`，想在用户级安装就加 `-g`。已有入口的客户端不用重复装。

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

## 它凭什么选

模型先看本地两套导航，再读双方最接近的技能原文。Matt 常用于厘清决策、复现问题、核对需求，Poteto 常用于追踪实际运行过程、检查改动对下游的影响。两边有重叠，具体选哪个要看你当下的目标、手里的证据和会话里可用的模型。

整个入口只有 [一份技能说明](skills/matteto/SKILL.md) 和 [Codex 菜单信息](skills/matteto/agents/openai.yaml)。两套技能依旧各自更新。模型可能选错。技能缺失、同名或两套都不合适时，Matteto 应当说明情况。它不能强制限制权限，也不会切换模型。

**推荐错了？** [发一个匿名例子](https://github.com/lennney/matteto/issues/new?template=wrong-pick.yml)，告诉我们它推荐了什么，以及哪条信息本该改变这个选择。

Matteto 是独立项目。示例使用 Matt Pocock 的工程与生产力技能，以及 [backnotprop 适配的 pstack](https://github.com/backnotprop/pstack)。pstack 原作者为 Lauren Tan（Poteto）。
