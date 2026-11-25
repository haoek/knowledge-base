# 第三章 · 文档规范

## 第 01 节：为什么软件项目需要文档？README 和 docs 如何分工？

我们已经知道，程序源代码决定软件怎样运行，`AGENTS.md` 等规则文件可以指导 AI 开发工具怎样工作。这一节要认识另一类非常重要的文件：**面向阅读者的项目文档**。

本节学习完成后，应该能够解释：为什么只有代码还不够；根目录 `README.md` 为什么通常充当项目入口；`docs/` 文件夹与架构说明、开发指南、测试规范之间是什么关系；`README.md` 与 `AGENTS.md` 为什么不能混为一谈；以及“教程”和“参考文档”为什么要采用不同写法。

> **例子来源约定**：标为“真实仓库”的路径、文件标题和规则，来自 DeepSeek Harness 的固定 Git 提交 `fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`；标为“虚构示例”的“好记”笔记软件，是为了帮助理解而设计的教学案例，不代表 DeepSeek Harness 真有这些文件或规范。文中从仓库根目录开始写完整路径，避免只写 `docs/` 或 `README.md` 而不知所指。

---

### 一、假设你把一款软件交给从未接触过它的人

假设我们用 Codex 开发了一款 Windows 笔记软件，叫作“好记”。你已经能够在电脑里运行它，也保存了几十个甚至几百个源代码文件。后来，一位新程序员加入项目，准备帮你修复“搜索笔记速度太慢”的问题。

你把项目目录发给他：

```text
C:\项目\好记\                     ← 虚构的 Windows 本地项目
├── README.md
├── AGENTS.md
├── package.json
├── src/
├── packages/
└── docs/
```

他打开项目后，可能会问：

- 这款软件到底是做什么的？
- 我应该安装什么开发工具才能启动它？
- 如何运行、构建或测试项目？
- 搜索功能的代码大概在哪个模块？
- 为什么系统采用这样的组织结构？
- 修改搜索功能时，需要遵守哪些规范？

**如果没有文档，新人只能逐个阅读代码、猜测目录用途，或者不断向其他同事提问。** 即使代码写得非常好，这仍然很费时间。更麻烦的是，一些“为什么当初这样设计”的原因不一定能从代码中直接看出来。

文档的作用，就是把使用、理解、开发和维护软件时需要知道的信息，以适合阅读的方式保存下来。

#### 代码和文档有什么区别？

可以把代码想象成一台复杂机器内部真正运转的零件，把文档想象成它的说明书和维修手册。

- **代码**负责让软件执行动作。例如点击“保存笔记”后真正把内容写入数据库。
- **文档**负责帮助人理解和操作。例如怎样安装软件、数据保存在哪里、开发时如何运行测试。
- **规则文件**还可能进一步告诉 AI 应该怎样实施修改。例如修改 `packages/` 前先阅读架构说明。

它们可以互相补充，但职责不同。文档不能代替能运行的代码，代码也不会自动把项目的全部设计原因解释清楚。

```mermaid
flowchart TD
    A[一个真实的软件项目] --> B[源代码]
    A --> C[项目文档]
    A --> D[AI 工作规则]
    B --> B1[实现软件功能]
    C --> C1[帮助用户与开发者理解和操作]
    D --> D1[指导 Agent 按项目要求开展工作]
    D1 -. 指向需要阅读的资料 .-> C1
```

这是教学原理图，不代表所有项目必须采用相同文件结构。

---

### 二、根目录 README.md：为什么说它是项目入口？

`README` 可以理解为英文的“请读我”。文件名 `README.md` 中的 `.md` 表示 Markdown 文本格式；你已经知道 Markdown 可以写标题、列表、表格、链接及代码块。

根目录 `README.md` 通常是陌生人接触项目时最适合先看的文件。GitHub 仓库页面也经常直接展示根目录的 README 内容，让人无需逐个打开源代码，就能先了解项目。

