# Playwright

<p align="center"><img src="docs/assets/playwright-hero-banner.png" alt="Playwright — 注重表演的剧本写作" width="100%"></p>

> 为 AI 短片共同编剧，把自然台词和具体表演写进剧本。

`v1.1.0` · Codex Skill · Source available · [English](README.md)

Playwright 可以从一个念头开始发展故事，比较不同改法、审阅整稿，写常规剧本或面向 AI 制作的详细稿。它关注被对方捕捉到的一瞥、嘴上回应时仍忙着手里的事，以及听者的反应怎样改变说话人的后半句。

默认交付实际的 UTF-8 TXT 文件，供导演、表演者、视频模型或后续 [Framewright](https://github.com/jamesltr0701-cell/Framewright) 编译使用。主要面向 AI 短片，也适用于其他编剧任务。

## 细节可以丰富，动作自然交叠

一个人犹豫时，搓下巴、抿嘴、目光游移可以属于同一段反应。文字里列出了几个细节，不代表要依次演完。

Playwright 分别处理表演的重要程度和时间关系，保留自然交叠、持续姿态、真正有用的因果先后，以及动作与台词的配合。关键演法可以明确，细微起落仍然留有自由。

从初稿起，Playwright 把身体活动和台词一起构思。手头的事可以贯穿几句对白，手上用力、换气或对方的反应都可能改变下一句怎么说。

写台词时考虑说给谁听、想让对方怎样回应、彼此知道什么。找词、气到失语、修补误解、等对方回答是不同的停顿。水词、重复、半截话和改口都按人物与处境写进正文。

## 让故事向前走

构思和审阅整稿时，Playwright 会检查人物想得到什么、眼下遇到什么阻力，以及每次尝试如何改变下一步能做的选择。得失可以是一项承诺、一段关系或一个机会，压力大小由故事决定。

用动作、选择、台词与后果让观众看出关系的变化。比如一个人刚拍胸脯做了保证，后来要开口求助就更难了。

## 从头到尾读一遍

父亲每骑到巷口，按两声车铃。女儿在后面也按两声。有一天她的铃坏了。后来在修车摊前，她试了一下，叮。就这一声，让下一个巷口有了新意思。她已经可以照旧回答了。这次她骑到父亲前面，先按了铃。

Playwright 会沿着反复出现的动作和声音读完整部戏，检查观众学会了期待什么、某次缺席意味着什么、缩短片长时又得保住哪一拍。项目有制作要求时，另用短注说明成片要听到什么、原始素材保留什么、哪些声音交给后期。

## 可以做什么

- 创作、扩写、修订剧本，或审阅既有定稿。
- 设计可见可听的表情、视线、姿态、互动与声音。
- 将共享语境、注意转向和听者反应写进对白。
- 检查关键机制能否理解、功能物件是否真正支持动作。
- 检查关系变化的可见支点，并结合表演判断片长是否拥挤。

默认作为共同编剧主动补写。已确定的人物动机、关键情节和结局发生变化时，先提出方案。审阅锁定稿时保留原稿，改写另存候选。

## 安装与调用

在 Codex 中可以直接使用下面的安装请求。

```text
$skill-installer 安装这个 Skill：https://github.com/jamesltr0701-cell/Playwright/tree/main/skill/playwright
```

也可以把 [`skill/playwright/`](skill/playwright/) 复制到项目的 `.agents/skills/playwright/`。本地发现方式见 [官方 Skill 文档](https://developers.openai.com/codex/skills/)。

安装后可以用 `$playwright` 试写一场戏。

```text
$playwright
写一场两位同事庆祝研究突破的戏，其中一人提议保密，另一人有些不安。
台词要像熟人在现场说话。表情、视线和动作自然交叠，重要动作和词句明确配合。
请交付 TXT 剧本。
```

审稿时提供当前稿件，并说明哪些内容已锁定。Skill 指令使用中文，稿件语言按当前项目确定。

如果有个人编剧审美档案，Playwright 可以按需参考，当前创作要求和已锁决定优先。可选档案放在 Skill 包外的 `$CODEX_HOME/playwright/taste.md`，默认位置为 `~/.codex/playwright/taste.md`。

这里的 Playwright 是编剧 Skill，与同名浏览器测试框架无关。

## 与 Framewright 配合

Playwright 提供写作与表演蓝图。Framewright 将已确认的创作决定带入镜头规划和模型提示词。交接保留实际台词、持续状态、动作交叠或先后、重要反应，以及仍待决定的内容。

广播声提前一镜响起，人物还没听见，观众却可能已经知道了结果。交接时，Playwright 会分别核对人物和观众何时知情。局部改稿时，只标出后面哪些反应需要重看、哪些可以照旧。

Playwright 也可独立使用，不会自动启动 Framewright、生成媒体或修改剪辑项目。

## 版本与验证

安装包共八个文件，包括入口、界面信息和六份写作参考。公开示例为另写的场景。开发期间做了两稿匿名对照、另一部喜剧的改写试验和一次修订后复测。试验针对剧本文本，片长为估算。

v1.1.0 用模拟场景检查了信息揭示时机、局部改稿和所选编剧偏好的使用范围。测试只评估文字交接，未测成片质量或制作耗时。

本仓库从已验证的源码标签生成。详见[文件校验值](release-manifest.json)和 [v1.1.0 发布说明](https://github.com/jamesltr0701-cell/Playwright/releases/tag/v1.1.0)。

## 授权与署名

原创 Playwright 内容沿用 Framewright 的 [Apache License 2.0 + Commons Clause License Condition v1.0](LICENSE) 方案，属于 **source available**。再分发 Skill 时保留项目署名及适用条款，详见 [NOTICE](NOTICE)。

用 Playwright 创作剧本或影片，无须在作品中给 Tairan Li 署名。
