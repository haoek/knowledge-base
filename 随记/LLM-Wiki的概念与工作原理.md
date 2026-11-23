---
title: LLM Wiki 与知识图谱——原理、区别及 Obsidian 实践
created: 2026-11-21
tags:
  - AI知识管理
  - LLM-Wiki
  - 知识图谱
  - Obsidian
  - Markdown
status: SVG内嵌版-已核对编码
updated: 2026-11-22
---

# LLM Wiki 与知识图谱：原理、区别及 Obsidian 实践

> **一句话理解**：LLM Wiki 侧重让 AI 将零散资料持续整理为完整、可阅读、互相关联的知识页面；知识图谱侧重用明确的“概念—关系—概念”结构表达知识之间的联系。两者可以组合，但既不是同一个东西，也不是互相依赖才能使用。
>
> **阅读提示**：本文用 Git、Obsidian 和 A～G 七篇学习记录为例，先讲清实际文件是什么，再解释 Wiki、双链和知识图谱的区别。目录和代码均为教学示例，不代表用户电脑里已经存在这些文件。
>
> **配图说明**：本篇保留文字、代码与两段 Mermaid，并以可单独携带的 Base64 SVG 重画教学组件图；旧截图与外部图片链接不再作为正文依赖。

## 一、先认识基本概念

### 1. LLM 是什么？

LLM 是 **Large Language Model（大语言模型）** 的缩写。GPT、Claude 等模型可以阅读、理解、总结和生成文字。但是，**模型本身不等于能操作电脑文件的 Agent**：要自动创建和更新本地笔记，还需要 Codex、Claude Code 或其他支持文件操作的程序来执行。

### 2. Wiki 是什么？

Wiki 是一种把知识整理成一个个独立页面、并通过链接把页面连接起来的知识组织方式。维基百科是常见例子：阅读“计算机网络”条目时，可以点击其中的 DNS、IP 地址等概念，进入独立的解释页面。自己学习 Git 时，也可以从“Git pull”跳到“Git fetch”“Git merge”“Git rebase”等页面。

在浏览器展示的 Wiki 页面中，可以看到文章标题、正文，以及很多通向其他知识条目的内部链接。它并不要求每个条目本身都存为 HTML 文件。

在 Obsidian 中，多篇 Markdown 笔记可以靠内部链接构成知识网络：节点对应笔记，连接线对应笔记间的链接，而不是所有知识必须写在同一个文件中。

<img alt="Obsidian 中 Markdown 知识页面阅读示意" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iMzMyIiB2aWV3Qm94PSIwIDAgOTYwIDMzMiI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSIzMzAiIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMiIgeT0iMzgiPk1hcmtkb3duIOaWh+S7tuWcqCBPYnNpZGlhbiDkuK3mmL7npLrmiJDnn6Xor4bpobXpnaI8L3RleHQ+PHJlY3QgeD0iMzAiIHk9IjYyIiB3aWR0aD0iOTAwIiBoZWlnaHQ9IjI0NCIgcng9IjEyIiBmaWxsPSIjZmZmZmZmIiBzdHJva2U9IiNiOGM4ZGIiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSI1NiIgeT0iMTAyIj5HaXQgbWVyZ2U8L3RleHQ+PHRleHQgY2xhc3M9InR4IHAiIHg9IjU2IiB5PSIxMzkiPkdpdCBtZXJnZSDmmK8gR2l0IOS4reeUqOS6juWQiOW5tuWIhuaUr+eahOWRveS7pOOAgjwvdGV4dD48dGV4dCBjbGFzcz0idHggaCIgeD0iNTYiIHk9IjE4MiI+55u45YWz55+l6K+GPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI3MCIgeT0iMjE4Ij5HaXQg5YiG5pSvICAg4oCiICAgR2l0IHJlYmFzZTwvdGV4dD48dGV4dCBjbGFzcz0idHggc21hbGwiIHg9IjU2IiB5PSIyNzYiPuejgeebmOS4reS7jeaYryBHaXQgbWVyZ2UubWTvvJtPYnNpZGlhbiDotJ/otKPmmL7npLrmoIfpopjlkozlj6/ngrnlh7vnmoTlhoXpg6jpk77mjqXjgII8L3RleHQ+PC9zdmc+" />

*读图提示：同一个 Git merge.md 文件会显示为带标题、正文和内部链接的知识页面。*

### 3. “知识页面”究竟是什么？是 HTML 还是 MD？

**知识页面（Page）指独立的知识条目，不等于某一种文件格式。**

- 在传统网站里，Wiki 页面通常通过浏览器以 HTML 形式显示。
- 在 Obsidian 里，一个 `.md` 文件就可以成为一个知识页面，如 `Git pull.md`。
- 有的网站把页面存进数据库，浏览时再生成 HTML；也可以将 Markdown 渲染为 HTML。

因此，**“页面”是逻辑概念，“`.md`/`.html`/数据库记录”是存储或展示方式。** 在本文讨论的文件式 LLM Wiki 中，可以直接把一个知识页面理解为一篇 Markdown 笔记。

例如电脑中保存的是 `Git merge.md`，内容包括 `# Git merge` 和 `[[Git分支]]`。Obsidian 打开后会把标题排版、把内部链接显示成可以点击的文字，但文件本身仍然是 `.md`。如果后来搭建网站，也可以把同一份 Markdown 渲染成浏览器看到的 HTML 页面；没有必要因此同时保存一份独立的 `.html` 原稿。**知识页面不等于 HTML 网页，也不要求使用数据库。**

| 概念 | 解释 | 例子 |
| --- | --- | --- |
| 知识内容 | 要表达的知识本身 | `git pull` 的作用 |
| 知识页面 | 承载一个知识主题的条目 | 《Git pull》 |
| Markdown 文件 | 内容的一种保存格式 | `Git pull.md` |
| HTML 页面 | 一种网页呈现形式 | 浏览器中的 Git 教程网页 |
| Obsidian | 读取、编辑、展示 Markdown 笔记的软件 | 阅读 `Git pull.md` |

### 4. LLM Wiki 不是“专门讲 LLM 的百科”

这里的 LLM Wiki 指**让大语言模型或 Agent 帮助构建、更新和维护 Wiki 知识库的方法**：从资料中提取知识、整理成页面、建立链接、更新旧页面并检查问题。它不是一种唯一的文件格式，也不是一个必须安装的特定软件。

普通 Wiki 多由人编写文章、分门别类、添加链接、修订过时内容；文件式 LLM Wiki 则让 AI Agent 承担这些维护操作。**但“让 AI 自动写页面”并不等于“创建一次总结就结束”**：把新资料与既有知识融合，并持续维护，是此处讨论的重点。

### 5. LLM Wiki 是一种方法，还是某个可以安装的软件？

必须区分**设计思路**和**具体实现**。Karpathy 的 `llm-wiki.md` 是描述系统怎样组织原始资料、知识页面与 AI 维护工作的设计说明；它本身不是安装后就能直接使用的完整应用。可以用 Codex 等 Agent，配合本地 Markdown 文件与规则自行实现，也有开发者做出专门的软件或插件。

原会话举过两个具体项目作为例子：

