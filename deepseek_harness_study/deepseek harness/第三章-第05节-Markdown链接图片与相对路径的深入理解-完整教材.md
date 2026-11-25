# 第三章 · 第 05 节：Markdown 链接、图片与相对路径的深入理解

> 本节学习目标：能够独立判断 Markdown 链接和图片的目标位置；理解 `./`、`../`、文件移动与链接失效的关系；分清标准 Markdown 与 Obsidian Wikilink 的差异；知道怎样在 GitHub、Cursor、Obsidian 之间尽量保持文档可用。

本教材以 DeepSeek Harness 仓库的指定版本作为真实项目案例，并采用虚构的“好记”项目解释概念。下文凡是“好记”项目路径均为**教学假设**，并非 DeepSeek Harness 的实际文件；涉及 DeepSeek Harness 的文件与链接均指向其固定提交 `fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`。技术行为以对应阅读器与项目设置为准。

## 一、先回答一个问题：为什么图片明明在硬盘上，却在 Markdown 中显示不出来？

假设你正在编写教程，输入：

```markdown
![分支截图](images/branch.png)
```

这并不是把图片文件本身复制到 Markdown 中。通常情况下，Markdown 只是**保存一个引用**，阅读器根据这段路径寻找图片并展示。因此，至少需要同时满足下面三个条件：

1. Markdown 中采用了当前阅读器支持的图片语法。
2. 路径能够从当前文档正确定位到图片。
3. 目标文件存在、能被读取，且图片格式受到阅读器支持。

如果 Markdown 写的是 `images/branch.png`，图片却在另一个目录，阅读器就可能找不到它。文件存在和引用正确是两回事。

```mermaid
flowchart TD
    A[Markdown 中的图片引用] --> B{语法受支持吗?}
    B -->|否| C[可能显示为普通文字或无法解析]
    B -->|是| D[按路径寻找目标文件]
    D --> E{目标存在且可访问吗?}
    E -->|否| F[图片无法显示]
    E -->|是| G{阅读器能展示该格式吗?}
    G -->|否| H[可能无法预览]
    G -->|是| I[图片正常显示]
```

这张图表达的是排查逻辑，而不是说所有软件出现问题时都会展示完全相同的错误提示。

## 二、认识相对路径：`./`、`../` 和文件名

### 2.1 先记住相对路径的出发点

在典型的 Markdown 文档内部链接中，**相对路径以写入链接的当前 Markdown 文件所在的目录为基准**，并非以当前终端打开的位置为基准。

例如，下面是**虚构“好记”项目**的完整目录：

```text
好记/
├── README.md
└── docs/
    ├── tutorials/
    │   ├── git.md
    │   └── images/
    │       └── branch.png
    └── reference/
        └── git-commands.md
```

当前编辑的文件是：

`好记/docs/tutorials/git.md`

目标图片是：

`好记/docs/tutorials/images/branch.png`

二者的共同目录是 `好记/docs/tutorials/`。因此 `git.md` 内应写：

```markdown
![Git 分支操作截图](images/branch.png)
```

也可以写成：

```markdown
![Git 分支操作截图](./images/branch.png)
```

这里的 `./` 意思是“当前目录”，所以在这个例子里加不加 `./`，得到的目标相同。

### 2.2 `../` 是返回上一级目录

| 写法 | 从当前 Markdown 所在目录出发意味着什么 |
|---|---|
| `git-commands.md` | 在当前目录中找该文件 |
| `./images/branch.png` | 进入当前目录内的 `images` 子目录 |
| `../reference/git-commands.md` | 先返回上一级，再进入 `reference` |
| `../../README.md` | 连续返回两级，再找 `README.md` |

假设 `git.md` 要跳转到：

`好记/docs/reference/git-commands.md`

计算过程：

1. 起点是 `好记/docs/tutorials/`。
2. `../` 返回 `好记/docs/`。
3. 再进入 `reference/`。
4. 找到 `git-commands.md`。

因此写成：

```markdown
[Git 命令参考](../reference/git-commands.md)
```

如果要跳转到项目根目录 `好记/README.md`，就需要：

```markdown
[返回项目首页](../../README.md)
```