你可以把它类比为：

- 一本书的封面、简介和目录入口；
- 一家公司的前台，告诉访客这里做什么、去哪个部门；
- 软件产品附带的“快速上手”说明。

它常常回答这些问题：**这是什么项目？有什么主要能力？怎样开始？哪里有详细资料？**

需要注意：Git 和 Markdown 都没有强制要求所有 README 必须包含完全相同的小节。下列内容属于常见做法，而非不可改变的法定模板。

#### 真实仓库案例：DeepSeek Harness 根目录 README

**完整仓库路径**：`deepseek-harness/README.md`

**固定版本 GitHub 链接**：[阅读真实 README](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/README.md)

真实文件开头包含这些标题或入口（以下是短小的真实节选，省略了中间正文）：

```markdown
# DeepSeek Harness

English | [中文](README.zh.md)

## Developer preview

## Run

### Run from npm

### Run from source
```

我们逐个看：

1. `# DeepSeek Harness` 是项目名称。即使是第一次来到仓库，也能马上知道自己正在看哪个项目。
2. `English | [中文](README.zh.md)` 提供语言入口。`README.zh.md` 是仓库根目录的中文版 README，方括号中的“中文”是显示文字，圆括号中是链接目标。
3. `Developer preview` 表示此时的项目处于面向开发者的预览阶段。读者应该结合文件中的兼容性说明判断是否适合自己的用途，而不是假设它已经是稳定产品。
4. `Run` 下面区分不同运行方式，帮助读者找到适合自己的入门步骤。
5. README 还指向项目文档网站与进一步的使用资料，而不是把所有内容都挤在这一份文件里。

例如，它在“从 npm 运行”的部分给出过：

```bash
npx @deepseek-ai/dsh web
```

这是一条**真实仓库中的命令示例**。目前先理解：README 提供了一条操作入口，告诉读者怎样开始尝试项目；`npx` 和软件包管理的细节可以联系第一章已有知识继续学习。不要仅凭这条命令断定它能在任意 Windows 电脑上无条件运行，实际还需要满足项目文档列出的运行条件。

**重要理解**：README 的价值不只是“写了多少信息”，而是能够帮助新读者快速进入项目，并知道下一步到哪里去。

---

### 三、既然 README 能写内容，为什么还需要 docs/？

假设“好记”发展了两年，项目文档越来越多。你把数据库设计、软件架构、Windows 安装教程、接口参数、测试方法、发布流程等全部追加到根目录 README 中。最终，这个文件可能变成一本非常厚的手册。

对刚接触项目、只想知道“怎样启动”的人来说，他要越过许多暂时用不上的内容；对想研究数据库的人来说，他又需要在很长的 README 中来回翻找。修改某一类知识时，也不容易发现它与别处是否重复。

因此，很多大型仓库把**项目入口**和**详细专题资料**分开：

```mermaid
flowchart TD
    R[根目录 README.md：先认识项目并找到入口] --> D[docs/：按主题组织详细文档]
    D --> A[architecture.md：系统怎样组成]
    D --> V[development.md：如何搭建环境与开发]
    D --> T[testing.md：如何开展测试]
    D --> C[cookbook/：操作教程]
    R --> P[packages/README.md：软件包分组导航]
```

`docs` 是 Documentation（文档资料）的常见简写，**它只是普通目录的名字，不是 Windows、Git 或 Markdown 规定的特殊格式**。其他项目也可能使用 `documentation/`、`manual/` 等名字。我们在这一章重点研究的是“合理分工”，而不是死记某个目录名字。

#### 一个常见误解：docs/ 里一定要有 README.md 吗？

不一定。

在我们核对的 DeepSeek Harness 固定提交中，**`deepseek-harness/docs/README.md` 并不存在**。但 `docs/` 仍然包含许多实际文档，例如 `architecture.md`、`development.md`、`testing.md`，并且有网站导航、其他入口或相互链接帮助定位它们。