- [Microsoft LLM Wiki（GitHub）](https://github.com/microsoft/llmwiki)：作为 VS Code 扩展方向的实例，说明 Wiki 可以直接在编辑器环境里使用，而不一定要先开发一个 HTML 网站。原回答旁曾展示项目界面图片；本轮在官方 README 找到 `docs/images/interface.png`，但缺少原回答单图地址，无法确认是不是同一张，因此未归档该候选图。
- [Karpathy LLM Wiki 的 Obsidian 相关实现介绍](https://llmwiki.greenerai.top/about/)：作为基于 Obsidian 的实现例子，说明 Markdown 和笔记软件也可以承担知识浏览的角色。原回答旁曾展示项目界面图片；本轮在插件项目仓库找到 `docs/assets/command-panel.png`，但未取得原回答的准确单图引用，无法证明是同一张，因此未归档该候选图。

这里列出的是原会话中的实例和链接，不保证各项目现在的功能、维护状态没有变化。无论采用哪种工具，都应记住：**LLM Wiki 不是某个特定插件的专有文件格式。**

## 二、为什么有 LLM Wiki：从“回答一次”到“积累知识”

例如你问：“为什么 `git pull` 可能出现冲突？”

普通的检索式问答（常使用 RAG，即“检索增强生成”）可能先找到几篇笔记，再让模型根据材料回答。这是“先查资料再回答”。**仅靠这个基本流程，并不保证本次新总结出来的知识会保存回知识库。** 某些 RAG 产品也具备写回和自动整理功能，不能笼统地说所有 RAG 都不会保存。

典型的 RAG 流程是：先提出问题，再检索相关资料，最后由 LLM 阅读材料生成回答。

<img alt="RAG 提问检索生成回答流程" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iNDIwIiB2aWV3Qm94PSIwIDAgOTYwIDQyMCI+CiAgPGRlZnM+CiAgICA8c3R5bGU+CiAgICAgIC50e2ZvbnQtZmFtaWx5OiJOb3RvIFNhbnMgU0MiLCJNaWNyb3NvZnQgWWFIZWkiLHNhbnMtc2VyaWY7IGZpbGw6IzIyMn0KICAgICAgLnRpdGxle2ZvbnQtc2l6ZToyMHB4O2ZvbnQtd2VpZ2h0OjcwMH0KICAgICAgLmh7Zm9udC1zaXplOjE4cHg7Zm9udC13ZWlnaHQ6NzAwfQogICAgICAuYntmb250LXNpemU6MTRweH0KICAgICAgLnNtYWxse2ZvbnQtc2l6ZToxM3B4O2ZpbGw6IzY2Nn0KICAgICAgLmNhcmR7ZmlsbDojZmFmYWZhO3N0cm9rZTojZGRkfQogICAgICAuYXJyb3d7c3Ryb2tlOiM2NjY7c3Ryb2tlLXdpZHRoOjIuMjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI20pfQogICAgPC9zdHlsZT4KICAgIDxtYXJrZXIgaWQ9Im0iIG1hcmtlcldpZHRoPSI4IiBtYXJrZXJIZWlnaHQ9IjgiIHJlZlg9IjciIHJlZlk9IjQiIG9yaWVudD0iYXV0byI+CiAgICAgIDxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IHoiIGZpbGw9IiM2NjYiLz4KICAgIDwvbWFya2VyPgogIDwvZGVmcz4KICA8cmVjdCB4PSIxIiB5PSIxIiB3aWR0aD0iOTU4IiBoZWlnaHQ9IjQxOCIgcng9IjE4IiByeT0iMTgiIGZpbGw9IiNmZmYiIHN0cm9rZT0iI2RkZCIvPgogIDx0ZXh0IHg9IjM2IiB5PSI0MCIgY2xhc3M9InQgdGl0bGUiPlJBRyDpl67nrZTkuI7mo4DntKLmtYHnqIvnpLrmhI88L3RleHQ+CiAgPHRleHQgeD0iMzYiIHk9IjY2IiBjbGFzcz0idCBzbWFsbCI+5LuO5LiK5b6A5LiL55yL77ya5YWI5o+Q6Zeu77yM5YaN5qOA57Si55u45YWz56yU6K6w77yM5pyA5ZCO55SxIExMTSDpmIXor7vlhoXlrrnlubbnlJ/miJDlm57nrZTjgII8L3RleHQ+CgogIDxyZWN0IHg9IjI4IiB5PSI4OCIgd2lkdGg9IjkwNCIgaGVpZ2h0PSI4MiIgcng9IjE2IiBjbGFzcz0iY2FyZCIvPgogIDx0ZXh0IHg9IjQ4MCIgeT0iMTI0IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBjbGFzcz0idCBoIj7kvaDlkJEgQUkg5o+Q5Ye66Zeu6aKYPC90ZXh0PgogIDx0ZXh0IHg9IjQ4MCIgeT0iMTQ4IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBjbGFzcz0idCBiIj7kuLrku4DkuYggZ2l0IHB1bGwg5Y+v6IO95Lqn55Sf5Yay56qB77yfPC90ZXh0PgogIDxwYXRoIGQ9Ik00ODAgMTc0IEw0ODAgMjA2IiBjbGFzcz0iYXJyb3ciLz4KCiAgPHJlY3QgeD0iMjgiIHk9IjIyMCIgd2lkdGg9IjkwNCIgaGVpZ2h0PSI4MiIgcng9IjE2IiBjbGFzcz0iY2FyZCIvPgogIDx0ZXh0IHg9IjQ4MCIgeT0iMjU2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBjbGFzcz0idCBoIj7mo4DntKLns7vnu5/mn6Xmib7nm7jlhbPnrJTorrA8L3RleHQ+CiAgPHRleHQgeD0iNDgwIiB5PSIyODAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGNsYXNzPSJ0IGIiPuaJvuWIsCBHaXQg5YiG5pSv44CBbWVyZ2XjgIFwdWxsIOeahOebuOWFs+WGheWuuTwvdGV4dD4KICA8cGF0aCBkPSJNNDgwIDMwNiBMNDgwIDMzOCIgY2xhc3M9ImFycm93Ii8+CgogIDxyZWN0IHg9IjI4IiB5PSIzNTAiIHdpZHRoPSI5MDQiIGhlaWdodD0iNTYiIHJ4PSIxNiIgY2xhc3M9ImNhcmQiLz4KICA8dGV4dCB4PSI0ODAiIHk9IjM4MCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgY2xhc3M9InQgaCI+TExNIOmYheivu+aJvuWIsOeahOWGheWuueW5tueUn+aIkOWbnuetlDwvdGV4dD4KICA8dGV4dCB4PSI0ODAiIHk9IjQwMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgY2xhc3M9InQgc21hbGwiPuino+mHiuWGsueqgeeahOS6p+eUn+adoeS7tuWSjOino+WGs+aWueazlTwvdGV4dD4KPC9zdmc+" />

*读图提示：从上往下看，先提问，再查找相关笔记，最后生成回答。仅仅回答并不等于自动更新 Wiki。*

LLM Wiki 更强调：读完 A～G 多篇笔记后，AI 不止回答问题，还可以更新一篇长期存在的《Git pull.md》，把新理解和其他知识点的关联保存下来。之后再读该页面，可以继承这些已经整理好的成果。

LLM Wiki 可以把 Git 学习资料整理成「基础知识」「分支管理」「远程仓库」等分类，每个分类下放独立知识页面，再用内部链接关联。

<img alt="Git Wiki 分组知识目录" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NDAiIGhlaWdodD0iNTYwIiB2aWV3Qm94PSIwIDAgOTQwIDU2MCI+CiAgPGRlZnM+CiAgICA8c3R5bGU+CiAgICAgIC50e2ZvbnQtZmFtaWx5OiJOb3RvIFNhbnMgU0MiLCJNaWNyb3NvZnQgWWFIZWkiLHNhbnMtc2VyaWY7IGZpbGw6IzIyMn0KICAgICAgLnRpdGxle2ZvbnQtc2l6ZToyMHB4O2ZvbnQtd2VpZ2h0OjcwMH0KICAgICAgLmh7Zm9udC1zaXplOjE4cHg7Zm9udC13ZWlnaHQ6NzAwfQogICAgICAuYntmb250LXNpemU6MTRweH0KICAgICAgLnNtYWxse2ZvbnQtc2l6ZToxM3B4O2ZpbGw6IzY2Nn0KICAgICAgLmNhcmR7ZmlsbDojZjdmN2Y3O3N0cm9rZTojZGRkfQogICAgICAuc2Vwe3N0cm9rZTojZTNlM2UzfQogICAgPC9zdHlsZT4KICA8L2RlZnM+CiAgPHJlY3QgeD0iMSIgeT0iMSIgd2lkdGg9IjkzOCIgaGVpZ2h0PSI1NTgiIHJ4PSIxOCIgcnk9IjE4IiBmaWxsPSIjZmZmIiBzdHJva2U9IiNkZGQiLz4KICA8dGV4dCB4PSIzMiIgeT0iNDAiIGNsYXNzPSJ0IHRpdGxlIj5HaXQg55+l6K+G5bqT56S65oSPPC90ZXh0PgogIDx0ZXh0IHg9IjgyMCIgeT0iNDAiIGNsYXNzPSJ0IHNtYWxsIj7npLrmhI88L3RleHQ+CiAgPHJlY3QgeD0iMjgiIHk9IjU2IiB3aWR0aD0iODg0IiBoZWlnaHQ9IjQ2MCIgcng9IjE0IiBjbGFzcz0iY2FyZCIvPgoKICA8dGV4dCB4PSI0NiIgeT0iOTIiIGNsYXNzPSJ0IGgiPvCfk4Eg5Z+656GA55+l6K+GPC90ZXh0PgogIDx0ZXh0IHg9Ijc0IiB5PSIxMzAiIGNsYXNzPSJ0IGIiPvCfk4QgR2l0IOaYr+S7gOS5iDwvdGV4dD4KICA8dGV4dCB4PSI3NCIgeT0iMTY4IiBjbGFzcz0idCBiIj7wn5OEIEdpdCDmj5DkuqQgY29tbWl0PC90ZXh0PgogIDxsaW5lIHgxPSI0MiIgeTE9IjE5MiIgeDI9Ijg5OCIgeTI9IjE5MiIgY2xhc3M9InNlcCIvPgoKICA8dGV4dCB4PSI0NiIgeT0iMjM2IiBjbGFzcz0idCBoIj7wn5OBIOWIhuaUr+euoeeQhjwvdGV4dD4KICA8dGV4dCB4PSI3NCIgeT0iMjc0IiBjbGFzcz0idCBiIj7wn5OEIEdpdCDliIbmlK88L3RleHQ+CiAgPHRleHQgeD0iNzQiIHk9IjMxMiIgY2xhc3M9InQgYiI+8J+ThCBHaXQgbWVyZ2U8L3RleHQ+CiAgPHRleHQgeD0iNzQiIHk9IjM1MCIgY2xhc3M9InQgYiI+8J+ThCBHaXQgcmViYXNlPC90ZXh0PgogIDxsaW5lIHgxPSI0MiIgeTE9IjM3NCIgeDI9Ijg5OCIgeTI9IjM3NCIgY2xhc3M9InNlcCIvPgoKICA8dGV4dCB4PSI0NiIgeT0iNDE4IiBjbGFzcz0idCBoIj7wn5OBIOi/nOeoi+S7k+W6kzwvdGV4dD4KICA8dGV4dCB4PSI3NCIgeT0iNDU2IiBjbGFzcz0idCBiIj7wn5OEIEdpdCBmZXRjaDwvdGV4dD4KICA8dGV4dCB4PSI3NCIgeT0iNDk0IiBjbGFzcz0idCBiIj7wn5OEIEdpdCBwdWxsIOS4juWQiOW5tuWGsueqgTwvdGV4dD4KCiAgPHRleHQgeD0iMzYiIHk9IjU0MCIgY2xhc3M9InQgc21hbGwiPuKGlyDnm7jlhbPpobXpnaLpgJrov4fpk77mjqXnm7jkupLov57mjqU8L3RleHQ+Cjwvc3ZnPg==" />

*读图提示：先看「基础知识、分支管理、远程仓库」三个分组，再看各组的 Markdown 知识页面。*

**主要区别**：

- 问答：这次把问题讲清楚。
- 知识维护：把经过核对、整理的知识长期保留下来，持续修订。

AI 可能写错，所以“写入 Wiki”不等于“事实已经验证”。重要结论仍需核对资料来源。

## 三、LLM Wiki 的三部分：原始资料、Wiki、维护规则

以下是便于理解的一种文件式架构：

```text
LLM-Wiki/
├── raw/               # 第一层：原始资料，供 AI 读取、追溯
│   ├── A.md
│   └── B.md
├── wiki/              # 第二层：AI 整理后的知识页面
│   ├── index.md       # 导航和目录
│   ├── Git分支.md
│   ├── Git pull.md
│   └── log.md         # 维护记录（按需）
└── AGENTS.md          # 第三部分：Agent 工作规则（示例）
```

> 以上仅为一种实施布局。实际也可以在一个 Obsidian 库中把 `Git学习记录/` 作为原始资料、`LLM-Wiki/` 作为整理层；不是必须存在一个名为 `raw` 的目录。

三层结构的含义是：Raw Sources 保存原始资料，Wiki 保存 AI 整理后的知识页面，Schema / AGENTS.md 等规则约束 AI 的维护方式。

<img alt="LLM Wiki 三层架构图" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iNDgwIiB2aWV3Qm94PSIwIDAgOTYwIDQ4MCI+CiAgPGRlZnM+CiAgICA8c3R5bGU+CiAgICAgIC50e2ZvbnQtZmFtaWx5OiJOb3RvIFNhbnMgU0MiLCJNaWNyb3NvZnQgWWFIZWkiLHNhbnMtc2VyaWY7IGZpbGw6IzIyMn0KICAgICAgLnRpdGxle2ZvbnQtc2l6ZToyMHB4O2ZvbnQtd2VpZ2h0OjcwMH0KICAgICAgLmh7Zm9udC1zaXplOjE2cHg7Zm9udC13ZWlnaHQ6NzAwfQogICAgICAuYntmb250LXNpemU6MTRweH0KICAgICAgLnNtYWxse2ZvbnQtc2l6ZToxM3B4O2ZpbGw6IzU1NX0KICAgICAgLmJveDF7ZmlsbDojZWVmNGZmO3N0cm9rZTojOGJiM2ZmO3N0cm9rZS13aWR0aDoyfQogICAgICAuYm94MntmaWxsOiNlZWZhZjM7c3Ryb2tlOiM4OWQzYTU7c3Ryb2tlLXdpZHRoOjJ9CiAgICAgIC5ib3gze2ZpbGw6I2Y2ZWZmZjtzdHJva2U6I2M1YTVmNztzdHJva2Utd2lkdGg6Mn0KICAgICAgLmFycm93e3N0cm9rZTojNjY2O3N0cm9rZS13aWR0aDoyLjI7ZmlsbDpub25lO21hcmtlci1lbmQ6dXJsKCNtKX0KICAgIDwvc3R5bGU+CiAgICA8bWFya2VyIGlkPSJtIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPgogICAgICA8cGF0aCBkPSJNMCwwIEw4LDQgTDAsOCB6IiBmaWxsPSIjNjY2Ii8+CiAgICA8L21hcmtlcj4KICA8L2RlZnM+CiAgPHJlY3QgeD0iMSIgeT0iMSIgd2lkdGg9Ijk1OCIgaGVpZ2h0PSI0NzgiIHJ4PSIxOCIgcnk9IjE4IiBmaWxsPSIjZmJmYmZiIiBzdHJva2U9IiNkZGQiLz4KICA8dGV4dCB4PSIzNiIgeT0iNDAiIGNsYXNzPSJ0IHRpdGxlIj5MTE0gV2lraSDnmoTkuInlsYLnu5PmnoQ8L3RleHQ+CiAgPHRleHQgeD0iMzYiIHk9IjY4IiBjbGFzcz0idCBzbWFsbCI+5LuO5LiK5b6A5LiL55yL77ya5Y6f5aeL6LWE5paZ5L6b6K+75Y+W77yMQUkg5Zyo5Lit6Ze05bGC5pW055CG55+l6K+G77yM5pyA5LiL5bGC6KeE5YiZ57qm5p2fIEFJIOWmguS9lee7tOaKpOefpeivhuW6k+OAgjwvdGV4dD4KICA8cmVjdCB4PSIzNiIgeT0iODgiIHdpZHRoPSI4ODgiIGhlaWdodD0iOTIiIHJ4PSIxNiIgY2xhc3M9ImJveDEiLz4KICA8dGV4dCB4PSI1NCIgeT0iMTI2IiBjbGFzcz0idCBoIj7nrKzkuIDlsYLvvJpSYXcgU291cmNlc++8iOWOn+Wni+i1hOaWme+8iTwvdGV4dD4KICA8dGV4dCB4PSI1NCIgeT0iMTU0IiBjbGFzcz0idCBiIj7kvaDnmoTmlofnq6DjgIHlrabkuaDnrJTorrDjgIFQREbjgIHnvZHpobXlhoXlrrnnrYk8L3RleHQ+CiAgPHRleHQgeD0iNTQiIHk9IjE3NiIgY2xhc3M9InQgc21hbGwiPueUseS6uuaPkOS+m++8jEFJIOWPquivu+WPlu+8jOS4jemaj+aEj+S/ruaUuTwvdGV4dD4KICA8cGF0aCBkPSJNNDgwIDE4OCBMNDgwIDIyNCIgY2xhc3M9ImFycm93Ii8+CiAgPHJlY3QgeD0iMzYiIHk9IjIzMCIgd2lkdGg9Ijg4OCIgaGVpZ2h0PSI5MiIgcng9IjE2IiBjbGFzcz0iYm94MiIvPgogIDx0ZXh0IHg9IjU0IiB5PSIyNjgiIGNsYXNzPSJ0IGgiPuesrOS6jOWxgu+8mldpa2nvvIjmlbTnkIblkI7nmoTnn6Xor4blupPvvIk8L3RleHQ+CiAgPHRleHQgeD0iNTQiIHk9IjI5NiIgY2xhc3M9InQgYiI+QUkg5Yib5bu655qE55+l6K+G6aG16Z2i44CB5YiG57G744CB5oC757uT5ZKM5YWz6IGU6ZO+5o6lPC90ZXh0PgogIDx0ZXh0IHg9IjU0IiB5PSIzMTgiIGNsYXNzPSJ0IHNtYWxsIj7nlLEgQUkg6LSf6LSj57u05oqk77yM5Y+v5LiN5pat5pu05pawPC90ZXh0PgogIDxwYXRoIGQ9Ik00ODAgMzI2IEw0ODAgMzYyIiBjbGFzcz0iYXJyb3ciLz4KICA8cGF0aCBkPSJNNTEwIDM2MiBMNTEwIDMyNiIgY2xhc3M9ImFycm93Ii8+CiAgPHJlY3QgeD0iMzYiIHk9IjM3MiIgd2lkdGg9Ijg4OCIgaGVpZ2h0PSI5MiIgcng9IjE2IiBjbGFzcz0iYm94MyIvPgogIDx0ZXh0IHg9IjU0IiB5PSI0MTAiIGNsYXNzPSJ0IGgiPuesrOS4ieWxgu+8mlNjaGVtYe+8iOinhOWIme+8iTwvdGV4dD4KICA8dGV4dCB4PSI1NCIgeT0iNDM4IiBjbGFzcz0idCBiIj7kvovlpoIgQUdFTlRTLm1k44CBQ0xBVURFLm1kPC90ZXh0PgogIDx0ZXh0IHg9IjMzMCIgeT0iNDM4IiBjbGFzcz0idCBzbWFsbCI+6KeE5a6aIEFJIOWmguS9leaVtOeQhuOAgeWIhuexu+OAgeW8leeUqOWSjOabtOaWsOefpeivhjwvdGV4dD4KPC9zdmc+" />

*读图提示：从上到下是 Raw Sources、Wiki、Schema；资料提供知识依据，规则约束 AI 如何维护 Wiki。*

### 1. 原始资料层（Raw Sources）

它保存的是“学习时最初记录了什么”，可以是 Markdown、PDF、网页摘录、文章或其他资料。原文可能有疑问、错误理解、重复内容或者尚未成体系的笔记。

例如你最初写：

```markdown
# 今天学习 git pull
我以为 git pull 是直接把远程代码覆盖到本地。
我还不明白它与 git fetch 有什么区别。
```

这是很有价值的学习过程记录，但未必是准确、完整的教材。为保持可追溯性，可以将这类资料规定为**只读**，让 AI 在 Wiki 层纠正并补充内容，而不是悄悄改掉原始记录。

### 2. Wiki 知识整理层

它保存的是“AI 综合资料后形成怎样的系统化知识”。在 Obsidian 场景中，通常是另一组 `.md` 文件，按知识点组织，彼此通过链接联系。**不仅仅是给原文件添加双链**。

具体来说，第二层 `wiki/` 就是一个**普通文件夹**：`Git分支.md`、`Git pull.md` 是实际文件，`index.md` 用于导航，`log.md` 可记录修改情况。所谓“分类”可以只是子文件夹，也可以是 `index.md` 中按主题排出的目录，不需要先开发 HTML 网站或特殊数据库。

`index.md` 像教材目录，先告诉 AI 或读者每篇文章讲什么；`log.md` 像维护记录，写下何时导入哪些资料、调整了哪些知识页面。但维护日志不等同于 Git 的完整版本历史，需要回滚时仍应依靠 Git 或备份。

例如 `wiki/Git pull.md`：

```markdown
# Git pull

## 是什么
`git pull` 会获取远程更新，并按照配置整合到本地分支。

## 工作流程
1. 获取远程更新：通常先进行 `fetch`。
2. 整合更新：根据配置执行 `merge` 或 `rebase` 等操作。

## 关联知识
- [[Git fetch]]
- [[Git merge]]
- [[Git rebase]]

## 来源
- 原始学习记录 D、E、F、G（实际使用时写可定位的文件链接）
```

这篇内容可能来自多篇原始笔记，且可以在今后新资料进入时被更新。

### 3. 规则部分（Schema / AGENTS.md 等）

规则用来告诉 Agent 怎样维护 Wiki，例如：

- 原始资料默认只读；不要擅自覆盖用户的学习记录。
- 优先更新已有相关页面，避免重复创建。
- 术语先通俗解释，再举开发实例。
- 重要结论标记来源，不确定的内容不要编造成事实。
- 合并或大幅修改前保留可回滚的版本。
- 根据 Obsidian 既有链接规范建立双链，避免断链。

`AGENTS.md` 是文本规则文件，并不是自动执行规则的程序；Agent 必须实际读取并遵守它。不同文件夹可能有不同层级的规则。**只创建 AGENTS.md，并不能保证 AI 百分之百按规则操作。**应分别检查：规则文件是否存在、Agent 是否真正加载规则、实际修改是否遵守规则；最好进一步核对原始文件是否被误改、内部链接是否有效、来源和修改记录是否正确。本文的云端未完成稿不代表已经核对 Windows 本机的 `AGENTS.md`。

### 4. AI 维护 Wiki 的三种主要操作：Ingest、Query、Lint

在 Karpathy 的原始设计中，维护过程通常可以区分为三种操作。这些是工作的类型，**不是说 AI 每时每刻都会自动执行**。触发时机取决于具体实现或你给 Agent 的任务。

| 操作 | 通俗理解 | Git 学习记录中的例子 |
| --- | --- | --- |
| **Ingest（导入整理）** | 把新资料读进来、提炼后更新知识库 | 读取 `H.md`，补充《Git合并冲突.md》，必要时更新目录和链接 |
| **Query（查询）** | 根据知识库回答问题 | 查询 `git fetch` 和 `git pull` 的区别，阅读相关 Markdown 后解答 |
| **Lint（检查）** | 找出知识库中的质量问题 | 查找重复的 merge 文章、失效双链、互相冲突或可能过时的结论 |

Query 产生的新理解是否写回 Wiki，也需要明确规则；仅仅询问 AI 不保证知识自动保存。Lint 能发现疑似问题，但 AI 的判断不一定正确，关键修订仍应核对。

## 四、使用 A～G 七篇 Git 学习记录，完整走一次

### 1. 你的原始目录

```text
C:\学习笔记\obsidian知识库\
└── Git学习记录\
    ├── A.md  # Git是什么
    ├── B.md  # Git分支
    ├── C.md  # Git commit
    ├── D.md  # Git fetch / pull
    ├── E.md  # Git merge / 冲突
    ├── F.md  # Git rebase
    └── G.md  # 实际开发中遇到的冲突
```

A～G 是原始资料。它们可以具有已有的双链，但**是否含双链并不决定它们是不是“原始资料层”**。

<img alt="原始 Git 笔记与 AI 整理 Wiki 页面对比" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iNDUyIiB2aWV3Qm94PSIwIDAgOTYwIDQ1MiI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSI0NTAiIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMiIgeT0iMzgiPuWOn+Wni+WtpuS5oOiusOW9lSDiiaAgV2lraSDkuLvpopjpobXpnaI8L3RleHQ+PHJlY3QgeD0iMzAiIHk9IjY4IiB3aWR0aD0iMzk0IiBoZWlnaHQ9IjMzNCIgcng9IjEyIiBmaWxsPSIjZWRmNWZmIiBzdHJva2U9IiM5Y2JlZTkiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHJlY3QgeD0iNTM2IiB5PSI2OCIgd2lkdGg9IjM5NCIgaGVpZ2h0PSIzMzQiIHJ4PSIxMiIgZmlsbD0iI2VmZjlmMSIgc3Ryb2tlPSIjOWZjZWE1IiBzdHJva2Utd2lkdGg9IjEuNSIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSI1MCIgeT0iMTAzIj7ljp/lp4votYTmlpnvvJpB772eRyDkuIPnr4fnrJTorrA8L3RleHQ+PHRleHQgY2xhc3M9InR4IGgiIHg9IjU1OCIgeT0iMTAzIj7mlbTnkIbnu5PmnpzvvJrmjInnn6Xor4bngrnph43mlrDnvJblhpk8L3RleHQ+PHRleHQgY2xhc3M9InR4IHAiIHg9IjU1IiB5PSIxMzIiPkEubWTvvJpHaXQg5piv5LuA5LmIPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NSIgeT0iMTY4Ij5CLm1k77ya5YiG5pSvPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NSIgeT0iMjA0Ij5DLm1k77ya5o+Q5LqkPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NSIgeT0iMjQwIj5ELm1k77yaZmV0Y2ggLyBwdWxsPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NSIgeT0iMjc2Ij5FLm1k77yabWVyZ2Ug5Yay56qBPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NSIgeT0iMzEyIj5GLm1k77yacmViYXNlPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NSIgeT0iMzQ4Ij5HLm1k77ya5a6e6ZmF5pWF6ZqcPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NjAiIHk9IjEzMiI+R2l0IOWfuuehgC5tZDwvdGV4dD48dGV4dCBjbGFzcz0idHggcCIgeD0iNTYwIiB5PSIxNjQiPkdpdCDliIbmlK8ubWQ8L3RleHQ+PHRleHQgY2xhc3M9InR4IHAiIHg9IjU2MCIgeT0iMTk2Ij5HaXQg5o+Q5LqkLm1kPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NjAiIHk9IjIyOCI+R2l0IGZldGNoLm1kPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NjAiIHk9IjI2MCI+R2l0IHB1bGwubWQ8L3RleHQ+PHRleHQgY2xhc3M9InR4IHAiIHg9IjU2MCIgeT0iMjkyIj5HaXQgbWVyZ2UubWQ8L3RleHQ+PHRleHQgY2xhc3M9InR4IHAiIHg9IjU2MCIgeT0iMzI0Ij5HaXQgcmViYXNlLm1kPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI1NjAiIHk9IjM1NiI+R2l0IOWQiOW5tuWGsueqgS5tZDwvdGV4dD48cGF0aCBkPSJNNDMwIDIyMCBMNTI4IDIyMCIgY2xhc3M9ImxpbmUiLz48dGV4dCBjbGFzcz0idHggc21hbGwiIHg9IjQ0MiIgeT0iMjAyIj5BSSDmlbTnkIY8L3RleHQ+PHRleHQgY2xhc3M9InR4IHNtYWxsIiB4PSI0OCIgeT0iNDI2Ij7otYTmlpnku4XnlKjkuo7pmIXor7vlkozov73muq/vvIzkuI3lv4XpgJDnr4flpI3liLbjgII8L3RleHQ+PHRleHQgY2xhc3M9InR4IHNtYWxsIiB4PSI1NTIiIHk9IjQyNiI+5aSa56+H5Y6f5paH5Y+v5ZCI5oiQ5LiA56+HIFdpa2nvvIzkuZ/lj6/mi4bliIbjgII8L3RleHQ+PC9zdmc+" />

*读图提示：从左看 A～G 学习记录，再沿箭头看右侧按知识点重组的页面；两边不必一一对应。*

### 2. AI 整理的结果不是 A～G 的机械复制

例如：

```text
Git学习记录/
├── A.md
├── B.md
├── C.md
├── D.md
├── E.md
├── F.md
├── G.md
└── wiki/
    ├── index.md
    ├── Git基础.md
    ├── Git分支.md
    ├── Git提交.md
    ├── Git fetch.md
    ├── Git pull.md
    ├── Git merge.md
    ├── Git rebase.md
    └── Git合并冲突.md
```

此处七篇原始笔记对应八篇主题笔记，仅作演示，**数量不必一一对应**，也没有必要把整个 Obsidian 仓库克隆一份才开始整理：

- 一篇原始笔记可能包含多个知识点，所以拆成多篇 Wiki 页面。
- 多篇原始笔记可能反复谈到同一知识点，所以合成一篇 Wiki 页面。
- 原始笔记中错误或未解决的疑问可以经核对，在 Wiki 页面中纠正、解释。

例如《Git pull.md》可能融合 D 的命令说明、E 的合并冲突、F 的 rebase 和 G 的真实案例。

### 3. 双链添加在何处？

在上述方案里，新增关联通常写入 **Wiki 层**的 `Git pull.md`：

```markdown
相关知识：
- [[Git fetch]]
- [[Git merge]]
- [[Git rebase]]
```

而不是必须回头修改原始 `D.md`。Obsidian 会自动提供反向链接视图：`Git pull.md` 链接了 `Git merge.md`，即使后者没有添加反向文字链接，也能在反向链接面板中看到引用。

特别注意：**双链不是 LLM Wiki 的全部**。双链只说明文章之间有链接，LLM Wiki 还强调抽取知识、整理重复内容、纠正错误、维护文章及其来源。

例如，仅把 `D.md` 里的文字 `git merge` 改成 `[[Git merge]]`，并没有解决“为什么 pull 会发生冲突”这个学习疑问；而一篇真正整理后的《Git pull.md》，会把 D 中的提问与 E 的合并说明、F 的 rebase 解释、G 的真实冲突案例合在恰当的位置，用连贯的文字讲明白。

通过下面的关系图可以看到 `git pull` 与 `fetch`、`merge` 和 `rebase` 的联系。

<img alt="Git pull 与 fetch merge rebase 的关联" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iMzc1IiB2aWV3Qm94PSIwIDAgOTYwIDM3NSI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSIzNzMiIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMCIgeT0iMzgiPkdpdCBwdWxsIOS4juebuOWFs+WRveS7pOeahOefpeivhuiBlOezuzwvdGV4dD48cmVjdCB4PSIzODAiIHk9IjY1IiB3aWR0aD0iMjAwIiBoZWlnaHQ9IjY0IiByeD0iMTIiIGZpbGw9IiNkYmVhZmQiIHN0cm9rZT0iIzZkOWNkNiIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggaCIgeD0iNDgwIiB5PSIxMDQiIHRleHQtYW5jaG9yPSJtaWRkbGUiPmdpdCBwdWxsPC90ZXh0PjxyZWN0IHg9IjQwIiB5PSIyMzgiIHdpZHRoPSIyMDUiIGhlaWdodD0iNjIiIHJ4PSIxMiIgZmlsbD0iI2VmZjZmZiIgc3Ryb2tlPSIjYWFjOGU3IiBzdHJva2Utd2lkdGg9IjEuNSIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSIxNDIiIHk9IjI3NSIgdGV4dC1hbmNob3I9Im1pZGRsZSI+Z2l0IGZldGNoPC90ZXh0PjxyZWN0IHg9IjM3NSIgeT0iMjM4IiB3aWR0aD0iMjA1IiBoZWlnaHQ9IjYyIiByeD0iMTIiIGZpbGw9IiNlZmY2ZmYiIHN0cm9rZT0iI2FhYzhlNyIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggaCIgeD0iNDc3IiB5PSIyNzUiIHRleHQtYW5jaG9yPSJtaWRkbGUiPmdpdCBtZXJnZTwvdGV4dD48cmVjdCB4PSI3MTAiIHk9IjIzOCIgd2lkdGg9IjIwNSIgaGVpZ2h0PSI2MiIgcng9IjEyIiBmaWxsPSIjZWZmNmZmIiBzdHJva2U9IiNhYWM4ZTciIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IGgiIHg9IjgxMiIgeT0iMjc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5naXQgcmViYXNlPC90ZXh0PjxwYXRoIGQ9Ik00ODAgMTMwIEwxNDIgMjMzIiBjbGFzcz0ibGluZSIvPjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iMjA1IiB5PSIxNzgiIHRleHQtYW5jaG9yPSJtaWRkbGUiPuWFiOaJp+ihjDwvdGV4dD48cGF0aCBkPSJNNDgwIDEzMCBMNDc3IDIzMyIgY2xhc3M9ImxpbmUiLz48dGV4dCBjbGFzcz0idHggc21hbGwiIHg9IjQ4NSIgeT0iMTc4IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj7lj6/kvb/nlKg8L3RleHQ+PHBhdGggZD0iTTQ4MCAxMzAgTDgxMiAyMzMiIGNsYXNzPSJsaW5lIi8+PHRleHQgY2xhc3M9InR4IHNtYWxsIiB4PSI3NDAiIHk9IjE3OCIgdGV4dC1hbmNob3I9Im1pZGRsZSI+5Y+v5L2/55SoPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iMzIiIHk9IjM1MCI+6K+05piO77ya5YWI6I635Y+W6L+c56iL5pu05paw77yM5YaN5qC55o2u6YWN572u6YCJ5oupIG1lcmdlIOaIliByZWJhc2Ug562J5pW05ZCI5pa55byP44CCPC90ZXh0Pjwvc3ZnPg==" />

*读图提示：从 Git pull 向外看，先执行 fetch，之后可根据配置使用 merge 或 rebase。*

### 4. 两种目录布局

**布局 A：同一 Obsidian 仓库内放原始记录和 AI Wiki**

```text
obsidian知识库/
├── Git学习记录/
│   ├── A.md
│   └── ...G.md
└── LLM-Wiki/
    ├── index.md
    ├── Git pull.md
    └── Git merge.md
```

优点：不必把原始资料复制一遍，Obsidian 内链方便，管理成本较低。但必须约束 Agent 只改允许修改的目录。

**布局 B：单独的 Wiki 项目，包含原始资料副本**

```text
obsidian知识库/Git学习记录/  # 用户持续编辑的原文
LLM-Wiki/
├── raw/                 # 复制/导入的原始快照
├── wiki/                # AI 整理后的页面
└── AGENTS.md
```

优点：隔离清晰，便于留存导入快照。缺点：如果原始资料变化，需要同步或重新导入，且图片等附件及路径也需要一并处理。

两种布局都是实现选择，而非 LLM Wiki 必须采用的唯一目录结构。

### 5. 后续新增 H.md 时怎么办？

假如 `H.md` 记录“解决 merge 冲突后为什么需要 `git add`”，一个合适的维护流程是：

1. 读取 H.md，保留原文。
2. 检查 `index.md`，找到现有《Git合并冲突.md》。
3. 判断已有文章是否可覆盖此知识点。
4. 更新现有页面，补充“`git add` 用于标记已解决冲突的文件”的解释。
5. 必要时更新来源、内部链接和维护日志。
6. 检查是否误改原始资料、引入重复页面或形成断链。

这一过程需要手动触发或专门的自动化程序；**放入文件不意味着 AI 一定会自行运行**。

## 五、什么是知识图谱（Knowledge Graph）？

知识图谱重点在于：**把知识中的对象，以及它们之间的具体关系，表示为计算机能够明确查询和分析的结构。**

### 1. 节点（Node）

节点代表一个事物或概念，例如 `git pull`、`git fetch`、`git merge`。在知识图谱中，一个节点**不必等于一篇 Markdown 笔记**；它可以是“Git 命令”这个概念的一条结构化数据。原会话曾用多个圆圈表示这些节点，即使这些圆圈之间暂时还没有连线，概念本身也已经可以作为独立节点存在。

<img alt="知识图谱的节点" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iNDI1IiB2aWV3Qm94PSIwIDAgOTYwIDQyNSI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSI0MjMiIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMCIgeT0iMzgiPuefpeivhuWbvuiwseeahOiKgueCue+8muavj+S4quWchuWciOS7o+ihqOS4gOS4quamguW/tTwvdGV4dD48Y2lyY2xlIGN4PSIxMjAiIGN5PSIxNTAiIHI9IjY4IiBmaWxsPSIjZTVmMGZmIiBzdHJva2U9IiM5MWI2ZTUiIHN0cm9rZS13aWR0aD0iMiIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSIxMjAiIHk9IjE1NSIgdGV4dC1hbmNob3I9Im1pZGRsZSI+Z2l0IHB1bGw8L3RleHQ+PGNpcmNsZSBjeD0iMzMwIiBjeT0iMTUwIiByPSI2OCIgZmlsbD0iI2U1ZjBmZiIgc3Ryb2tlPSIjOTFiNmU1IiBzdHJva2Utd2lkdGg9IjIiLz48dGV4dCBjbGFzcz0idHggaCIgeD0iMzMwIiB5PSIxNTUiIHRleHQtYW5jaG9yPSJtaWRkbGUiPmdpdCBmZXRjaDwvdGV4dD48Y2lyY2xlIGN4PSI1NDAiIGN5PSIxNTAiIHI9IjY4IiBmaWxsPSIjZTVmMGZmIiBzdHJva2U9IiM5MWI2ZTUiIHN0cm9rZS13aWR0aD0iMiIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSI1NDAiIHk9IjE1NSIgdGV4dC1hbmNob3I9Im1pZGRsZSI+Z2l0IG1lcmdlPC90ZXh0PjxjaXJjbGUgY3g9Ijc1MCIgY3k9IjE1MCIgcj0iNjgiIGZpbGw9IiNlNWYwZmYiIHN0cm9rZT0iIzkxYjZlNSIgc3Ryb2tlLXdpZHRoPSIyIi8+PHRleHQgY2xhc3M9InR4IGgiIHg9Ijc1MCIgeT0iMTU1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5naXQgcmViYXNlPC90ZXh0PjxjaXJjbGUgY3g9IjQzMCIgY3k9IjMwMCIgcj0iNjgiIGZpbGw9IiNlNWYwZmYiIHN0cm9rZT0iIzkxYjZlNSIgc3Ryb2tlLXdpZHRoPSIyIi8+PHRleHQgY2xhc3M9InR4IGgiIHg9IjQzMCIgeT0iMzA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj7lkIjlubblhrLnqoE8L3RleHQ+PHRleHQgY2xhc3M9InR4IHNtYWxsIiB4PSIzMCIgeT0iMzk5Ij7mraTpmLbmrrXlj6rmnInoioLngrnvvIzmsqHmnInlu7rnq4vlhbPns7vvvJvoioLngrnooajnpLrmpoLlv7XvvIzkuI3kuIDlrprmmK/kuIDnr4cgLm1kIOaWh+S7tuOAgjwvdGV4dD48L3N2Zz4=" />

*读图提示：圆圈代表知识概念，单纯有节点还没有描述它们之间的具体关系。*

### 2. 关系（Relationship / Edge）

关系表示两个概念之间“究竟是什么联系”。例如：

- `git pull` → **先执行** → `git fetch`
- `git pull` → **可使用** → `git merge`
- `git pull` → **可使用** → `git rebase`
- `git merge` → **可能出现** → `合并冲突`

这里 `git pull` 并不是每次同时进行 merge 和 rebase；后续如何整合取决于配置、选项与分支状态。这些箭头是教学概念图，并非所有 Git 执行路径的完整形式。

<img alt="知识图谱带关系类型的箭头" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iMzg5IiB2aWV3Qm94PSIwIDAgOTYwIDM4OSI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSIzODciIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMCIgeT0iMzgiPuefpeivhuWbvuiwse+8mueureWktOWQjOaXtuihqOi+vuWFs+ezu+eahOexu+WeizwvdGV4dD48cmVjdCB4PSIzODAiIHk9IjYyIiB3aWR0aD0iMjAwIiBoZWlnaHQ9IjY0IiByeD0iMTIiIGZpbGw9IiNkYmVhZmQiIHN0cm9rZT0iIzZkOWNkNiIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggaCIgeD0iNDgwIiB5PSIxMDIiIHRleHQtYW5jaG9yPSJtaWRkbGUiPmdpdCBwdWxsPC90ZXh0PjxyZWN0IHg9IjgwIiB5PSIyNDciIHdpZHRoPSIyMDAiIGhlaWdodD0iNjAiIHJ4PSIxMiIgZmlsbD0iI2VmZjVmZSIgc3Ryb2tlPSIjYTdjNGU5IiBzdHJva2Utd2lkdGg9IjEuNSIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSIxODAiIHk9IjI4MyIgdGV4dC1hbmNob3I9Im1pZGRsZSI+Z2l0IGZldGNoPC90ZXh0PjxyZWN0IHg9IjM4MCIgeT0iMjQ3IiB3aWR0aD0iMjAwIiBoZWlnaHQ9IjYwIiByeD0iMTIiIGZpbGw9IiNlZmY1ZmUiIHN0cm9rZT0iI2E3YzRlOSIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggaCIgeD0iNDgwIiB5PSIyODMiIHRleHQtYW5jaG9yPSJtaWRkbGUiPmdpdCBtZXJnZTwvdGV4dD48cmVjdCB4PSI2ODAiIHk9IjI0NyIgd2lkdGg9IjIwMCIgaGVpZ2h0PSI2MCIgcng9IjEyIiBmaWxsPSIjZWZmNWZlIiBzdHJva2U9IiNhN2M0ZTkiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IGgiIHg9Ijc4MCIgeT0iMjgzIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5naXQgcmViYXNlPC90ZXh0PjxwYXRoIGQ9Ik00ODAgMTI4IEwxODAgMjQxIiBjbGFzcz0ibGluZSIvPjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iMzEwIiB5PSIxOTIiIHRleHQtYW5jaG9yPSJtaWRkbGUiPuWFiOaJp+ihjDwvdGV4dD48cGF0aCBkPSJNNDgwIDEyOCBMNDgwIDI0MSIgY2xhc3M9ImxpbmUiLz48dGV4dCBjbGFzcz0idHggc21hbGwiIHg9IjQ5MCIgeT0iMTkyIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj7lj6/kvb/nlKg8L3RleHQ+PHBhdGggZD0iTTQ4MCAxMjggTDc4MCAyNDEiIGNsYXNzPSJsaW5lIi8+PHRleHQgY2xhc3M9InR4IHNtYWxsIiB4PSI2ODQiIHk9IjE5MiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+5Y+v5L2/55SoPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iMzAiIHk9IjM1OCI+5YWz57O75Y+v5Lul5L+d5a2Y5Li644CM5Li75L2TIOKGkiDlhbPns7sg4oaSIOWuouS9k+OAjeS4ieWFg+e7hO+8jOS+i+Wmgu+8mmdpdCBwdWxsIOKGkiDlhYjmiafooYwg4oaSIGdpdCBmZXRjaOOAgjwvdGV4dD48L3N2Zz4=" />

*读图提示：先看 Git pull，然后顺箭头看「先执行」「可使用」等关系类型。*

### 3. 属性（Property）

节点可以有进一步说明：

```text
git pull：
  类型：Git 命令
  用途：获取并整合远程更新
  所属主题：Git 远程仓库
```

### 4. 三元组（Triple）

一条知识关系经常能写成：

**主体 → 关系 → 客体**

例如：

`git pull → 先执行 → git fetch`

这叫“三元组”。它能清楚说明“git fetch 在这个知识关系中扮演什么角色”，而不是只知道 `git pull` 的笔记提过 `git fetch`。

### 5. 简化图解

```mermaid
flowchart TB
    A[git pull] -->|先执行| B[git fetch]
    A -->|可使用| C[git merge]
    A -->|可使用| D[git rebase]
    C -->|可能出现| E[合并冲突]
    D -->|可能出现| E
```

> 教学示意图：仅为展示知识关系，不是 Git 命令完整执行流程，也不是用户真实 Obsidian 图谱截图。

## 六、知识图谱的数据到底放哪里？

知识图谱不是固定文件格式，也不等于一张图片。它可以存储在 JSON、RDF、图数据库等不同系统中。**图谱的本体是节点、关系、属性等数据；我们在屏幕上看到的圆圈、箭头、连线只是把这些数据画出来的一种可视化方式。**关闭图形界面，背后的关系数据仍然存在。

### 示例 1：使用 JSON 保存简单关系

```json
{
  "nodes": [
    {"id": "pull", "name": "git pull", "type": "Git命令"},
    {"id": "fetch", "name": "git fetch", "type": "Git命令"},
    {"id": "merge", "name": "git merge", "type": "Git命令"}
  ],
  "relations": [
    {"from": "pull", "to": "fetch", "type": "先执行"},
    {"from": "pull", "to": "merge", "type": "可使用"}
  ]
}
```

这里 `nodes` 是节点列表，`relations` 是关系列表，`from` / `to` 指关系两端，`type` 表示具体关系。应用程序可以读取这些数据并显示成图。

### 示例 2：使用 Markdown 的 YAML 属性记载部分关系

```markdown
---
title: Git pull
type: Git命令
prerequisites:
  - Git分支
  - Git远程仓库
related:
  - Git fetch
  - Git merge
  - Git rebase
---

# Git pull
这里写完整教材……
```

这是建议的自定义属性格式，并不是 Obsidian 或 LLM Wiki 强制标准。`prerequisites` 表示建议先学的知识，`related` 表示相关知识。单纯添加这些字段，并不会自动变成有复杂查询能力的知识图谱；需要程序或插件处理。

### 示例 3：图数据库

当节点、关系非常多，且需要复杂的关系查询时，可以考虑 Neo4j 等图数据库。但个人初期知识库通常**没有必要一开始就引入图数据库**：先使用 Markdown、Obsidian 和能够操作文件的 Agent 就可以维护 LLM Wiki；如果以后需要查询更丰富的前置知识、依赖关系或跨领域关系，再考虑单独的结构化数据层。

## 七、LLM Wiki 与知识图谱究竟有什么区别？

| 对比 | LLM Wiki | 知识图谱 |
| --- | --- | --- |
| 主要目标 | 让 AI 整理、维护知识内容 | 明确表达和查询知识关系 |
| 核心组织单元 | 知识页面、文章、目录 | 节点、关系、属性 |
| 常见实现 | Markdown 文件、页面链接、维护规则 | JSON/RDF 数据、图数据库等 |
| 一定要用 AI 吗？ | 这里讨论的模式以 LLM 维护为核心 | 不一定，可以由程序或人工构建 |
| 适合详细讲解概念吗？ | 很适合，可以保留教学过程和案例 | 通常更适合结构化关系，需要配合文字说明 |
| 能记录关联吗？ | 可以，靠内链和结构化属性等 | 可以，而且通常明确关系类型 |
| 必须互相依赖吗？ | 不必须 | 不必须 |

一个好记的比喻：

- **LLM Wiki 像持续修订的教材/百科全书**：重点回答“这是什么，为什么，会怎么用”。
- **知识图谱像教材背后的知识关系地图**：重点回答“哪些概念相互依赖、包含、影响或相关”。

## 八、Obsidian 双链图是不是知识图谱？

### 1. Obsidian 双链如何工作？

例如在 `Git pull.md` 中写：

```markdown
- [[Git fetch]]
- [[Git merge]]
```

Obsidian 的关系图谱（Graph View）可以将两个笔记之间的链接画成线，页面也能显示反向链接。比如在《Git pull.md》里写了 `[[Git merge]]`，即使《Git merge.md》没有修改，它的反向链接面板也能显示“Git pull 链接了我”。所以“双链”的日常叫法，并不表示你必须人工同时改动两篇文件。

Obsidian Graph View 中可以出现大量笔记节点和连线。即使某些节点颜色不同、连接密集，仍不能由此断言它们之间存在「调用」「依赖」等精确语义关系。

### 2. 为什么它与典型知识图谱仍有区别？

普通双链能说明：

`Git pull.md` → **链接到** → `Git merge.md`

但**仅凭普通双链**，无法直接知道这条链接表示：

- “调用了”吗？
- “依赖于”吗？
- “与……相似”吗？
- “学习之前应先掌握”吗？

知识图谱会进一步把这类关系类型明确记录下来。

因此：Obsidian 自带关系图是一种**笔记链接网络**；从宽泛意义上可以视为一种简单的知识关联图，但它不自动等于可支持复杂关系查询的结构化知识图谱。比如 `Git pull.md → Git merge.md` 这条线只表明存在链接，并没有说明“是包含、可使用、依赖还是相似”。典型知识图谱会明确记录 `git pull → 可使用 → git merge` 这样的关系类型。通过自定义属性、插件或其他程序，可以逐渐为 Obsidian 笔记补充这些明确的关系含义。

从下方对比图看：普通双链只告诉我们两个笔记之间有链接，而知识图谱可以进一步说明链接的含义。

<img alt="普通 Obsidian 双链与知识图谱的对比" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iMzkxIiB2aWV3Qm94PSIwIDAgOTYwIDM5MSI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSIzODkiIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMCIgeT0iMzgiPuaZrumAmuWPjOmTvue9kee7nOS4jue7k+aehOWMluefpeivhuWbvuiwseeahOWMuuWIqzwvdGV4dD48cmVjdCB4PSIyNSIgeT0iNjUiIHdpZHRoPSI0MzAiIGhlaWdodD0iMjk0IiByeD0iMTIiIGZpbGw9IiNmN2Y5ZmMiIHN0cm9rZT0iI2M1ZDJlMSIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48cmVjdCB4PSI1MDUiIHk9IjY1IiB3aWR0aD0iNDMwIiBoZWlnaHQ9IjI5NCIgcng9IjEyIiBmaWxsPSIjZjFmN2ZmIiBzdHJva2U9IiNhNWMxZTYiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IGgiIHg9IjIzOCIgeT0iOTciIHRleHQtYW5jaG9yPSJtaWRkbGUiPuaZrumAmiBPYnNpZGlhbiDlj4zpk748L3RleHQ+PHRleHQgY2xhc3M9InR4IGgiIHg9IjcxNyIgeT0iOTciIHRleHQtYW5jaG9yPSJtaWRkbGUiPue7k+aehOWMluefpeivhuWFs+ezuzwvdGV4dD48cmVjdCB4PSI3NSIgeT0iMTI1IiB3aWR0aD0iMTMwIiBoZWlnaHQ9IjUzIiByeD0iMTIiIGZpbGw9IiNkYmVhZmUiIHN0cm9rZT0iIzliYmNlMCIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggcCIgeD0iMTQwIiB5PSIxNTciIHRleHQtYW5jaG9yPSJtaWRkbGUiPkdpdCBwdWxsPC90ZXh0PjxyZWN0IHg9IjI1NSIgeT0iMjcwIiB3aWR0aD0iMTMwIiBoZWlnaHQ9IjUzIiByeD0iMTIiIGZpbGw9IiNkYmVhZmUiIHN0cm9rZT0iIzliYmNlMCIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggcCIgeD0iMzIwIiB5PSIzMDIiIHRleHQtYW5jaG9yPSJtaWRkbGUiPkdpdCBtZXJnZTwvdGV4dD48cGF0aCBkPSJNMjEwIDE4MCBMMzE1IDI2MyIgY2xhc3M9ImxpbmUiLz48cmVjdCB4PSI1NTUiIHk9IjEyNSIgd2lkdGg9IjEzMCIgaGVpZ2h0PSI1MyIgcng9IjEyIiBmaWxsPSIjZGJlYWZlIiBzdHJva2U9IiM5YmJjZTAiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IHAiIHg9IjYyMCIgeT0iMTU3IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5HaXQgcHVsbDwvdGV4dD48cmVjdCB4PSI3MzUiIHk9IjI3MCIgd2lkdGg9IjEzMCIgaGVpZ2h0PSI1MyIgcng9IjEyIiBmaWxsPSIjZGJlYWZlIiBzdHJva2U9IiM5YmJjZTAiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IHAiIHg9IjgwMCIgeT0iMzAyIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5HaXQgbWVyZ2U8L3RleHQ+PHBhdGggZD0iTTY5MCAxODAgTDc5NSAyNjMiIGNsYXNzPSJsaW5lIi8+PHRleHQgY2xhc3M9InR4IHNtYWxsIiB4PSIyMzUiIHk9IjIxOCIgdGV4dC1hbmNob3I9Im1pZGRsZSI+77yI5LuF55+l6YGT5pyJ6ZO+5o6l77yJPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSI3MTEiIHk9IjIxNyIgdGV4dC1hbmNob3I9Im1pZGRsZSI+5Y+v5L2/55SoPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iMjM4IiB5PSIzNDMiIHRleHQtYW5jaG9yPSJtaWRkbGUiPue6v+ihqOekuumhtemdouS5i+mXtOaciemTvuaOpTwvdGV4dD48dGV4dCBjbGFzcz0idHggc21hbGwiIHg9IjcxNSIgeT0iMzQzIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj7nur/lkIzml7booajovr7lhbfkvZPor63kuYk8L3RleHQ+PC9zdmc+" />

*读图提示：左边只有链接，右边在相同两个概念之间明确标出了关系「可使用」。*

### 3. 一定要建立完整知识图谱吗？

**不需要。** 文件式 LLM Wiki 只用 Markdown、目录和双链也可以运行。知识图谱是可选增强层，不是硬性要求。

## 九、如何让 LLM Wiki 与知识图谱配合？

<img alt="LLM Wiki 知识图谱与学习系统组合示意" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI5NjAiIGhlaWdodD0iNTEwIiB2aWV3Qm94PSIwIDAgOTYwIDUxMCI+PGRlZnM+PHN0eWxlPi50eHtmb250LWZhbWlseToiTWljcm9zb2Z0IFlhSGVpIiwiTm90byBTYW5zIFNDIixzYW5zLXNlcmlmOyBmaWxsOiMyNTMzNGF9LnRpdGxle2ZvbnQtd2VpZ2h0OjcwMDtmb250LXNpemU6MjBweH0uaHtmb250LXNpemU6MTZweDtmb250LXdlaWdodDo3MDB9LnB7Zm9udC1zaXplOjE0cHh9LnNtYWxse2ZvbnQtc2l6ZToxMnB4O2ZpbGw6IzUzNjQ3YX0ubGluZXtzdHJva2U6Izg3OThhZDtzdHJva2Utd2lkdGg6MjtmaWxsOm5vbmU7bWFya2VyLWVuZDp1cmwoI2Fycil9LmVkZ2V7c3Ryb2tlOiM4Nzk4YWQ7c3Ryb2tlLXdpZHRoOjI7ZmlsbDpub25lfTwvc3R5bGU+PG1hcmtlciBpZD0iYXJyIiBtYXJrZXJXaWR0aD0iOCIgbWFya2VySGVpZ2h0PSI4IiByZWZYPSI3IiByZWZZPSI0IiBvcmllbnQ9ImF1dG8iPjxwYXRoIGQ9Ik0wLDAgTDgsNCBMMCw4IFoiIGZpbGw9IiM4Nzk4YWQiLz48L21hcmtlcj48L2RlZnM+PHJlY3Qgd2lkdGg9Ijk1OCIgaGVpZ2h0PSI1MDgiIHg9IjEiIHk9IjEiIHJ4PSIxOCIgZmlsbD0iI2ZjZmRmZiIgc3Ryb2tlPSIjZDllMWVhIi8+PHRleHQgY2xhc3M9InR4IHRpdGxlIiB4PSIzMCIgeT0iMzgiPkxMTSBXaWtpIOS4juefpeivhuWbvuiwseWmguS9leS4gOi1t+acjeWKoeWtpuS5oOezu+e7nzwvdGV4dD48cmVjdCB4PSIyNTIiIHk9IjYyIiB3aWR0aD0iNDU2IiBoZWlnaHQ9IjY0IiByeD0iMTIiIGZpbGw9IiNlZGY1ZmYiIHN0cm9rZT0iI2E3YzRlYSIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48dGV4dCBjbGFzcz0idHggaCIgeD0iNDgwIiB5PSIxMDEiIHRleHQtYW5jaG9yPSJtaWRkbGUiPkHvvZ5HIOWOn+Wni+WtpuS5oOeslOiusDwvdGV4dD48cGF0aCBkPSJNNDgwIDEyOCBMNDgwIDE2NyIgY2xhc3M9ImxpbmUiLz48cmVjdCB4PSIzMjIiIHk9IjE3MSIgd2lkdGg9IjMxNiIgaGVpZ2h0PSI1MyIgcng9IjEyIiBmaWxsPSIjZjVmMWZmIiBzdHJva2U9IiNiN2EyZTYiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IGgiIHg9IjQ4MCIgeT0iMjA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5BSSDpmIXor7vjgIHmoLjlr7nlubbmlbTnkIY8L3RleHQ+PHBhdGggZD0iTTQwNSAyMjQgTDIzNSAyNzAiIGNsYXNzPSJsaW5lIi8+PHBhdGggZD0iTTU1NSAyMjQgTDcyNSAyNzAiIGNsYXNzPSJsaW5lIi8+PHJlY3QgeD0iNDIiIHk9IjI3NSIgd2lkdGg9IjM5MyIgaGVpZ2h0PSIxMDUiIHJ4PSIxMiIgZmlsbD0iI2VlZjlmMCIgc3Ryb2tlPSIjOWFjZGFiIiBzdHJva2Utd2lkdGg9IjEuNSIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSIyMzgiIHk9IjMwNyIgdGV4dC1hbmNob3I9Im1pZGRsZSI+TExNIFdpa2k8L3RleHQ+PHRleHQgY2xhc3M9InR4IHAiIHg9IjIzOCIgeT0iMzM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj7lrozmlbQgTWFya2Rvd24g5pWZ5p2QPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iMjM4IiB5PSIzNTkiIHRleHQtYW5jaG9yPSJtaWRkbGUiPui0n+i0o+ivpue7huino+mHiuefpeivhueCuTwvdGV4dD48cmVjdCB4PSI1MjUiIHk9IjI3NSIgd2lkdGg9IjM5MyIgaGVpZ2h0PSIxMDUiIHJ4PSIxMiIgZmlsbD0iI2Y0ZjBmZiIgc3Ryb2tlPSIjYjZhMmRlIiBzdHJva2Utd2lkdGg9IjEuNSIvPjx0ZXh0IGNsYXNzPSJ0eCBoIiB4PSI3MjIiIHk9IjMwNyIgdGV4dC1hbmNob3I9Im1pZGRsZSI+55+l6K+G5Zu+6LCxPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBwIiB4PSI3MjIiIHk9IjMzNiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+6IqC54K544CB5YWz57O75LiO5bGe5oCnPC90ZXh0Pjx0ZXh0IGNsYXNzPSJ0eCBzbWFsbCIgeD0iNzIyIiB5PSIzNTkiIHRleHQtYW5jaG9yPSJtaWRkbGUiPui0n+i0o+ihqOekuuefpeivhuiBlOezuzwvdGV4dD48cGF0aCBkPSJNMjQwIDM4MSBMNDI1IDQyNyIgY2xhc3M9ImxpbmUiLz48cGF0aCBkPSJNNzIwIDM4MSBMNTM1IDQyNyIgY2xhc3M9ImxpbmUiLz48cmVjdCB4PSIzNjYiIHk9IjQzMCIgd2lkdGg9IjIyOCIgaGVpZ2h0PSI1NSIgcng9IjEyIiBmaWxsPSIjZmZmN2U2IiBzdHJva2U9IiNkYmMzOTEiIHN0cm9rZS13aWR0aD0iMS41Ii8+PHRleHQgY2xhc3M9InR4IGgiIHg9IjQ4MCIgeT0iNDY0IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj7lrabkuaDns7vnu5/nlYzpnaI8L3RleHQ+PC9zdmc+" />

*读图提示：从上方原始笔记向下看，AI 形成可阅读的 Wiki 教材和可查询的关系数据，两者共同服务学习界面。*

可以采用下面的分工：

```mermaid
flowchart TD
    A[A～G 七篇 Git 原始学习记录] --> B[AI 读取、核对、整理]
    B --> C[LLM Wiki: 完整 Markdown 教材]
    B --> D[知识关系数据: 节点、关系、属性]
    C <--> E[学习系统界面]
    D <--> E
```

> 教学示意图：这是推荐的可扩展方案，不代表某个现成软件已经具备所有功能。

在实际体验上：

- 阅读教材：打开《Git pull.md》，获得通俗的完整讲解。
- 查看关系：点选 `git pull` 概念，查看它与 `fetch`、`merge`、`rebase` 的关系。
- 学习路径：如果知识库明确记录“前置知识”，系统可以帮助提示先学习哪些概念。

但**知识图谱本身并不知道用户学得怎么样**。答题记录、学习进度、复习时间等，仍需要独立的数据记录。

## 十、适用于现有 Obsidian 仓库的渐进建议

### 第一阶段：优先完成可阅读的 LLM Wiki

保留原始学习记录，让 AI 在合适的目录创建或更新主题性 Markdown 教材；优先保证：

- 每篇教材内容完整、通俗，有概念解释和实际案例。
- 重复知识融合、相关知识有链接。
- 重要结论可追溯到资料，原始学习过程不被覆盖。
- 遵守目标目录实际存在的 `AGENTS.md` 等规则。

### 第二阶段：添加少量明确的结构化关系

从最有价值的关系开始，例如“前置知识”“相关知识”“属于某主题”。不需要在最初就穷举所有概念与关系种类。

### 第三阶段：当复杂查询真正需要时，再建设完整知识图谱

例如需要分析大量知识点的先修关系、计算学习路径或组织复杂跨学科查询时，再考虑单独的图谱数据层或图数据库。不要为了可视化而过度增加维护成本。

## 十一、使用时的重要注意事项

1. **保护原始资料**：明确哪些目录只读、哪些目录可改；修改前有备份或 Git 版本历史。
2. **防止 AI 产生错误关系**：新资料不一定正确，AI 推断出的关系也需要核对。
3. **维护可追溯来源**：标明 Wiki 页面参考了哪些原始记录；不要编造不存在的附件或链接。
4. **避免把两种关系混为一谈**：“文章 A 链接文章 B”不自动等于“知识 A 依赖知识 B”。
5. **避免重复页面和死链**：新知识进入时优先检查旧页能否吸收，修改后检查链接。
6. **不要假设自动触发**：文件写入、知识提取、图谱刷新是否自动执行，取决于具体实现。
7. **考虑成本和隐私**：调用模型整理资料可能产生费用；私人或公司材料应注意权限与传输安全。

## 十二、总结

**LLM Wiki 解决“怎么把资料变成持续更新、适合学习的知识内容”。**

**知识图谱解决“怎么把知识概念及其明确的关系表示出来”。**

**Obsidian 双链解决“怎么让笔记页面互相连接与跳转”；它能成为知识关联的基础，但不自动拥有所有知识图谱能力。**

对初学者以及以 Obsidian 为基础的个人学习系统，通常先整理出好的 Markdown 教材，再逐步为概念加结构化关系，比一开始引入复杂图数据库更务实。

## 参考资料

- Andrej Karpathy：LLM Wiki 设计说明，https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- Obsidian 官方帮助中心，https://help.obsidian.md/
- Neo4j 知识图谱介绍，https://neo4j.com/knowledge-graphs/

## 相关笔记

- [[Wiki 是什么]]　Wiki 页面与 Obsidian 双链的基础。
- [[Google Drive 中名字以 .md 结尾的 Google 文档与 Markdown 文件的区别]]　归档时如何确认读到的是原始 Markdown。

## 随附原图

- [维基百科页面](附件/LLM-Wiki的概念与工作原理/维基百科页面.png)
- [Obsidian 笔记链接图（深色）](附件/LLM-Wiki的概念与工作原理/Obsidian笔记链接图-深色.jpg)
- [Obsidian 关系图谱（彩色节点）](附件/LLM-Wiki的概念与工作原理/Obsidian关系图谱-彩色节点.jpg)
