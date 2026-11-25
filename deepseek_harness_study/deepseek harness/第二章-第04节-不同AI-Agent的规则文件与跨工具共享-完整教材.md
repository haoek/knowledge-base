# 第二章 · 第04节：不同 AI Agent 的规则文件有什么区别？

> 本节主线：为什么 Codex、Claude Code 和 Cursor 对项目规则文件的识别方式不完全一样？同一个项目怎样让不同 Agent 共享规则？尤其是根目录 `CLAUDE.md` 链接到 `AGENTS.md` 时，子目录的 `AGENTS.md` 怎么处理？

## 一、先记住一个关键结论：模型与 Agent 运行程序并不是一回事

假设两款开发工具调用的是同一种 AI 模型，一款叫 Codex，一款叫另一个开发 Agent。它们仍然可能采用不同的文件查找方式。原因是：**模型**主要负责理解文字、推理和决定行动；**Agent 运行程序（Harness）**负责为模型寻找项目文件、整理规则、提供终端与编辑文件等工具。模型能读懂一句中文规则，不等于任何 Agent 都会自动找到写着这句话的文件。

```mermaid
flowchart TB
    U[用户提出开发任务] --> H[Agent 运行程序 Harness]
    F[项目规则文件] --> H
    H --> M[AI 模型理解任务和规则]
    M --> H
    H --> T[读取代码、修改文件、运行测试等工具]
    T --> H
    H --> R[向用户报告实际结果]
```

这解释了一个常见疑问：**同一份规则写得完全一样，在 Codex 中生效，不代表换成 Claude Code 后也会按相同方式自动加载。** 要分别检查每个 Agent 支持什么文件名、到哪里查找，以及什么时候加载。

## 二、三款开发工具常见的规则入口

| 开发工具 | 常见规则文件或入口 | 重要区别 |
| --- | --- | --- |
| Codex | `AGENTS.md`（以及支持的 `AGENTS.override.md`） | 根据用户级、仓库目录层级等机制收集适用规则。 |
| Claude Code | `CLAUDE.md`；新版也可直接读取 `AGENTS.md` | 是否读取 `AGENTS.md`，受版本、`Project instructions` 模式和沿途是否存在 `CLAUDE.md` 影响。 |
| Cursor | `.cursor/rules/*.mdc`；也支持 `AGENTS.md` | `.mdc` 可以通过文件匹配模式、说明文字等控制规则何时适用。 |

这张表说明的是**常见规则入口**，不是说某款工具永远只认识一种文件。特别需要注意：Claude Code 对 `AGENTS.md` 的原生支持是后续版本增加的，所以不能再简单地说“Claude Code 绝对不识别 AGENTS.md”。