因此：**README 很常见，但不是每个目录都必须拥有一份 README，目录才算有效。**

---

### 四、真实仓库：DeepSeek Harness 的不同文档分别负责什么？

下面列出的文件都在 DeepSeek Harness 这个真实仓库里，路径均从仓库根目录开始。

| 真实完整仓库路径 | 主要回答的问题 | 文档角色 |
| --- | --- | --- |
| `deepseek-harness/README.md` | 项目是什么、怎样开始使用？ | 项目入口 |
| `deepseek-harness/docs/architecture.md` | 系统由哪些部分组成、怎样协作？ | 架构说明 |
| `deepseek-harness/docs/development.md` | 开发者怎样准备环境并工作？ | 开发指南 |
| `deepseek-harness/docs/testing.md` | 项目有哪些测试类别与验证要求？ | 测试规范 |
| `deepseek-harness/docs/cookbook/adding-a-package.md` | 如何一步步新增一个软件包？ | 操作教程 |
| `deepseek-harness/packages/README.md` | packages 下有哪些软件包组、如何找到它们？ | 软件包导航 |
| `deepseek-harness/docs/AGENTS.md` | Agent 应怎样编写和维护文档？ | AI 文档工作规则 |

请注意，这张表只描述文件职责，并不表示你现在需要精通每份文档中的高级技术。我们先学会**根据问题找对文档**。

#### 真实案例 A：架构文档 architecture.md

**完整仓库路径**：`deepseek-harness/docs/architecture.md`

**固定版本链接**：[查看真实架构文档](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/architecture.md)

文档的真实标题是：

```markdown
# DeepSeek Harness Architecture
```

Architecture 的中文是“架构”。你可以把软件架构理解为：**系统由哪些重要部分组成、每一部分承担什么职责、它们怎样连接和协同**。

想象一座商场。商场不仅由许多砖头组成，还需要决定出入口、电梯、各层功能区、消防通道如何组织。软件架构也类似，不是单独一行代码，而是对整个系统的组织方式作说明。

DeepSeek Harness 的真实架构文档讲到 Cordis、插件、服务、运行配置组合方式等内容。你现在不用背这些词；重要的是看出：**它主要回答“软件整体怎样设计”**，而不是从零教新手安装 Node.js。

文档开头还说明，修改 `packages/` 中内容之前应阅读它。如果读者不了解 Cordis，文档会引导读者先看相应的入门资料。这体现了“复杂知识可以链接到必要的前置资料”，而不是把所有基础知识在每个文件中都重写一遍。

#### 真实案例 B：开发指南 development.md

**完整仓库路径**：`deepseek-harness/docs/development.md`

**固定版本链接**：[查看真实开发指南](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/development.md)

它的开头包含这些实际标题：

```markdown
# Development guide

## Setup tutorial

### Prerequisites

### Windows and WSL 2

### First-time setup
```

逐个解释：

- `Development guide`：开发指南，主要面对想参与项目开发的人。
- `Setup tutorial`：环境搭建教程，带读者从准备环境开始完成操作。
- `Prerequisites`：前置条件，也就是执行步骤前要满足什么要求。
- `Windows and WSL 2`：Windows 与 WSL 2 的开发环境说明。WSL 2 是 Windows 上运行 Linux 环境的一种技术，这里先知道它是不同开发环境即可。
- `First-time setup`：第一次搭建开发环境应做的步骤。

真实文档会告诉开发者需要的 Node.js、pnpm、Git 等工具条件，并说明 Windows 和 WSL 2 环境的区别，还提供项目依赖安装步骤。

**对比一下**：

- 想知道“DeepSeek Harness 为什么采用插件架构”——优先看 `deepseek-harness/docs/architecture.md`。
- 想知道“我需要安装什么、怎样在本机启动开发”——优先看 `deepseek-harness/docs/development.md`。

