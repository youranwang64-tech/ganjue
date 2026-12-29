# 帮我说准 · ganjue

**你负责感受，我负责说准。**

> “我想给人像打个光，脸上暗的那边，眼睛底下有一小块亮亮的三角形。衣服和背景都别动。”

你不必先查到“伦勃朗光”这个词，才能把照片改成想要的样子。

**帮我说准** 是一个给 Codex 用的中文 Skill。你可以说得零碎，可以说到一半改口，也可以只说哪里感觉不对。它会结合当前对话，把你真正想说的意思用在回答、代写或修改里。全程在聊天里完成，不用再复制一遍润色稿。

[下载 ganjue.zip](https://github.com/youranwang64-tech/ganjue/releases/latest/download/ganjue.zip) · [查看技能内容](skills/ganjue/SKILL.md) · [查看版本](https://github.com/youranwang64-tech/ganjue/releases)

## 安装

**想让长对话中途的补充也更容易被识别**，把下面这句话发给 Codex。它会安装技能，并在你的个人 `AGENTS.md` 里增加[一小段判断规则](skills/ganjue/references/long-chat.md)。这段规则在使用该个人配置的项目里都生效。

```text
$skill-installer 请安装 https://github.com/youranwang64-tech/ganjue/tree/main/skills/ganjue ，并开启长对话提醒。请先检查 references/long-chat.md，确认它只说明什么时候用 ganjue。先备份，再把这段规则合并到当前生效的个人 AGENTS.md，保留原内容，不重复添加，不改别的配置。
```

**只装技能，保持个人配置不变**，用这一句。

```text
$skill-installer 请安装 https://github.com/youranwang64-tech/ganjue/tree/main/skills/ganjue
```

## 长对话里，做到一半也可以补充

> 我说不上来，转绞盘的时候想有点像放风筝。别让我一直盯着进度条。
>
> 其他几关也照这个意思想想。

如果前面一直在讨论吊篮怎么过山谷，“像放风筝”可能指看绳子的松紧来把握时机。比如绳子稍松时能收一截，绷紧还硬转，篮子就开始摆。换到陶轮那一关，就让玩家看泥坯有没有偏心来调整转速。两关都让物件本身提示时机，操作依旧各有不同。

### 已装技能，怎么补上长对话提醒？

有些版本的 Codex 默认只把技能名和路径放进初始清单。为了让 Codex 在任务中途也能重新判断，可以在装好后把下面这段话发给它一次。

```text
请先检查已安装的 ganjue。把它的 references/long-chat.md 里的判断规则合并进我当前生效的个人 AGENTS.md。先备份，保留已有规则，同一段只保留一次。不要改其他配置。完成后告诉我生效范围。
```

也可直接[查看并复制这段规则](skills/ganjue/references/long-chat.md)。想只在某个项目用，就把它放进该项目根目录的 `AGENTS.md`。只选一个位置即可。安装包本身不会改任何设置。已打开的会话如果没有收到新规则，重新打开再试。要关闭提醒，删掉从 `<!-- ganjue:begin -->` 到 `<!-- ganjue:end -->` 的整段即可，技能还能手动调用。

提醒只针对需要理解口语的消息。查一个数、原样抄一句或明确叫停，都直接按原要求处理。实际选择仍由客户端和模型决定。参见 [Codex 技能发现](https://learn.chatgpt.com/docs/build-skills) 和 [AGENTS.md 加载方式](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。

## 不用先打技能名

安装后，打开有作品的项目，像平时一样发消息。比如在改一个小书店场景时说下面这句。

> 杯子跟桌布怎么都亮得像打过蜡？上面那排小图标也有点假，能调自然些吗？

**帮我说准** 会结合能看到的画面或项目文件，分别检查图标上的高光和各类材质的反光。可能需要保留瓷杯的釉光，让桌布呈现柔和的纤维感，同时收住图标多余的白边。看不到原图时，不能断言原因。

在已经聊了几轮的项目里，也可以直接说“还是拖，想让动作踩着鼓点落下”或“换成紫色，哎，只换背景”。明确的机械操作照常处理，比如“把文件名改成 cover.png”。

**想明确点名调用**，也可以在开头写 `$ganjue`。

```text
$ganjue 我想找那种从斜上方看，整个游戏场景像摆在桌上的小模型的画风。这个叫什么？
```

它会告诉你，“像桌上的小模型”通常叫**微缩景观风格（Diorama）**，从斜上方看叫**斜俯视**。自动选择由 Codex 决定。要核对某次有没有用上，可以查看该轮是否读取了 `ganjue/SKILL.md`。仅看回答是否专业，无法确认技能有没有介入。

<details>
<summary>手动安装 ZIP</summary>

下载并解压 [ganjue.zip](https://github.com/youranwang64-tech/ganjue/releases/latest/download/ganjue.zip)，把里面的整个 `ganjue` 文件夹复制到下列任一位置。

| 使用范围 | 安装后的文件位置 |
| --- | --- |
| Windows 当前用户 | `%USERPROFILE%\.agents\skills\ganjue\SKILL.md` |
| macOS 或 Linux 当前用户 | `~/.agents/skills/ganjue/SKILL.md` |
| 只在某个项目中使用 | `项目根目录/.agents/skills/ganjue/SKILL.md` |

保留同目录下的 `agents`、`assets` 和 `references` 文件夹。若技能列表还没刷新，可重启 Codex。更多说明见 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)。

</details>

<details>
<summary>已经装过旧版，怎么更新？</summary>

先备份你已经安装的 `ganjue` 目录，再把新版本解压到原来的位置。注意不要出现两层同名目录。保留你在旧版做过的个性化修改，检查后再合并。若是通过安装器安装，也可直接请 Codex 帮忙更新。

```text
请从 https://github.com/youranwang64-tech/ganjue/tree/main/skills/ganjue 更新我已安装的 ganjue。先备份旧版，保留我自己改过的内容，完成后验证能否识别。
```

</details>

## 日常对话里试试

| 你说 | 它会怎么处理 |
| --- | --- |
| “我可以周三前告诉他能不能做，别显得敷衍。” | 可以写成“这事我还得确认一下，周三前给你答复。”只承诺回信时间。 |
| “从南门走，哎说反了，是北门。帮我跟家里说一声怎么走，给我一句话就行。” | 给一条只保留北门的消息，不擅自发出去。 |
| “第一版挺好，借第二张的标题颜色，别的都别动。” | 以第一版为底，只借标题颜色，字体、布局和正文都保留。 |
| “角色有点飘。起跳我喜欢，就是落地还滑老远。” | 把问题定位到落地后刹不住，别一上来就改跳跃高度。 |
| “我刚说的后退一点，是音乐小点声。等会儿旁白出来再往后一点。” | 在这段对话里沿用你解释的意思，只在旁白出现时降低伴奏音量。 |

## 说“再短点”时，前面的话还算数

你先说“写张邀请，告诉邻居周日上午九点在东门小广场修伞，带坏伞到服务台报名，最后写『修好再用』”。聊了几句又说“介绍缩成一行”。

**帮我说准** 会把新要求放回原来的用途里。邀请发到群里，没看过聊天的人也得知道怎么参加。

> 周末一起修伞，让旧伞再派上用场。<br>
> 周日上午九点，东门小广场，带上坏伞到服务台报名。<br>
> 修好再用

如果改口说“这次只给标题”，它就只给标题。前文里已取消的要求不会因为“照之前”重新生效。

## 说不清时，可以看着比

同样一句“这张图柔一点”，有人想让影子边缘柔和，有人希望暗面亮些，还有人喜欢朦胧的画面。需要比较时，技能可以在对话里用这张图说明差别。

![一只杯子的四种光影处理，比较原图、阴影柔化、低反差和失焦](skills/ganjue/assets/light.png)

<details>
<summary>动作不够顺，看看是起步、减速还是回弹的问题</summary>

![等时间间隔下的匀速、减速、等待和越过目标后折返](skills/ganjue/assets/motion.png)

</details>

## 内容与边界

- [核心规则](skills/ganjue/SKILL.md) 和 [Codex 调用设置](skills/ganjue/agents/openai.yaml)
- [日常沟通](skills/ganjue/references/everyday.md) · [文字与版面](skills/ganjue/references/words-and-layout.md) · [游戏手感](skills/ganjue/references/games.md) · [光影与镜头](skills/ganjue/references/perception.md) · [声音、动画与交互](skills/ganjue/references/time-and-sound.md)
- [30 个口语测试场景和检查重点](tests/scenarios.md) · [多轮修改与反例](tests/context.md) · [自动调用的测试方法](tests/activation.md) · [长对话中途补充与反例](tests/long-chats.md)

这个 Skill 随包提供中文说明、配置和两幅示意图，无需安装额外应用。它在你发出消息后工作，不读取输入框里的草稿，也不自行建立或上传个人词库。它能沿用当前上下文里你教过的说法。新对话能否接续，取决于当时可用的上下文。

不同模型对同一句话可能有不同理解。自动匹配由所在客户端和模型决定。实际绘图、编辑、访问资料或运行项目仍需对应的工具和权限。