官方说明可在具体知识点附近查看：[Codex AGENTS.md 使用说明](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)、[Claude Code 的规则与记忆文档](https://code.claude.com/docs/en/memory)、[Cursor Rules 官方文档](https://cursor.com/docs/rules)。

## 三、先通过三份「好记」项目规则，感受文件长什么样

**以下三个示例全部为虚构的「好记」笔记软件项目，用于教学；不是 DeepSeek Harness 的真实文件内容。**

### 例子 A：给 Codex 使用的 `好记/AGENTS.md`

```markdown
# 好记项目共同规范

- 修改代码前先理解相关模块负责什么。
- 不擅自删除用户笔记数据。
- 修改代码之后，运行与本次变更相关的测试。
- 没有实际运行的测试，不得说成已经通过。
```

Codex 会依照它支持的规则发现方式使用这份文件。它是普通 Markdown，内容是人能读懂的工作要求，不需要写成某种专门的编程语言。

### 例子 B：给 Claude Code 使用的 `好记/CLAUDE.md`

```markdown
# 好记项目共同规范

- 修改代码前先理解相关模块负责什么。
- 不擅自删除用户笔记数据。
- 修改代码之后，运行与本次变更相关的测试。
- 没有实际运行的测试，不得说成已经通过。
```

**内容和上面的 `AGENTS.md` 可以完全相同。** 不是 Claude 模型需要另一种特殊语言，而是 Claude Code 有自己的规则入口和加载机制。新版 Claude Code 也支持 `AGENTS.md`，但要看后面讲的读取模式。

### 例子 C：给 Cursor 使用的 `好记/.cursor/rules/docs.mdc`

```md
---
description: 好记软件的文档编写规范
globs: "docs/**/*.md"
alwaysApply: false
---

# 文档编写要求

- 面向初学者的教程先解释基础概念。
- 首次出现专业术语时说明它的意思。
- 尽量使用具体例子，而不是只有抽象定义。
```

这里的 `.mdc` 可以理解为：**带有规则适用条件的 Markdown 风格文件**。顶部被 `---` 包围的部分叫 **frontmatter（文件头部元信息）**：

- `description`：用一句话说明这份规则的用途；
- `globs`：指定要匹配哪些文件路径；`docs/**/*.md` 大致表示 `docs` 目录及其更深层目录中的 Markdown 文件；
- `alwaysApply: false`：不把它无条件应用到所有会话；是否启用还与其他元信息及任务涉及的文件有关。

这仍是一份教学示例，但字段含义来自 [Cursor 官方 Rules 文档](https://cursor.com/docs/rules)。Cursor 也支持项目根目录和子目录中的 `AGENTS.md`，所以不要把「Cursor 只支持 .mdc」当成结论。

```mermaid
flowchart LR
    A[同一组开发规范] --> B[Codex 的 AGENTS.md]
    A --> C[Claude Code 的 CLAUDE.md 或 AGENTS.md]
    A --> D[Cursor 的 .mdc 或 AGENTS.md]
    B --> E[各自的 Agent 运行程序读取]
    C --> E
    D --> E
    E --> F[再提供给模型参考]
```

## 四、DeepSeek Harness 的真实设计：根目录 AGENTS.md 与 CLAUDE.md

现在不看假设项目，改看 **DeepSeek Harness 真实仓库**。以下事实基于固定 Git 提交：`fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`。

项目根目录完整路径：

- `deepseek-harness/AGENTS.md`：真正保存规则正文的文件；[查看对应提交的真实文件](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/AGENTS.md)。
- `deepseek-harness/CLAUDE.md`：**指向同目录 `AGENTS.md` 的符号链接**；[查看对应提交的真实文件入口](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/CLAUDE.md)。
- `deepseek-harness/docs/AGENTS.md`：文档专项规则；[查看对应提交的真实文件](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/AGENTS.md)。

注意：在这个固定提交中，**`deepseek-harness/docs/` 目录没有自己的 `CLAUDE.md`**。这是读取该版本仓库目录后的事实；不是从我们的「好记」示例推断出来的。

```text
 deepseek-harness/                    ← 仓库根目录
 ├── AGENTS.md                       ← 实际保存根规则正文
 ├── CLAUDE.md                       ← 符号链接，目标 AGENTS.md
 ├── docs/
 │   └── AGENTS.md                   ← 文档目录自己的专项规则
 └── packages/
     └── AGENTS.md                   ← 软件包目录自己的专项规则
```

### 符号链接究竟是什么？

**符号链接（Symbolic Link）**是文件系统中的一种指向其他文件或目录的链接。它的思路有点像 Windows 桌面快捷方式，但并不等同于 `.lnk` 快捷方式。Git 中符号链接有专门的记录方式。在上述 DeepSeek Harness 提交中，`CLAUDE.md` 的 Git 树记录模式是 `120000`，链接目标内容为 `AGENTS.md`。

它的含义是：访问根目录 `CLAUDE.md` 时，可以通过链接找到根目录 `AGENTS.md` 的正文。开发团队不必维护两份内容完全重复的根规则。

```mermaid
flowchart TB
    C[deepseek-harness/CLAUDE.md\n符号链接] -->|指向一个明确的文件| A[deepseek-harness/AGENTS.md\n实际规则正文]
    D[deepseek-harness/docs/AGENTS.md\n另一份独立规则]:::sub
    C -.不会凭空把全部子目录规则也指向.-> D
    classDef sub fill:#f0f0f0,stroke:#777,color:#222;
```

**最容易搞错的一点：** 根目录 `CLAUDE.md` 只链接到根目录的 `AGENTS.md`，并不会自动「遍历并链接」仓库中所有其他名为 `AGENTS.md` 的文件。`deepseek-harness/docs/AGENTS.md` 是另一份独立规则。

此外，根目录 `AGENTS.md` 的实际内容也明确要求在文档工作中遵循 `deepseek-harness/docs/AGENTS.md`。这意味着 Claude 可以根据根规则主动打开文档专项规则；但**模型根据文字要求主动读取**，与**运行程序自动加载该规则**是两个不同概念。

## 五、问题来了：Claude Code 会不会自动读取 docs/AGENTS.md？

假设仍然是上面的真实结构：

```text
 deepseek-harness/
 ├── AGENTS.md
 ├── CLAUDE.md  → AGENTS.md
 └── docs/
     └── AGENTS.md
```

要回答能否自动加载 `docs/AGENTS.md`，必须看 Claude Code 的版本与 **Project instructions（项目指令）设置**，不能只看根目录存在符号链接。

### 1. 先看 Claude Code 当前官方说明中的四种模式

| Project instructions 模式 | 作用（通俗解释） |
| --- | --- |
| `claude-md-or-agents-md` | **默认模式**。若项目路径已有 `CLAUDE.md` 或 `CLAUDE.local.md`，优先采用这套 CLAUDE 规则；没有时才使用 `AGENTS.md`。 |
| `claude-md-and-agents-md` | **两种一起读取**。可以在已有根目录 `CLAUDE.md` 的同时，让符合条件的子目录 `AGENTS.md` 参与加载。 |
| `claude-md` | 只采用 `CLAUDE.md` 这套规则，不直接加载 `AGENTS.md`。 |
| `managed-only` | 以组织管理的规则为主，不加载普通项目和用户级规则；部分按需加载机制可能仍有特殊行为，不把它理解成「什么都不读」。 |

官方参考：[Claude Code：Choose which instruction files load](https://code.claude.com/docs/en/memory#choose-which-instruction-files-load)。Claude Code 原生读取 `AGENTS.md` 需要支持该功能的版本（官方记录始于 v2.1.277）；旧版本和某些特殊会话可能不能直接读取，不能不经验证就套用以上功能。

### 2. 在默认模式下，会发生什么？

根目录已经有 `deepseek-harness/CLAUDE.md`，所以默认模式可能优先沿 `CLAUDE.md` 机制工作。根目录规则会通过符号链接得到，但不能据此认定 `deepseek-harness/docs/AGENTS.md` 自动加载。因为后者既不是根目录链接的目标文件，又不是 `docs/CLAUDE.md`。

**准确的说法是：默认情况下不能依靠那个根目录符号链接，保证 `docs/AGENTS.md` 自动被加载。** Claude 仍可能根据根规则中的要求，主动使用文件读取工具打开它。这两种途径必须分开。

### 3. 怎样让 docs 的 AGENTS.md 正式参与 Claude Code 的规则加载？

有三种常见方案。

**方案 A：为子目录增加 Claude 专用入口，使用 `@` 导入。**

以下为虚构「好记」项目示例，表示可借鉴的实现方案，并非 DeepSeek Harness 已采用此做法：

```text
好记/
├── AGENTS.md
├── CLAUDE.md
└── docs/
    ├── AGENTS.md
    └── CLAUDE.md
```

在 `好记/docs/CLAUDE.md` 中写：

```markdown
@AGENTS.md
```

这是 Claude Code 支持的 **文件导入语法**：`@` 后面的路径告诉 Claude Code 把对应文件内容导入进来。这里的相对路径从**包含这条导入语句的 CLAUDE.md 所在目录**算起，因此它导入的是 `好记/docs/AGENTS.md`，不是仓库根目录 `好记/AGENTS.md`。官方说明：[Claude Code 文件导入](https://code.claude.com/docs/en/memory#import-additional-files)。

**方案 B：在 Claude Code 的 `/config` 中选择 `claude-md-and-agents-md`。**

这是针对 DeepSeek Harness 当前结构很自然的方式：保留根目录 `CLAUDE.md` 符号链接，同时使 Claude Code 原生加载适用的 `AGENTS.md`。无需为每个子目录另建一份 `CLAUDE.md`。根目录 `AGENTS.md` 已经通过链接加载时，官方实现还会避免把同一个内容重复加入。

在支持该功能的版本中，操作顺序可以是：打开 Claude Code → 输入 `/config` → 找到 `Project instructions` → 选择 `claude-md-and-agents-md` → 进入或触发对 `docs` 文件的读取，检查专项规则是否随之加载。

**方案 C：没有 CLAUDE.md 时，让新版 Claude Code 直接读取 AGENTS.md。**

以下仍是虚构的好记项目示例：

```text
好记/
├── AGENTS.md
└── docs/
    └── AGENTS.md
```

对于原生支持 `AGENTS.md` 且没有更高路径上的 `CLAUDE.md` 阻挡默认回退机制的 Claude Code，可在项目启动时读取适用的根规则，并在读取 `docs` 内文件时按需获得该子目录的规则。**按需加载**指不是所有深层规则都要在会话启动时一次性加载，而可能在实际读取对应目录文件时加载。

```mermaid
flowchart TD
    A[Claude Code 开始工作] --> B{当前模式？}
    B -->|默认模式| C{路径上已有 CLAUDE.md？}
    C -->|有| D[主要使用 CLAUDE.md 规则\n不依赖自动读取子目录 AGENTS.md]
    C -->|没有| E[可使用 AGENTS.md\n并按需加载子目录规则]
    B -->|同时读取两种| F[CLAUDE.md 与 AGENTS.md 均可参与\n按需加载子目录 AGENTS.md]
    B -->|仅 CLAUDE.md| G[只采用 CLAUDE.md 规则入口]
```

上述流程是为了理解常见情况的教学简化图；特殊的组织管理设置、禁用插件、会话环境和版本差异可能改变结果。

## 六、Windows 上该选符号链接还是 @ 导入？

如果你用的是 Windows，**不要在完全不了解本机和 Git 设置的情况下盲目依赖符号链接**。Windows 创建符号链接可能需要开发者模式或相应权限；Git 检出符号链接时还与 `core.symlinks` 等配置有关。在某些环境中，一个本该是符号链接的文件会被检出成只写着 `AGENTS.md` 的普通文本文件，这时它不具备期望的链接行为。

对于需要兼容 Windows 的项目，如果想建立一份清楚可见的 Claude 规则入口，`CLAUDE.md` 内使用 `@AGENTS.md` 导入是可考虑的方案。官方在跨工具共享规则说明中也提到 Windows 环境对符号链接的限制：[Claude Code：Share one file with other coding tools](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools)。

但不要忘了：**如果 Claude Code 已支持直接读取 AGENTS.md，而且项目没有 CLAUDE.md，可能根本不需要链接或导入文件。** 越少的重复维护，通常越省事。

## 七、如何亲自验证 Claude Code 实际加载了哪些规则？

因为「某个文件存在」不等于「Agent 一定加载了文件」，最好进行实际核对。

可以按照以下思路：

1. 在终端执行 `claude --version`，查看本机 Claude Code 的版本；原生 `AGENTS.md` 机制需要达到官方说明的最低版本。
2. 在 Claude Code 中输入 `/config`，查看 `Project instructions` 的当前值；如果看不到这项设置，需要考虑版本或运行环境是否支持。
3. 可以通过 `/memory` 或 `/context all` 查看当前会话已识别的规则文件；子目录规则可能按需加载，刚开始没显示不一定代表永久不能加载。
4. 让 Claude Code 实际读取 `docs` 内的一个文件，再核对是否获得 `docs/AGENTS.md`；如无法确定，不要让它只靠猜测报告「已加载」。
5. 如果规则已经提供给模型，仍要通过实际行为验证是否遵守；规则内容不是不可绕过的强制程序。

官方排查说明：[Claude Code：My AGENTS.md isn't loading](https://code.claude.com/docs/en/memory#my-agents-md-isnt-loading)。

## 八、几个特别容易混淆的概念

| 容易混淆的说法 | 正确理解 |
| --- | --- |
| “CLAUDE.md 指向 AGENTS.md，所以所有 AGENTS.md 都被包含了。” | 不对。链接只有一个明确目标文件，子目录是独立文件。 |
| “Claude Code 只能读取 CLAUDE.md，绝对不支持 AGENTS.md。” | 已经过时。支持情况与版本和 Project instructions 配置有关。 |
| “只要项目里有 docs/AGENTS.md，Claude 一定在启动时读取它。” | 不一定。子目录规则可能按需加载；默认模式也可能受到上层 CLAUDE.md 影响。 |
| “Cursor 只能读取 .mdc。” | 不对。Cursor 同时支持 AGENTS.md。 |
| “AGENTS.override.md 是所有工具都懂的通用覆盖文件。” | 不对。这是 Codex 支持的约定，不能直接套用于 Claude Code。 |
| “用了同一个模型，Agent 的规则读取方式必然一样。” | 不对。读取规则由各自的运行程序和配置参与决定。 |
| “规则加载了就保证 AI 100% 遵守。” | 不对。需要测试、检查和可验证的工作流程配合。 |

## 九、本节知识总图

```mermaid
flowchart TB
    S[项目共同的工程规范] --> C[需要多 Agent 共同使用]
    C --> A[Codex\nAGENTS.md]
    C --> B[Claude Code\nCLAUDE.md 或原生 AGENTS.md]
    C --> D[Cursor\n.mdc 或 AGENTS.md]
    B --> E{根目录 CLAUDE.md 是链接？}
    E -->|是| F[只共享它明确指向的根规则正文]
    F --> G[子目录 AGENTS.md 仍需按加载机制处理]
    G --> H[导入 @AGENTS.md / 同时读取模式 / 原生直接读取]
    A --> I[验证读取与实际遵守]
    D --> I
    H --> I
```

**本节最重要的总结：**规则正文可以共享，但不同 Agent 对规则文件的发现机制未必相同。对于 DeepSeek Harness，根目录 `CLAUDE.md` 是指向根目录 `AGENTS.md` 的符号链接，这解决了根规则重复维护的问题，**但不能单凭这个链接就认定 Claude Code 自动读取了 `deepseek-harness/docs/AGENTS.md`**。要检查 Claude Code 的版本、加载模式和实际文件读取情况。

## 十、理解检查

**第 1 题：**有两个开发 Agent 调用同一款模型，它们会不会因此自动采用完全相同的规则文件查找机制？

A. 一定会。　B. 不一定，运行程序和配置也决定规则如何查找。

**第 2 题：**真实 DeepSeek Harness 根目录的 `CLAUDE.md` 链接到根目录 `AGENTS.md`，它会不会因此也自动指向 `deepseek-harness/docs/AGENTS.md`？

A. 会，自动指向所有同名文件。　B. 不会，只链接到明确指定的文件。

**第 3 题：**项目有根目录 `CLAUDE.md`，但也希望新版 Claude Code 自动加载适用的子目录 `AGENTS.md`，哪种设置可用于实现？

A. `claude-md-and-agents-md`。　B. `claude-md`。

**第 4 题：**为「好记」项目演示的 `.cursor/rules/docs.mdc`，是否代表 DeepSeek Harness 真实仓库里存在同样内容？

A. 是。　B. 不是，它是明确标注的虚构教学示例。

（答案依次为 B、B、A、B。）