不同文件并不是在争抢同一个问题，而是有自己的主要职责。

#### 真实案例 C：测试规范 testing.md

**完整仓库路径**：`deepseek-harness/docs/testing.md`

**固定版本链接**：[查看真实测试规范](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/testing.md)

这份文档的真实标题是 `# Testing policy`。它介绍该项目的测试类别以及为什么需要不同的检查。例如普通测试、覆盖率检查、端到端测试等。

“端到端测试”可以先理解为：尽量从实际功能入口出发，验证一条完整的使用流程。我们会在后面的质量保障章节深入学习，不必在文档规范这一节展开所有测试技术。

现在要掌握的是：**测试怎样设计、怎样判断结果可信**，适合由专门的测试规范解释，而不适合全部堆进根 README。

#### 真实案例 D：新增软件包教程 adding-a-package.md

**完整仓库路径**：`deepseek-harness/docs/cookbook/adding-a-package.md`

**固定版本链接**：[查看真实新增软件包操作教程](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/cookbook/adding-a-package.md)

`cookbook` 原意是“食谱”。在软件文档里，常用来表示“照着步骤做，就能完成某项具体操作”的指南。

这份文件真的会按顺序介绍如何新增一个软件包，包括建立相关文件、登记配置以及验证等。它不是泛泛讨论“什么叫软件包”，而是帮助已经了解基本概念的开发者完成一个目标。

#### 真实案例 E：软件包目录的 README

**完整仓库路径**：`deepseek-harness/packages/README.md`

**固定版本链接**：[查看真实 packages 说明](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/packages/README.md)

这一份 README 和根目录 README 的名字一样，但作用范围不同。

- `deepseek-harness/README.md` 介绍整个项目，给初次进入仓库的读者提供入口。
- `deepseek-harness/packages/README.md` 介绍 `packages/` 这个区域的软件包分组，告诉开发者哪个组负责哪一类能力。

因此，**README 并不只允许出现在仓库根目录。** 每个目录可以根据需要编写自己的说明，但不代表每个目录都必须有。

在这个真实文件的开头，还能看到：

```yaml
---
description: "The DeepSeek Harness package workspace: how the npm packages under packages/ are grouped, what each group owns, and the conventions that bind them."
kind: "package-group"
---
```

这段放在 Markdown 开头、由 `---` 包围的内容通常叫 **Front Matter（文件头部元数据）**。它可以帮助项目内的工具或文档系统识别文档类型等信息。这里的 `description` 是说明文字，`kind` 标记文档类型为 `package-group`。它不是 README 文件必须有的部分，而是本项目真实采用的写法。

---

### 五、README.md 和 AGENTS.md 为什么不同？

它们都能写 Markdown，但用途不同。

| 文件 | 主要向谁说明 | 典型问题 |
| --- | --- | --- |
| `README.md` | 第一次访问项目的读者、使用者、开发者 | 这是什么？怎么开始？在哪里查详细资料？ |
| `AGENTS.md` | 能识别该机制的 AI Agent，以及阅读规则的人类 | 进行修改时要遵守什么工作要求？ |
| `architecture.md` | 想理解系统整体设计的人和 Agent | 主要模块是什么？怎样互相配合？ |
| `development.md` | 想参与开发的人和 Agent | 需要什么工具？应该怎样搭建环境？ |
| `testing.md` | 需要测试或维护质量的人和 Agent | 哪些测试适合什么情况？ |

“主要读者”并不是严格的访问权限。人也可以阅读 `AGENTS.md`，Codex 也可以阅读 README、开发指南与架构文档。区别在于文件**主要承担的职责**。

#### 真实文件怎样相互配合？

DeepSeek Harness 根目录的 `AGENTS.md` 确实要求在修改 `packages/` 前阅读 `docs/architecture.md`，并要求文档工作遵守 `docs/AGENTS.md`。

