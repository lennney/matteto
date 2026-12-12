# Matteto · Matt Pocock Skills 和 pstack 怎么选

[English](README.md)

**用一句话说清你要做什么。** 在 Codex 里问 `$matteto`，它会查 [Matt Pocock Skills](https://github.com/mattpocock/skills) 和 [Poteto 的 pstack](https://github.com/cursor/plugins/tree/main/pstack)，给一个首选。用不用，你决定。

## 两套里都有一个 `teach`

刚接手一个项目，十分钟后要开会。你想先弄懂一件事，缓存没命中时，请求到底去了哪里？

看见 `$teach`，你可能就按了回车。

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

Matteto 说到这里就停。你觉得合适，再把下一句发出去。

## 在 Codex 里安装

已经装过两套技能，直接用 [skills CLI](https://github.com/vercel-labs/skills) 加上这个入口。

```sh
npx skills add lennney/matteto --skill matteto -a codex -g
```

只想在当前项目试用，去掉 `-g`。手动安装时，把 [skills/matteto](skills/matteto) 复制到 `~/.agents/skills/` 即可。选一种方式安装一次就够了。找不到入口时可查 [Codex 技能发现说明](https://developers.openai.com/codex/skills/)。

Matteto 要能读到本地两套技能的说明才能比较。已经装好的继续用。还没安装可以看 [Matt 的安装说明](https://github.com/mattpocock/skills#installation-30-second-setup) 和 [pstack 的 Codex 适配版](https://github.com/backnotprop/pstack#install)。如果一直只用一套，自带的 `$ask-matt` 或 `$poteto-help` 通常就够了。

## 同一份改动，换个问法

同事改了优惠金额的舍入规则。你想在评审前再查一件事。

| 你问 `$matteto` | 首选 | 这次要查什么 |
| --- | --- | --- |
| 工单里写的舍入规则，有没有哪条漏做了？ | Matt 的 `$code-review` | 拿原始需求逐条对照改动。 |
| 规则都做到了，退款时会不会少退一分钱？ | Poteto 的 `$blast-radius` | 顺着金额追到退款流程，检查下游用的假设是否还成立。 |

你可以对同一份改动试问两次。看它能不能讲清楚，哪条信息改变了推荐，以及“只读”“别提交”这类限制有没有保留到下一条指令里。[查看更多场景](examples.md#中文示例)

## 它凭什么选

模型先看本地两套导航，再查最接近的候选技能原文。它要判断你眼下需要什么、手头有什么证据、当前模型能做什么、这个项目最后会调用哪一份。遇到缺失或同名歧义，应说明限制。两套都不合适，也可以建议直接处理。

整个入口只有 [一份技能说明](skills/matteto/SKILL.md) 和 [菜单信息](skills/matteto/agents/openai.yaml)。两套技能依旧各自更新，Matteto 不安装、不改名、不合并上游文件。选择由模型判断，可能选错。上游改名或调整目录也可能影响查找。

**推荐错了？** [发一个匿名例子](https://github.com/lennney/matteto/issues/new?template=wrong-pick.yml)，告诉我们它推荐了什么，以及哪条信息本该改变这个选择。

Matteto 是独立项目。示例使用 Matt Pocock 的工程与生产力技能，以及 [backnotprop 适配的 pstack](https://github.com/backnotprop/pstack)。pstack 原作者为 Lauren Tan（Poteto）。
