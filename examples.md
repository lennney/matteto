# Try the same task with one detail changed

[中文示例](#中文示例) · [README](README.md)

Send either line in a separate Codex conversation with both packs installed. Matteto should recommend one skill and stop. The examples below describe what a good answer looks like. They are not fixed routing rules.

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

## One model

```text
$matteto I have one model. Compare this implementation with the ticket. Read only.
```

Matt’s `$code-review` can guide a requirements check. A single model checking its own answer again cannot provide an independent multi-model review. The suggested prompt should preserve both constraints.

## 中文示例

两套技能都装好后，可以在不同对话里分别试下面的问法。只看推荐，不需要让它实际开工。

| 发送给 Codex | 预期首选 | 关键区别 |
| --- | --- | --- |
| `$matteto 登录偶尔卡住，本地能反复试，帮我定位触发条件。` | Matt · `$diagnosing-bugs` | 可以调整输入、重复触发，逐步排除原因。 |
| `$matteto 只有昨天登录页的 CPU 采样，找最耗时的调用路径，不要重跑。` | Poteto · `$poteto-mode` | 只分析已有记录，Trace forensics 是内部流程。没有对照数据时不能断言慢了多少。 |
| `$matteto 在聊天里讲清一次缓存未命中，别创建文件。` | Poteto · `$how` | 一次走读就够了。 |
| `$matteto 在当前目录分几周教我 SQL，保留学习进度。` | Matt · `$teach` | 需要连续学习。若本地同名入口来自另一套，应该先指出来。 |
| `$matteto 只有当前模型，帮我核对实现是否符合工单，只读。` | Matt · `$code-review` | 限定需求核对。单模型自查不能当作多模型独立复核。 |

[返回中文首页](README.zh-CN.md)