**完整仓库路径**：`deepseek-harness/AGENTS.md`

**固定版本链接**：[查看根目录真实 Agent 规则](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/AGENTS.md)

这说明了很重要的分工：

```mermaid
flowchart TD
    G[AGENTS.md：规定工作前要读什么、遵守什么] -->|修改软件包前先阅读| A[docs/architecture.md：解释真实架构]
    G -->|修改文档遵守| D[docs/AGENTS.md：文档写作与管理规范]
    R[README.md：项目入口] -->|读者需要深入了解时| A
    R -->|开发者需要上手时| V[docs/development.md：开发指南]
```

如果把几万字的架构说明全部复制进根目录 `AGENTS.md`，不仅容易过长，而且以后架构变化时就需要在多处修改相同知识。更合理的方式是把知识放在负责它的文档里，让规则文件按需引用。

#### 用虚构的“好记”软件再看一次

这一次的例子**完全虚构**，仅用于理解文件职责：

`C:\项目\好记\AGENTS.md`：

```markdown
# 好记项目开发规则

- 修改保存笔记功能前，先阅读 docs/architecture.md。
- 代码改动后运行相关测试，并如实报告结果。
```

`C:\项目\好记\docs\architecture.md`：

```markdown
# 好记软件的架构

## 主要模块

- 笔记编辑模块：负责输入、修改笔记内容。
- 笔记保存模块：负责把笔记保存到存储系统。
- 笔记搜索模块：负责按关键词寻找笔记。
```

前者说的是“什么时候该读什么、做什么”，后者说的是“软件本身有哪些模块”。它们合作，而不是互相替代。

---

### 六、教程 Tutorial 和参考文档 Reference 有什么区别？

这一点是 DeepSeek Harness 真实 `docs/AGENTS.md` 中明确规定的。该文件要求将适用的面向读者的文档区分为教程或参考文档，并让教程按照达成目标的步骤组织、逐渐引入必要概念；参考文档则围绕查询范围描述当前行为。

**完整仓库路径**：`deepseek-harness/docs/AGENTS.md`

**固定版本链接**：[阅读真实文档管理规则](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/AGENTS.md)

#### 1. 教程：带读者从不会到会

假设文章叫《从零创建一个 Git 仓库》（**虚构的教学文章**）。教程可以按这个顺序：

1. Git 是什么，为什么要用它？
2. 怎样在 Windows 电脑上安装 Git？
3. 怎样进入项目目录？
4. 怎样执行 `git init` 建立仓库？
5. 怎样查看 `git status`？
6. 怎样完成一次 `git add` 和 `git commit`？

这里的每一步都依赖前面学过的内容。它的重点是：**读完并照着操作，读者能完成一件以前不会做的事。**

#### 2. 参考文档：需要什么就查什么

假设文章叫《Git 命令参考手册》（同样是**虚构示例**）。它可以这样组织：

```markdown
# Git 命令参考手册

## git status
- 功能：查看工作区及暂存区状态。

## git add
- 功能：把指定修改放入暂存区。

## git commit
- 功能：把暂存内容记录为一个新的提交。
```

它不一定安排一个从零开始的课程。读者可能只是忘了 `git status` 是什么，于是直接跳到那一节查答案。

```mermaid
flowchart LR
    Q[读者需要什么？] --> A{主要目的}
    A -->|我要一步步学会做一件事| T[教程 Tutorial]
    A -->|我已经知道要查什么| R[参考文档 Reference]
    T --> T1[按学习步骤组织，逐渐增加难度]
    R --> R1[按主题、参数或概念组织，方便定位]
```

**两者都可能涉及 Git，但组织方式不同。** 文档类型不是只看标题叫什么，而是看它最终要帮助读者完成什么。

#### 3. 同一份文档能不能同时包含教程和参考内容？

