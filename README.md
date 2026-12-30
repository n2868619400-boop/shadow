# shadow

**在生成视频前，先检查台词能否说完、动作能否接上、该看清的细节是否在画面里。**

shadow 是一套中文视频提示词调试 Skill。它把剧本、分镜或已有提示词整理成按时间展开的镜头指令，也可以只检查问题，或根据试生成反馈做局部修订。

[下载 shadow.skill](https://github.com/n2868619400-boop/shadow/raw/refs/heads/main/shadow.skill) · [阅读完整规则](skills/shadow/SKILL.md) · [查看技能目录](skills/shadow/)

## 它能做什么

| 任务 | 交付内容 |
| --- | --- |
| 审查剧本或分镜 | 按影响程度列出冲突、依据和最小改法，标明哪些取舍需要你决定。 |
| 编写视频提示词 | 按目标模型和生成方式组织正文，分清镜头切点、动作时刻、对白与听者反应。 |
| 诊断试生成结果 | 找到画面或声音首次偏离预期的位置，优先调整最相关的指令，保留已通过的部分。 |

## 安装到 Codex

任选一种方式即可。使用其他支持 `.skill` 的客户端时，可直接导入上方的安装包。

### 用命令行安装到当前项目

已安装 Node.js 和 npm 时，在项目根目录运行 [Skills CLI](https://github.com/vercel-labs/skills) 命令。

```sh
npx skills add n2868619400-boop/shadow --skill shadow -a codex
```

### 手动安装

下载 `shadow.skill`，用 ZIP 解压工具打开。将解出的 `shadow` 文件夹放入项目的 `.agents/skills/`，确认入口文件位于 `.agents/skills/shadow/SKILL.md`。也可以从本仓库复制 [`skills/shadow/`](skills/shadow/) 文件夹。安装后若未显示，重启 Codex 并查看[官方技能说明](https://developers.openai.com/codex/skills/)。

## 使用

在 Codex 输入 `$shadow`，附上要处理的内容和期望交付物。已确定的模型版本、生成入口、总时长、画幅、声音要求及不可修改的部分可以一起提供。

遇到影响剧情或成片形式的取舍，shadow 会说明不同方案的影响并等待确认。生成提示词时，它会逐镜复核以下内容。

- **时间与声音**　逐句核对说话人、原文、停顿、口型和跨镜续说，给必要动作留出时间。
- **空间与动作**　对照相邻镜头的起止状态，检查人物朝向、视线、出入画方向和物件归属。
- **光影与摄影**　根据空间、取景边界和叙事重点选择光位、焦段与机位，检查关键表情或动作是否被遮挡。

## 使用边界

技能包只含文字规则和界面元数据。规则要求使用通用关键词检索 GitHub，依照目标平台的官方资料核对能力，检索时不带入私人素材。联网核查取决于运行环境。

只调试提示词时不会提交视频生成任务。没有实际录音时，台词时长属于估算。口型、动作衔接与画面效果仍需通过成片验证。

<details>
<summary>安装包校验值</summary>

`shadow.skill` 的 SHA-256

```text
f43f8c0d224793f42e4175bdd961fb2252f1768521df2efb12cfbcfcde800bb7
```

</details>
