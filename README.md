# 帮我说准 · ganjue

> “我想给人像打个光，脸上暗的那边，眼睛底下有一小块亮亮的三角形。衣服和背景都别动。”

你不必先查到“伦勃朗光”这个词，才能把照片改成想要的样子。

**帮我说准** 是一个给 Codex 用的中文 Skill。你照平时的说法描述画面、动作或感受。它结合上下文理解你想改什么、什么要保留，把这些要求直接用在回答或制作里。全程留在同一个对话里，无需复制一遍润色稿。

[下载 ganjue.zip](https://github.com/youranwang64-tech/ganjue/releases/latest/download/ganjue.zip) · [查看技能内容](skills/ganjue/SKILL.md) · [查看版本](https://github.com/youranwang64-tech/ganjue/releases)

## 安装

把这一行发给 Codex 即可。

```text
$skill-installer 请安装 https://github.com/youranwang64-tech/ganjue/tree/main/skills/ganjue
```

安装后，在下一条消息中试试这句。

```text
$ganjue 我想找那种从斜上方看，整个游戏场景像摆在桌上的小模型的画风。这个叫什么？
```

它会告诉你，“像桌上的小模型”通常叫**微缩景观风格（Diorama）**，从斜上方看叫**斜俯视**。平时可以直接说话，让 Codex 按需选用。想明确指定这个技能时，在消息前加 `$ganjue`。

<details>
<summary>手动安装 ZIP</summary>

下载并解压 [ganjue.zip](https://github.com/youranwang64-tech/ganjue/releases/latest/download/ganjue.zip)，把里面的整个 `ganjue` 文件夹复制到下列任一位置。

| 使用范围 | 安装后的文件位置 |
| --- | --- |
| Windows 当前用户 | `%USERPROFILE%\.agents\skills\ganjue\SKILL.md` |
| macOS 或 Linux 当前用户 | `~/.agents/skills/ganjue/SKILL.md` |
| 只在某个项目中使用 | `项目根目录/.agents/skills/ganjue/SKILL.md` |

保留同目录下的 `agents` 和 `references` 文件夹。若技能列表还没刷新，可重启 Codex。更多说明见 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)。

</details>

## 它会怎么理解你的话

| 你说 | 它会怎么处理 |
| --- | --- |
| “就刚才那张，把脸上那个小三角光打出来，衣服跟背景别动。” | 按伦勃朗光调整面部明暗，保留衣服和背景。 |
| “手都停了，里面的东西怎么一下也定住了？我想再晃还能撞开。” | 让物体保留惯性，碰撞后逐渐停稳。再次摇晃时从当前的位置和速度接着动。 |
| “角色跳起来有点飘。” | 先看已有的游戏或演示。还判断不出来时，只问一句“是落下来太慢，还是落地后还往前滑？” |
| “这次先别改，帮我写成一句话给设计师。” | 只给你一句可以直接发给设计师的话，保留原稿。 |

## 里面有什么

- [SKILL.md](skills/ganjue/SKILL.md) 说明怎样理解口语、保留限制、判断什么时候需要追问。
- [游戏画面与手感](skills/ganjue/references/games.md) 覆盖微缩场景、视差滚动、惯性和打击反馈。
- [光影与镜头](skills/ganjue/references/perception.md) 通过例子区分光束、亮边、柔光和镜头运动，也涉及声音与排版。
- [openai.yaml](skills/ganjue/agents/openai.yaml) 提供显示名称和调用设置。

这个 Skill 只包含 Markdown 和 YAML 文件。它在你发出消息后工作，不读取未发送的草稿，也不需要额外的应用或 API 密钥。实际绘图、编辑和运行项目仍取决于你在当前环境中可用的工具。