实际项目中可以出现混合文档，但需要让读者分清哪些内容是循序渐进的操作步骤，哪些是面向查询的资料。DeepSeek Harness 的 `deepseek-harness/docs/development.md` 就在开头说明：前半部分包括环境搭建教程，后续还有开发者参考信息。真实 `docs/AGENTS.md` 也强调，如果教程和参考内容都较多，应当清楚分隔。

所以不能机械地说：“一个 Markdown 文件绝对不能同时出现教程和参考内容。”正确做法是**让组织结构符合读者的使用目的**。

---

### 七、文档之间的链接为什么重要？

如果 README 是入口、详细资料分散在不同目录里，那么读者怎么从入口找到它们？答案是**链接（Link）**。

在 Markdown 里，常见的链接写法是：

```markdown
[显示出来的文字](链接目标)
```

例如，DeepSeek Harness 根 README 中真实存在：

```markdown
English | [中文](README.zh.md)
```

这里的 `README.zh.md` 是相对于根目录 README 的链接目标：因为它们在同一个目录，所以不用写一个非常长的绝对路径。

如果 README 要链接到 `docs` 中的开发指南，Markdown 可以写成：

```markdown
[开发指南](docs/development.md)
```

这个写法说明“从当前文件所在位置，到 docs 目录找到 development.md”。这是**Markdown 相对路径链接的示例写法**；它用于演示路径的原理，而不是声称原仓库 README 必然存在完全相同的这一行文字。

在知识讲解中，我们为了避免来源随 `master` 更新，会直接使用**固定提交的 GitHub 链接**。在同一个实际仓库内编写可维护文档时，则可以根据具体需求选择相对路径。

#### 一个读者可能怎样阅读这套文档？

```mermaid
flowchart TD
    A[新读者进入真实仓库] --> B[deepseek-harness/README.md]
    B --> C{现在想解决哪个问题？}
    C -->|搭建本地开发环境| D[deepseek-harness/docs/development.md]
    C -->|理解整体架构| E[deepseek-harness/docs/architecture.md]
    C -->|了解测试机制| F[deepseek-harness/docs/testing.md]
    C -->|寻找软件包分组| G[deepseek-harness/packages/README.md]
    G --> H[继续进入对应软件包的 README]
```

这是按照真实文件职责绘制的**教学阅读路线**，不是官方发布的完整网站导航图。它表达的是：**让不同的人根据目标进入不同文档，不必从头到尾读完整个仓库。**

---

### 八、假设你自己维护一个项目，该怎样安排最基本的文档？

这一节继续用“好记”项目帮助理解。以下结构、内容全部是**虚构的推荐示例**，不是 DeepSeek Harness 的实际目录。

```text
C:\项目\好记\
├── README.md                 ← 认识项目的入口
├── AGENTS.md                 ← AI 在项目中的共同工作规则
├── package.json              ← 项目工具与脚本配置
├── src\                      ← 源代码
└── docs\
    ├── architecture.md       ← 软件整体怎样设计
    ├── development.md        ← 本机怎样搭建和开发
    ├── testing.md            ← 怎样检查功能
    └── tutorials\
        └── first-note.md     ← 如何创建第一篇笔记
```

#### 根目录 README 示例

```markdown
# 好记

好记是一款用于创建、管理和搜索个人笔记的 Windows 软件。

## 主要功能

- 创建和编辑笔记
- 按关键词搜索笔记
- 自动保存笔记内容

## 开始使用

请查看安装说明或首次使用教程。

## 开发者资料

- [开发指南](docs/development.md)
- [架构说明](docs/architecture.md)
- [测试说明](docs/testing.md)
```

这个 README 不负责把所有技术细节都讲完，但能快速回答“这是啥”和“往哪看”。

#### docs 中的开发指南示例

```markdown
# 好记开发指南

## 开发前准备

请根据项目配置安装对应版本的 Node.js 和依赖工具。

## 获取项目

将 Git 仓库克隆到本地。

## 安装依赖

按照 package.json 和项目实际配置执行安装命令。

## 启动开发环境

使用项目登记的开发启动命令。
```