**第一次 `../`**：从 `tutorials` 返回 `docs`；**第二次 `../`**：从 `docs` 返回 `好记`。随后打开 `README.md`。

```mermaid
flowchart TB
    A[好记/docs/tutorials/git.md] --> B[起点目录: 好记/docs/tutorials/]
    B -->|第一个 ../| C[好记/docs/]
    C -->|第二个 ../| D[好记/]
    D -->|README.md| E[好记/README.md]
```

### 2.3 不要混淆其他类型的“根目录”

在上一章学习 Codex 规则时，我们讨论过 Git 仓库根目录与 Codex 项目根目录。这次则是在研究 Markdown 文件内部的**链接相对位置**。二者的计算出发点不同。

GitHub 渲染仓库内 Markdown 时，还支持以 `/` 开头、相对于仓库根目录的路径形式；这属于 GitHub 对仓库链接的处理约定，不意味着所有 Markdown 阅读器或普通文件系统环境都用同一套含义。跨软件共享教材时，优先采用从 Markdown 文件出发的相对路径，并在目标软件中验证。

来源：[GitHub 官方：README 中的相对链接和图片路径](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes#relative-links-and-image-paths-in-markdown-files)。

## 三、深入理解三种常见 Markdown 写法

### 3.1 普通链接

```markdown
[查看截图](images/branch.png)
```

通常显示为可点击的文字。用户点击后，软件尝试打开对应图片；它本身**不要求将图片直接嵌入正文**。

### 3.2 标准 Markdown 图片嵌入

```markdown
![Git 分支截图](images/branch.png)
```

图片语法比普通链接多了一个前缀 `!`。方括号中的是**替代文字（Alt Text）**，在无法显示图片、辅助技术读取内容等场景下有意义，最好能简短描述图片实际承载的信息。

### 3.3 外部网页链接

```markdown
[GitHub 官方文档](https://docs.github.com/)
```

`https://` 表示通过网页地址定位外部资源，不是相对于当前 Markdown 文件去寻找同目录中的文件。

| 示例 | 目标类型 | 典型结果 |
|---|---|---|
| `[查看](images/branch.png)` | 本地相对文件路径 | 显示可点击链接 |
| `![截图](images/branch.png)` | 本地相对图片路径 | 尝试直接显示图片 |
| `[网站](https://example.com)` | 外部网址 | 打开或跳转网页 |

以上效果是常见阅读器行为。实际能否点击、预览或打开还依赖软件设置和文件访问权限。

## 四、根据真实 DeepSeek Harness 文档学习路径写法

以下全部是真实仓库文件，并非“好记”项目的虚构文件。固定版本：`fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`。

### 4.1 根目录 README 引用开发指南

**当前 Markdown：** `deepseek-harness/README.md`

**目标文件：** `deepseek-harness/docs/development.md`

README 中使用了这一段真实 Markdown 语法：

```markdown
[development guide](docs/development.md)
```

因为 README 已在 `deepseek-harness/` 下，所以进入 `docs/` 后就找到 `development.md`。

[查看真实的 `deepseek-harness/README.md`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/README.md)。

### 4.2 开发指南引用同目录中的中文版本

**当前 Markdown：** `deepseek-harness/docs/development.md`

**目标文件：** `deepseek-harness/docs/development.zh.md`

真实文档开头使用：

```markdown
English | [中文](development.zh.md)
```

这里没有 `docs/` 前缀，因为当前文档与中文版本位于同一 `docs` 目录。

[查看真实的 `deepseek-harness/docs/development.md`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/development.md)。

### 4.3 规律总结

同一个仓库里的链接文字可以相似，但**链接路径要根据放置该链接的 Markdown 文件的位置写**。从根目录出发与从 `docs/` 出发，可能使用不同的相对路径。

```mermaid
flowchart LR
    A[deepseek-harness/README.md] -->|docs/development.md| B[docs/development.md]
    B -->|development.zh.md| C[docs/development.zh.md]
    D[同一个仓库] -.-> A
    D -.-> B
    D -.-> C
```

## 五、为什么移动 Markdown 文件会使图片链接失效？

继续使用虚构“好记”目录。原来的文件结构是：

```text
好记/docs/tutorials/
├── git.md
└── images/
    └── branch.png
```

原来的图片引用是：

```markdown
![分支截图](images/branch.png)
```

现在你只把 `git.md` 移动到 `好记/docs/git.md`，**图片没有移动**。

移动后实际结构：

```text
好记/docs/
├── git.md
└── tutorials/
    └── images/
        └── branch.png
```

如果不修改原引用，新 `git.md` 就会尝试寻找：

`好记/docs/images/branch.png`

但图片真正的位置还是：

`好记/docs/tutorials/images/branch.png`

因此，应将引用改成：

```markdown
![分支截图](tutorials/images/branch.png)
```

```mermaid
flowchart TD
    A[git.md 被移动到 docs/] --> B[原引用仍为 images/branch.png]
    B --> C[软件尝试查找 docs/images/branch.png]
    C --> D{该位置有图片吗?}
    D -->|没有| E[链接失效]
    E --> F[重新计算到真实图片的路径]
    F --> G[tutorials/images/branch.png]
    G --> H[链接恢复可用]
```

### 不只是移动 Markdown 会造成问题

移动图片、改图片名、修改文件扩展名、把文件移出知识库、大小写不一致（某些系统对大小写敏感），也可能使引用失效。例如在 Windows 中测试通过的大小写错误链接，在 Linux 环境中未必可用。

所以我们在跨操作系统或发布到 GitHub 之前，应该检查**真实文件名、实际路径和目标软件的表现**。

## 六、Obsidian 不只支持标准 Markdown：还支持 Wikilink

Obsidian 是可以使用 Markdown 文件的笔记软件，但它还有自己的内部链接机制，因此有些语法只有 Obsidian 或其他支持该扩展的软件能正确识别。

### 6.1 标准 Markdown 链接

```markdown
[Git 命令参考](git-commands.md)
```

这里有一个显式的相对文件路径，通常便于 GitHub 等标准 Markdown 阅读环境识别。

### 6.2 Obsidian 的 Wikilink

```markdown
[[git-commands]]
```

这是 Obsidian 内部链接的常见写法。它通常会根据知识库中的笔记名称和链接设置寻找目标；可在链接中包含文件夹路径来减少歧义。这里的 `[[...]]` **不应被当作所有 Markdown 阅读器都一定支持的通用语法**。

Obsidian 还支持在链接中指定位置、显示文字等扩展，例如：

```markdown
[[docs/git-commands|查看 Git 命令]]
```

这里的路径含义要以 Obsidian 的内部链接规则为准。Obsidian 官方文档举例说明，指定文件夹路径的 Wikilink 通常从**知识库根目录**表达，例如 `[[Projects/Three laws of motion]]`；它与标准 Markdown 文件相对路径不能直接混为一谈。

### 6.3 Obsidian 的图片嵌入

```markdown
![[branch.png]]
```

这是 Obsidian 的嵌入写法：在内部链接前加一个 `!`，可以嵌入图片等支持的文件。

标准 Markdown 对应写法通常是：

```markdown
![分支截图](images/branch.png)
```

二者可能都能在 Obsidian 正常显示，但它们的链接识别规则和跨软件兼容性不同。简短的 `![[branch.png]]` 如果遇到重名图片，也可能需要更明确的路径。

| 语法 | 常见用途 | 跨工具注意事项 |
|---|---|---|
| `[标题](file.md)` | 标准 Markdown 链接 | 明确文件路径，较容易跨平台 |
| `![描述](images/p.png)` | 标准 Markdown 图片 | 目标图片必须随文档正确存放 |
| `[[笔记名]]` | Obsidian 内部笔记链接 | GitHub 未必按文件链接渲染 |
| `![[图片.png]]` | Obsidian 文件嵌入 | 依赖 Obsidian 式语法支持 |

官方依据：[Obsidian Help — Internal links](https://obsidian.md/help/links)；[Obsidian Help — Embed files](https://obsidian.md/help/embeds)。

```mermaid
flowchart TB
    A[一份 .md 笔记] --> B{使用哪种链接语法?}
    B -->|标准 Markdown| C[相对路径链接或图片引用]
    B -->|Obsidian Wikilink| D[由 Obsidian 的内部链接规则解析]
    C --> E[通常更利于跨工具共享]
    D --> F[适合 Obsidian 知识库内部功能]
    F --> G[迁移到其他软件时应验证兼容性]
```

## 七、Obsidian 自动更新链接：什么时候可以依赖？

Obsidian 提供 **Automatically update internal links（自动更新内部链接）** 设置。在 Obsidian 管理的文件被重命名或移动的某些工作流程里，它能帮助维护内部引用；官方文档明确说明了重命名时的自动更新能力。

但需要区分两种情况：

1. **通过 Obsidian 自己的界面改名或移动笔记**：在适当设置和链接类型下，它可以协助更新引用。
2. **通过 Windows 资源管理器、PowerShell、Git、Cursor 或 Codex 直接移动文件**：不能据此认定 Obsidian 已同步修改所有 Markdown 链接。

例如，Codex 用命令把一份笔记从 `docs/tutorials/` 移到 `docs/`，Obsidian 不一定能保证所有引用都自动更新。稳妥的做法是重新打开有关笔记，检查图片与链接。

Obsidian 设置里还可以决定新建链接时偏好 Wikilink 还是 Markdown、使用最短唯一路径还是相对路径等；不同选择会影响新生成的链接写法。

官方依据：[Obsidian Help — Settings](https://obsidian.md/help/settings)；[Obsidian Help — Internal links](https://obsidian.md/help/links)。

## 八、一个常见但容易忽略的问题：文件名带空格怎么办？

假设存在：

`好记/docs/Git 基础.md`

在 Markdown 链接中，目标包含空格时，往往需要进行 URL 编码，把空格表示为 `%20`，例如：

```markdown
[Git 基础](Git%20基础.md)
```

为了兼容性，某些场合还可以对链接目标整体进行适当的编码。实际使用时，以 GitHub、Obsidian 等目标软件的规则为准。**不要把网页地址中的编码规则，与 Windows 文件名本身的文字混为一谈**：硬盘上的文件名仍然可以叫 `Git 基础.md`，链接中的 `%20` 只是用于表示空格。

官方依据：[Obsidian Help — Internal links](https://obsidian.md/help/links)。

## 九、怎样选择“标准 Markdown”与“Obsidian 专用语法”？

对于需要同时在 Obsidian、GitHub、Cursor、其他 Markdown 阅读器中使用的教材，**优先使用标准 Markdown 链接和图片语法，并保证资源随文档一起保存**，通常是更稳妥的起点。

例如，在虚构项目的 `好记/docs/tutorials/git.md` 中：

```markdown
[Git 命令参考](../reference/git-commands.md)

![Git 分支示意图](images/branch.png)
```

而对于主要在 Obsidian 内部使用、需要便捷建立笔记关联或嵌入另一篇笔记的场景，`[[...]]` 与 `![[...]]` 仍然很有价值。

这不是“标准语法一定更好”或“Obsidian 语法不好”的问题，而是**根据文档未来在哪里阅读、是否要迁移、需要哪些 Obsidian 功能来选择**。

### 实践判断流程

```mermaid
flowchart TD
    A[准备插入链接或图片] --> B{未来是否要跨 GitHub、Obsidian 等软件使用?}
    B -->|是| C[优先标准 Markdown 语法]
    B -->|主要在 Obsidian| D[标准 Markdown 或 Wikilink 均可]
    C --> E[从当前 .md 所在目录计算相对路径]
    D --> F[按选用的链接格式确认路径解析规则]
    E --> G[移动或改名文件后重新验证]
    F --> G
    G --> H[同时查看源文件与渲染结果]
```

## 十、让 Codex 整理本地 Obsidian 资料时，应验证哪些事情？

这里将之前学到的原理，变成一个可操作的知识检查方法。假设本地知识库位于 `C:\学习笔记\obsidian知识库\deepseek_harness_study`；这是一个示范性的本地路径情境，本节并未访问你的电脑或修改该目录。

在 AI 整理笔记后，你至少可以核对：

1. **文件真实存在**：不是报告说已保存，而是硬盘上真的有对应 `.md` 或图片。
2. **图片路径正确**：从存放图片引用的 `.md` 所在目录出发，能找到目标。
3. **链接目标正确**：跳转后打开的是预期文档，而不是名称相似的其他文件。
4. **移动重命名后复查**：Markdown 移动了，旧的 `../` 可能不再正确。
5. **语法和阅读器匹配**：GitHub 页面不一定支持 Obsidian 的 `[[...]]`。
6. **保留原始附件**：仅修改引用文字不能代替实际复制或迁移图片文件。
7. **报告可验证事实**：AI 应具体说明验证了什么；未验证的内容应如实指出。

这里的清单是对本节知识的总结，不是 DeepSeek Harness 仓库中逐字存在的规则，也不是写给笔记维护 Agent 的归档工作指令。

## 十一、常见错误与修正

| 常见错误 | 原因 | 修正思路 |
|---|---|---|
| 图片就在硬盘却显示不出来 | Markdown 所写位置与实际位置不一致 | 以当前 Markdown 文件为起点重新计算 |
| 把 `../` 理解成返回仓库根目录 | `../` 只返回一级，不知道仓库根在哪里 | 按目录层级一步步回退 |
| 链接从一个 Markdown 复制到另一个后失效 | 两个 Markdown 的所在目录不同 | 根据新文件位置重写链接 |
| 用 `[图片](...)` 期待直接显示图片 | 普通链接与图片嵌入写法不同 | 使用 `![替代文字](...)` |
| `[[笔记名]]` 在 Obsidian 能用但 GitHub 不行 | Wikilink 不是所有阅读器的标准功能 | 需要跨平台时考虑标准 Markdown |
| 在文件管理器移动大量图片后认为 Obsidian 必然更新引用 | 移动操作未必经 Obsidian 内部链接维护流程 | 重新检查引用，不依赖猜测 |
| 链接内写 Windows 反斜杠路径 | Markdown、GitHub 和网页路径通常使用正斜杠 `/` | 内部文档链接使用 `/` 并验证目标 |

## 十二、复习练习与答案

### 练习 1

当前文件：`好记/docs/tutorials/git.md`。

目标文件：`好记/README.md`。

A. `README.md`

B. `../../README.md`

**答案：B。** 从 `tutorials` 返回到 `docs` 再返回到 `好记`，需要两个 `../`。

### 练习 2

`git.md` 原先使用 `![截图](images/branch.png)`，后来只移动了 Markdown 文件，没有移动图片。原链接是否一定正确？

A. 不一定，需要按 Markdown 的新位置重新核对。

B. 一定正确，图片没动就不会有问题。

**答案：A。** 相对路径以当前文档的位置为基准，起点改变就可能找错位置。

### 练习 3

哪种写法是 Obsidian 常见的 Wikilink 图片嵌入？

A. `![[branch.png]]`

B. `[branch.png](images/branch.png)`

**答案：A。** `![[...]]` 是 Obsidian 的嵌入语法，普通 `[...](...)` 是链接。

### 练习 4

教材要同时在 Obsidian 和 GitHub 中阅读，哪种方法通常更适合？

A. 强制所有链接使用 `[[...]]`。

B. 优先考虑标准 Markdown 链接和图片语法，并验证相对路径。

**答案：B。** 标准 Markdown 通常具有更好的跨工具兼容性，但仍需检查实际目标路径与所用阅读器。

## 十三、本节知识总结

- **链接是引用，不是文件本身**：图片或文档必须真正存在于对应的位置。
- **相对路径从当前 Markdown 所在位置计算**：`./` 表示当前目录，`../` 表示上一级目录。
- **文件移动可能改变链接意义**：即使图片没动，Markdown 的新位置也会导致原相对路径失效。
- **标准 Markdown 与 Obsidian Wikilink 是两套相关但不同的写法**：应考虑跨工具兼容性。
- **实际验证高于凭空判断**：检查真实文件、具体路径和渲染结果，不能仅凭 AI 声称已同步就认定链接正常。

本节真实资料直接关联在对应章节中，包括 [DeepSeek Harness 根 README](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/README.md)、[DeepSeek Harness 开发指南](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/development.md)、GitHub 的 [相对链接规则](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes#relative-links-and-image-paths-in-markdown-files)，以及 Obsidian 的 [内部链接](https://obsidian.md/help/links) 与 [设置](https://obsidian.md/help/settings)。