这里没有故意编造具体的 `npm run ...` 命令，因为这个虚构项目还没有真实的 `package.json`，**不存在能够被核实的实际脚本**。以后你真正开发“好记”时，应以项目登记的真实命令替换这些说明。

#### docs 中的架构文档示例

```markdown
# 好记软件架构

## 整体结构

软件分为界面、笔记管理、搜索、数据存储等部分。

## 笔记保存流程

用户点击保存 → 笔记管理模块校验内容 → 数据存储模块写入数据。
```

这份文档重点描述模块职责及关系，而不是一步步教用户点击哪个按钮安装软件。

你现在应该能看出：**同样是 Markdown，只要目标读者和要解决的问题不同，就应该采用不同的写法。**

---

### 九、学习这一节时最容易混淆的地方

#### 误区一：“README.md 就是项目的所有文档”

不对。它经常只是入口。大型项目通常还会使用其他专题文档、软件包 README、用户指南或文档网站。

#### 误区二：“docs/ 是电脑或 Git 内置的特殊目录”

不对。`docs` 只是常见目录名。关键在于团队如何约定其中的文档结构。

#### 误区三：“每个目录都必须有 README.md”

不对。在核实的固定提交中，DeepSeek Harness 的 `docs/` 就没有 `docs/README.md`，但这并不影响该目录中实际存在的文档发挥作用。

#### 误区四：“README.md 与 AGENTS.md 都是 Markdown，所以职责一样”

不对。它们的扩展名一样，但 README 主要面向项目介绍和资料导航，AGENTS 主要承载可被特定 Agent 识别的工作指导。

#### 误区五：“教程和参考文档都讲知识，所以没有区别”

不对。教程重点帮助读者按顺序掌握一项操作，参考文档重点帮助读者按需查找准确事实。

#### 误区六：“所有资料写得越详细、复制得越多越好”

不对。足够详细很重要，但同一知识点如果在许多地方重复维护，就可能互相矛盾。更好的方向是明确主要归属位置，再使用链接连接其他文档。我们下一节会专门学习这件事。

---

### 十、本节知识归纳

本节最值得记住的，不是某个固定目录名称，而是这条思路：**不同文档解决不同问题，读者可以从入口循着链接找到自己需要的资料。**

- 代码实现软件功能；文档帮助理解、使用和维护软件；Agent 规则指导 AI 怎样工作。
- 根目录 `README.md` 经常是项目介绍和快速上手入口，不需要承载全部技术细节。
- `docs/` 是常见的文档目录，既不是必需目录，也不是一种特殊文件格式。
- 架构文档主要回答“系统怎样组织”；开发指南主要回答“怎样开始开发”；测试规范主要回答“怎样检查”。
- 同名 `README.md` 可以出现在不同目录，为其所属范围提供介绍和导航。
- 教程和参考文档的写法不同：前者讲学习顺序，后者方便查询。
- `AGENTS.md` 可以引用真正负责解释内容的文档，不必复制全部细节。
- 真实仓库的内容要和虚构教学示例分开，引用快速变化的项目时应注意对应版本。

```mermaid
flowchart LR
    A[读者的问题] --> B{想知道什么？}
    B -->|项目是什么| R[根 README]
    B -->|怎么参与开发| D[开发指南]
    B -->|系统怎么设计| H[架构说明]
    B -->|怎么验证| T[测试规范]
    B -->|怎么执行具体操作| C[操作教程]
    B -->|AI 应遵守什么| G[AGENTS 规则]
```

掌握这张图的思想，就能够开始理解成熟软件仓库为什么有许多不同的 Markdown 文件。接下来要解决的自然问题是：**一个新的知识点应该放进哪份文档？怎样避免重复，保持整套文档长期一致？**
