# 第一章 · 仓库全貌｜第 3～5 节：目录分类、软件包与 Workspace

> **这是一份直接用于学习的教材，不是聊天记录。** 讲解按知识点组织，包含从零开始的例子、原理图、DeepSeek Harness 真实文件对照、容易混淆的概念与理解检查。可在 Obsidian 的阅读视图中查看 Mermaid 流程图。
>
> **参考版本说明**：2026-11-08 检索 DeepSeek Harness GitHub 公开仓库的 `master` 分支。页面可能继续变化；本教材没有核实并固定完整的提交哈希（Commit Hash），因此所附 GitHub `master` 链接打开时可能显示更新的内容。课堂示意图不是真实网页截图。
>
> **学习状态**：第 3 节（目录分类）已理解；第 4 节（`packages` 与 `src`）已理解；第 5 节（配置文件、包名、发布与 Workspace）已经完成基础理解检查，仍可继续补充。下一节拟学习“普通文本文件、配置文件和脚本文件的区别”。

---

## 第 3 节：为什么一个软件仓库需要不同的目录和文件？

### 3.1 先从生活中的问题开始

假设你开了一家公司，电脑里放了 1000 份资料：员工合同、财务报表、产品设计稿、客户反馈、工作制度。把它们全部堆在桌面上，最初似乎也能工作，但文件多了以后，谁都不知道应该去哪里找。

于是，你把它们分类放入“人事”“财务”“产品”“客服”等文件夹。这样做**没有改变资料本身的内容**，但让查找、修改、交接更容易了。

软件仓库也遵循类似的道理。区别只是：这里保存的除了文档，还包括**源代码、配置文件、自动化脚本、测试、图片资源**等。

- **文件**：一份具体的内容，例如 `README.md`。
- **文件夹（目录）**：装文件或其他文件夹的容器，例如 `docs/`。
- **根目录**：这个项目最外层的文件夹。假如项目是 `C:\项目\我的笔记软件`，这里的“我的笔记软件”就是项目根目录。
- **路径**：用来描述“某个文件或文件夹位于哪里”的地址。例如 `docs/architecture.md` 意味着 `docs` 文件夹里的 `architecture.md` 文件。

### 3.2 一张图看懂为什么要分类

```mermaid
flowchart TB
    A[一个软件项目] --> B[代码：实现软件功能]
    A --> C[文档：解释项目与设计]
    A --> D[规则：约束 AI 和开发流程]
    A --> E[自动化：执行重复任务]
    A --> F[配置：告诉工具如何工作]
```

**图解**：软件不仅有“功能代码”，还有指导人和 AI 如何开发的文字、自动检查工具以及控制工具行为的设置。把它们分开，有助于 Codex 在修改时知道去哪里找、哪里不该乱改。

### 3.3 看一个简化的笔记软件仓库

```text
我的笔记软件/                ← 根目录
├── src/                    ← 软件源代码
├── assets/                 ← 图片、图标等资源
├── docs/                   ← 更详细的技术说明
├── scripts/                ← 可执行的辅助程序
├── .github/                ← GitHub 平台相关配置
├── README.md               ← 项目说明书
└── AGENTS.md               ← 给支持它的 AI 开发工具看的规则
```

这是**教学示意**，并不是说每个项目都必须包含这些文件夹，也不表示 DeepSeek Harness 一定长得完全一样。

你可以把它理解为：

- `README.md` 像一本“项目入门说明书”。新来的开发者或者 Codex 首次接触项目时，可能先从这里了解项目是什么、怎样运行。
- `AGENTS.md` 像“给 AI 的长期工作规则”。例如规定修改代码前阅读某个架构文档、修改后执行哪些检查。**它不是自动执行检查的程序**；能否生效取决于当前 AI 工具是否支持并读取它。
- `docs/` 像“资料室”。当一份 README 放不下所有技术说明时，把架构、开发流程、设计约定放到这里。
- `scripts/` 像“工具间”。里面可以放完成重复操作的小程序，例如检查文件、准备构建、整理资料。脚本究竟执行什么，要查看它本身及其调用方式，不能只看名字。
- `.github/` 像“GitHub 服务专用设置室”。其中可以放 GitHub Actions 自动化工作流、议题模板等。**不是说这里每个文件都能自动运行**。
- `packages/` 常用于组织多个软件包。它不是 `src/` 的另一种叫法，第 4 节会详细区分。

### 3.4 对照 DeepSeek Harness 的真实仓库

公开仓库：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)

在 2026-11-08 的仓库根目录中，可以看到 `.agents/`、`.claude/`、`.github/`、`apps/`、`docs/`、`packages/`、`scripts/` 等目录，也能看到 `README.md`、`AGENTS.md` 和 `package.json` 等文件。这里先只研究它们的**工程职责**，不去读业务源码。

```text
deepseek-harness/           ← 真实仓库根目录（只摘录部分）
├── .github/
├── apps/
├── docs/
├── packages/
├── scripts/
├── README.md
├── AGENTS.md
├── package.json
└── pnpm-workspace.yaml
```

资料入口：

- [仓库根目录（真实在线页面）](https://github.com/deepseek-ai/deepseek-harness)
- [根目录 README.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.md)
- [根目录 AGENTS.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/AGENTS.md)
- [packages/README.md：官方写的软件包组织说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/README.md)

**一个值得注意的事实**：DeepSeek Harness 的根目录 `AGENTS.md` 明确要求修改 `packages/` 前先阅读架构文档。这说明目录并不只是为了“看着整齐”，还可以和 AI 的开发规则结合使用。

### 3.5 容易产生的误解

**误解一：Git 强制规定项目必须有 `docs/`、`scripts/`、`packages/`。**

不是。Git 负责版本管理，它不会要求所有软件必须采用这些目录名。某个项目为什么这样分类，需要结合规模、技术工具和团队规范判断。

**误解二：只要目录分得越多，项目就越规范。**

也不是。一个很小的项目拆成几十层目录，反而会增加理解成本。规范的目的不是目录数量多，而是职责清楚、容易维护。

**误解三：Codex 看见 `docs/` 就一定会主动更新文档。**

也不一定。需要明确的规则、开发流程或检查机制，才能提高文档与代码同步的可靠性。

### 3.6 这一节对“纯自然语言开发”有什么帮助？

以后你可以这样要求 Codex：

> 在修改功能之前，先说明本次工作涉及哪些目录、每个目录负责什么。新增文件应遵循已有的目录职责，不要随意在根目录堆文件。若你认为需要新建一级目录，请先解释原因。

这条要求的作用，是让你不读业务源码，也能判断 **Codex 是否把新内容放到了合理的位置**。

---

## 第 4 节：`packages/` 和 `src/` 到底有什么区别？

### 4.1 `src` 是什么？

`src` 来自英语 `source`，在软件项目里通常指 **source code（源代码）** 所在的目录。源代码就是用于描述软件功能、最终由开发工具处理或运行的代码文件。

对一个规模不大的笔记软件，下面这样的组织方式可能就足够：

```text
我的笔记软件/
├── src/
│   ├── 登录功能相关代码
│   ├── 笔记编辑相关代码
│   └── 搜索功能相关代码
└── README.md
```

上面的中文内容只是帮助理解的占位说明，并不是真实代码文件名。

### 4.2 软件越来越大时，会遇到什么问题？

假设笔记软件发展成一套很大的系统，用户账号、笔记管理、全文搜索都是较复杂的功能，而且它们有时还要被不同的应用重复使用。

这时，开发者可能决定把某些部分整理成相对独立的**软件包（Package）**。

软件包不只是“几段功能代码”。它可能包含：

- 自己的源代码（例如 `src/`）；
- 自己的说明文档（例如 `README.md`）；
- 自己的配置文件（例如 `package.json`）；
- 自己的测试文件。

你可以把软件包理解为“大型公司里负责一种业务的部门”。部门有工作成果，也有制度和说明资料。

### 4.3 两个目录可以同时存在，而且有上下级关系

```text
我的笔记软件/
└── packages/                ← 管理多个软件包
    ├── user/                ← 用户管理软件包
    │   ├── package.json    ← 这个包自己的配置
    │   ├── README.md       ← 这个包自己的说明
    │   └── src/            ← 这个包自己的代码
    ├── notes/               ← 笔记管理软件包
    │   ├── package.json
    │   └── src/
    └── search/              ← 搜索软件包
        ├── package.json
        └── src/
```

这是一张**教学示意图**。重点是：`packages` 管理多个包，而每个包又能拥有自己的 `src`。

换个角度看：

```mermaid
flowchart TD
    P[packages：多个软件包的集合]
    P --> U[user：用户管理包]
    P --> N[notes：笔记管理包]
    P --> S[search：搜索包]
    U --> US[src：用户包的源代码]
    N --> NS[src：笔记包的源代码]
    S --> SS[src：搜索包的源代码]
```

**核心区别**：

- `src/` 主要回答：**源代码在哪里？**
- `packages/` 主要回答：**多个软件包如何组织？**

因此，它们完全不冲突。一个项目可以有多个 `src/`，分别位于不同软件包内部。

### 4.4 DeepSeek Harness 的真实例子

DeepSeek Harness 的仓库中有路径：

`packages/core/tools/package.json`

打开它：[查看 tools 包的真实 package.json](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/package.json)

其中的名称是：

```json
{
  "name": "@deepseek-ai/dsh-tools"
}
```

此处只摘取一个已经核实的字段，不是完整文件。这说明：**文件夹路径叫 `packages/core/tools/`，包名却可以叫 `@deepseek-ai/dsh-tools`。** 包名并不要求照着文件夹路径取。

DeepSeek Harness 还有一份专门说明分组方式的 `packages/README.md`。你可以先认识“分组”这个工程思想，而不用现在深入每个包的源码。

### 4.5 什么时候应该使用 `packages/`？

没有一个对所有项目都适用的标准答案。

对于简单软件，直接用根目录 `src/` 可能最清楚。随着项目扩大，如果确实存在多个**需要相对独立地管理、复用或维护**的部分，再考虑 `packages/`。

因此，正确的学习目标不是“以后任何项目都照搬 DeepSeek Harness 的 `packages/`”，而是学会让 Codex解释 **为什么这个项目需要或不需要分包**。

---

## 第 5 节：配置文件、包名、发布和 Workspace（工作区）

这一节知识较多。顺序是：**先理解配置文件 → 认识软件包配置 → 区分发布与 GitHub 推送 → 理解为何需要 Workspace。**

### 5.1 什么是配置文件？

假设你用一款笔记软件，设置了：语言为中文、外观为深色、自动保存开启。第二天打开软件，这些设置仍然存在。一种常见的实现办法，是让软件把设置保存到文件里，之后再读取。

例如，假设有一个 `settings.json`：

```json
{
  "language": "zh-CN",
  "theme": "dark",
  "autoSave": true
}
```

逐项解释：

| 内容 | 通俗意思 |
| --- | --- |
| `language` | 要使用什么语言 |
| `zh-CN` | 简体中文 |
| `theme` | 界面外观主题 |
| `dark` | 深色主题 |
| `autoSave` | 是否自动保存 |
| `true` | 是、开启 |

`JSON` 是一种组织数据的**文本格式**：它有专门的书写规则，方便程序正确读取。上面是教学中的假设配置，不是 DeepSeek Harness 的实际文件。

**重点：文件本身不会主动工作。**

```mermaid
flowchart TD
    A[配置文件写着 theme 为 dark] --> B{软件有没有读取并使用这个设置？}
    B -->|有| C[软件可能切换到深色界面]
    B -->|没有| D[仅有这个文件并不会让界面改变]
```

就像墙上贴一张“八点开门”的纸条，纸条不会自己打开门。需要有人看到并照做。配置文件同理：必须有相应的软件或工具读取、理解和使用。

### 5.2 `package.json` 是什么？

`package.json` 是 Node.js / JavaScript 软件包生态里常见的配置文件。它告诉包管理工具：这个包叫什么、版本是什么、需要哪些别的包、有哪些可执行的开发命令等。

DeepSeek Harness 根目录 `package.json` 的部分真实字段（只保留已核实的项目）：

```json
{
  "name": "@deepseek-ai/dsh-root",
  "version": "0.2.2-alpha.3",
  "private": true,
  "packageManager": "pnpm@11.28.5"
}
```

真实位置：[仓库根目录 package.json](https://github.com/deepseek-ai/deepseek-harness/blob/master/package.json)

**解释每个字段：**

- `name`：软件包名称。
- `version`：软件包版本标识。版本号不等于 Git 提交编号，它们是不同的信息。
- `private`：是否禁止对应软件包通过包管理工具的常规发布机制被发布；设置为 `true` 有助于避免意外发布。
- `packageManager`：项目希望使用的包管理工具及其版本。这里是 pnpm。

### 5.3 `@deepseek-ai/dsh-root` 为什么不是一个文件夹？

把名字拆开来看：

```text
@deepseek-ai / dsh-root
     │            │
     │            └── 具体软件包名字
     └─────────────── 命名空间（scope），用于名称分组
```

这种包含 `@` 和 `/` 的写法，是 npm 包名的一种命名规则。`/` 出现在包名里，**不代表 GitHub 仓库中必须有两个同名文件夹**。

`@deepseek-ai/dsh-root` 是 DeepSeek Harness **根目录这个包的名称**，它的 `package.json` 就放在 `deepseek-harness/` 根目录。

此外，**配置文件写了包名，不等于这个包已经发布到了 npm 网站**。项目可以先在本地使用这个名字。

### 5.4 “整个软件项目”和“其中一个软件包”有什么关系？

一个项目可以只对应一个软件包，也可以包含多个软件包。好比“一家公司”可以只有一个部门，也可以有好几个部门。

```text
我的笔记软件/                   ← 整个仓库
├── package.json             ← 根目录自己的包配置
└── packages/
    ├── user/
    │   └── package.json     ← user 包的配置
    └── notes/
        └── package.json     ← notes 包的配置
```

所以：**同一个仓库中出现多个 `package.json` 非常正常。** 根目录的 `private: true` 也不等于这些子软件包都自动被禁止发布；每个子包需看自己的配置和实际发布流程。

### 5.5 软件包注册中心是什么？为什么会“发布软件包”？

想象你写了一套实用的 Markdown 转换功能，其他程序员也想使用它。你可以把这套功能整理为一个软件包，放到供开发者获取的网上服务中。

这种服务叫**软件包注册中心（Package Registry）**，例如 [npm Registry / npm 网站](https://www.npmjs.com/)。它提供包的存储、查找和分发能力。

这和手机应用商店有一点相似，但里面很多包不是直接打开的完整应用，而是给别的软件使用的功能代码。

```mermaid
flowchart TB
    A[开发者做好一个软件包] --> B[使用发布命令]
    B --> C[npm 软件包注册中心]
    C --> D[其他开发者用安装命令获取]
    D --> E[在自己的软件中使用这个包]
```

在 npm 的常见用法中：

- `npm publish`：**尝试发布**当前软件包；需要符合发布权限和规则。
- `npm install 包名`：**安装**指定的软件包。

这些是**教学中的命令例子，不需要现在执行**。尤其是 `publish` 具有对外发布的含义，不应随意要求 Codex 实际运行。

### 5.6 GitHub 上公开代码，不等于 npm 包已发布

最容易混淆的两件事：

| 操作 | 实际含义 |
| --- | --- |
| `git push` | 将 Git 提交发送到远程 Git 仓库，例如 GitHub |
| `npm publish` | 将一个符合要求的软件包发布到 npm 注册中心 |

**GitHub 仓库是否公开**，由 GitHub 的可见性设置控制；**npm 包是否可以常规发布**，与包配置、权限和发布流程有关。

特别是 `"private": true`：

- 它**不会**自动把公开的 GitHub 仓库变成私有仓库；
- 它用于阻止**对应软件包**被 npm 直接发布；
- 也不意味着项目不能以其他形式提供给用户。

### 5.7 如果一个项目有很多软件包，会遇到什么麻烦？

回到笔记软件。假设有三个包：

- `user`：管理用户账号；
- `notes`：管理笔记；
- `search`：搜索笔记。

它们都在一个仓库里。问题是：**仅仅把三个文件夹摆在一起，不代表包管理工具就知道它们属于同一组、应该怎样相互引用。**

例如，`search` 搜索功能需要向 `notes` 获取笔记数据。如果两个包相互独立，开发者就需要另外处理这层联系。

这时，Workspace（工作区）就很有用。

### 5.8 Workspace 的定义——不是文件夹，而是一种管理机制

我们讨论的 **pnpm Workspace**，意思是：让包管理工具把同一个项目里的多个软件包识别成一组，便于统一安装、管理及建立包之间的本地依赖关系。

把它想成一个公司总部的“部门名册 + 协作规则”：

- 它知道哪些部门（软件包）属于公司；
- 允许部门之间按规则共享工作成果（一个包使用另一个包的功能）；
- 提供从总部统一管理的便利；
- **但不会把三个部门合并成一个部门**。

```mermaid
flowchart TD
    W[Workspace：工作区统一管理]
    W --> U[user 软件包]
    W --> N[notes 软件包]
    W --> S[search 软件包]
    S -.->|需要使用 notes 提供的功能| N
```

**请特别区分**：

- `packages/` 是一个物理文件夹；
- `package.json` 是描述具体软件包的配置文件；
- Workspace 是把多个软件包组织起来管理的**机制**；
- npm 网站的 Registry 是**网上的包分发服务**；
- 这四者不是同一个东西。

### 5.9 pnpm 怎样知道哪些目录属于工作区？

pnpm 是包管理工具。你可以理解为一位“软件包管理员”：帮助项目安装、组织、连接软件包，也能根据项目设置执行一些相关命令。

pnpm 使用项目根目录的 `pnpm-workspace.yaml` 文件，来声明工作区的成员范围。

例如，在**教学示例**中：

```yaml
packages:
  - "packages/*"
```

这里的意思是：从 `packages/` 下选择符合规则、具有有效软件包配置的子目录，作为工作区成员。

`*` 是**通配符**。可以把它理解为“用来匹配不同目录名称的占位符”。`packages/*` 可以匹配 `packages/user`、`packages/notes` 这样的一层目录。

现在对照 DeepSeek Harness 的真实配置：

```yaml
packages:
  - vendor/*
  - packages/*/*
  - native/system
  - native/system/packages/*
  - apps/*
  - benchmarks
  - website
  - python/sdk-runtime
```

这段摘自 [DeepSeek Harness 的 pnpm-workspace.yaml](https://github.com/deepseek-ai/deepseek-harness/blob/master/pnpm-workspace.yaml) 的工作区成员部分；真实文件后面还有其他配置。它表示符合要求的成员并不一定都在 `packages/`，也可以位于 `apps/`、`website/` 等目录。

例如：

```text
packages/*/*
         │ │
         │ └── 第二层目录名称
         └──── 第一层目录名称

packages/core/tools   ← 可以匹配
packages/core/session ← 可以匹配
```

注意：**路径匹配，只表示它被列入寻找候选目录的范围**。还需要满足包管理工具对有效软件包等条件，不能因为建立了一个空文件夹就自动获得完整包的能力。

### 5.10 Workspace 怎样让两个软件包协作？

继续用笔记软件举例：`search` 必须使用 `notes` 包的功能。

在 `search/package.json` 里，可以出现这样的教学配置：

```json
{
  "dependencies": {
    "my-notes": "workspace:*"
  }
}
```

逐行理解：

- `dependencies`：依赖清单。意思是“我的这个包工作时需要哪些别的包”。
- `my-notes`：这里假设是 `notes` 软件包在它自己的 `package.json` 中声明的名字。
- `workspace:*`：告诉 pnpm 只接受**当前工作区里的本地软件包**作为这个依赖；`*` 在这里是工作区版本匹配的写法，不是文件夹路径通配符。

**结果**：不必为了让两个本地包协作，就先把 `notes` 上传到 npm 网站。假如工作区里找不到满足要求的 `my-notes`，pnpm 会报告依赖问题，而不是把它当作普通网上包随意替代。

这是 pnpm 的 **Workspace Protocol（工作区依赖写法）**，可参见 [pnpm 官方工作区文档](https://pnpm.io/workspaces)。

真实的 DeepSeek Harness 也在使用这种机制。例如：

`packages/core/tools/package.json`

其中 `dependencies` 中可见：

```json
{
  "dependencies": {
    "@deepseek-ai/dsh-brand": "workspace:*"
  }
}
```

这段仅摘录了一个实际依赖，其他配置没有展示。你无需去阅读 `dsh-brand` 的源代码，只要理解：`tools` 包明确声明需要使用同一工作区内的另一个包。

### 5.11 `package.json` 里也有 `workspaces`，与 pnpm-workspace.yaml 有什么关系？

**是的，`workspaces` 可以是根目录 `package.json` 中的一个字段。** 它常见于 npm 等工具识别多软件包项目的配置。

DeepSeek Harness 的根目录 `package.json` 包含：

```json
{
  "workspaces": [
    "vendor/*",
    "packages/*/*",
    "native/system",
    "native/system/packages/*",
    "apps/*",
    "website"
  ]
}
```

不过 DeepSeek Harness 当前标明使用的是 `pnpm@11.28.5`，并且另有 `pnpm-workspace.yaml`。**不能简单地认为两个列表完全相同**：从真实文件可以看到 `pnpm-workspace.yaml` 还包含 `benchmarks`、`python/sdk-runtime` 等目录。

对理解来说，先记住：

- `package.json` 的 `workspaces` 是一种声明工作区成员的方法；
- **研究 pnpm 的工作区时，重点看其 `pnpm-workspace.yaml`**；
- 两个文件的成员列表未必一致，是否产生问题要依据项目使用的工具版本和实际行为进一步验证，不应自行断言。

### 5.12 Workspace 并不是什么都能做

Workspace **能帮助管理**多个软件包，但它不会自动完成下面这些事：

- 不会把多个包的源代码自动合并成一个包；
- 不会因为写了 `workspace:*` 就自动证明功能正确；
- 不会自动解决所有包之间的设计冲突；
- 不会自动替你创建 GitHub CI 或 Git 分支保护规则。

这些属于后续的**测试、架构和自动化**主题。正因为各工具有各自的职责，仓库才需要多种不同的配置与规范文件。

### 5.13 一张表把所有概念区分开

| 名称 | 通俗理解 | 主要回答的问题 |
| --- | --- | --- |
| 仓库 | 保存项目文件、可由 Git 管理版本的地方 | 整个项目在哪里？ |
| `src/` | 常见的源代码目录 | 代码放在哪里？ |
| `packages/` | 多个软件包的组织目录 | 多个包怎样摆放？ |
| 软件包（Package） | 含代码及相关配置的可管理单元 | 这是系统里的哪一部分？ |
| `package.json` | 软件包的配置文件 | 这个包叫什么、需要什么？ |
| Workspace | 多个本地包的统一管理机制 | 哪些包一起管理、怎样互相使用？ |
| `pnpm-workspace.yaml` | pnpm 工作区的配置文件 | pnpm 要去哪里找工作区成员？ |
| `workspace:*` | pnpm 的本地工作区依赖写法 | 这个包要使用哪个本地包？ |
| npm Registry | 软件包分发服务 | 去哪里安装或发布软件包？ |
| GitHub | 代码托管与协作平台 | Git 提交如何共享、审核和管理？ |

---

## 知识巩固与练习

这些是**教材练习题，不是课堂聊天记录或提问原文**。作答时可以连同新疑问一起发给教学会话，不需要任何自动提交按钮。

### 练习 1：目录是否越多越好？

一个只有十几个文件的简单工具项目，是否一定要照搬 DeepSeek Harness 的全部目录？说明理由。

### 练习 2：一个项目能有多个 `src/` 吗？

假设 `packages/user/` 和 `packages/notes/` 内部分别有自己的 `src/`，这是否合理？为什么？

### 练习 3：配置文件是否自己工作？

只新建 `settings.json` 并写入 `"theme": "dark"`，软件就一定变成深色吗？为什么？

### 练习 4：软件包名和文件夹名必须相同吗？

`packages/core/tools/package.json` 中写着 `"name": "@deepseek-ai/dsh-tools"`，是否需要把文件夹改成 `dsh-tools`？

### 练习 5：`private: true` 到底限制什么？

根目录设置了 `"private": true`，是否会自动把 GitHub 仓库设为私有？是否自动禁止所有子软件包发布？

### 练习 6：Workspace 的范围

如果 `pnpm-workspace.yaml` 写着 `packages/*/*`，`packages/core/tools` 是否处于匹配范围内？`apps/desktop` 是否由这一条规则匹配？

### 练习 7：Workspace 会合并包吗？

一个工作区有 `user`、`notes`、`search` 三个软件包，配置工作区后它们会不会自动合并为一个？

### 练习 8：本地依赖为什么不必先发布？

如果 `search` 要使用同一工作区的 `notes` 包，为何可以使用 `workspace:*`，而不必先把 `notes` 发布到 npm 网站？

<details>
<summary>参考要点（先自己想一想，再展开）</summary>

1. 不一定。目录应服务于项目实际规模和职责划分。
2. 合理。每个软件包可以有自己的源代码目录。
3. 不一定。需要软件读取并处理设置。
4. 不需要。包名与仓库内的文件夹名称可以不同。
5. 不会自动改变 GitHub 可见性，也不自动决定所有子包是否能发布。
6. `packages/core/tools` 可匹配；`apps/desktop` 不受这一条 `packages/*/*` 匹配（但可以被其他规则匹配）。
7. 不会。它们仍然是不同包，只是一起管理。
8. 工作区管理工具能定位并连接本地成员包；`workspace:*` 要求使用工作区内的包。

</details>

---

## 对你将来指挥 Codex 开发软件的实际帮助

以后你面对新仓库，可以不看业务代码，先要求 Codex回答：

1. 这个仓库根目录有哪些重要文件夹？它们各自放什么？有没有职责混乱？
2. 它是一个软件包，还是包含多个软件包？有哪些证据（例如 `package.json`、工作区配置）？
3. 若有多个包，它们为什么分开？通过什么配置建立依赖关系？
4. 某个配置字段是谁读取的，管理哪个范围，修改后通过什么方法验证生效？
5. 新功能应该放入现有哪个位置，还是有充分理由需要新建一个包？

**特别重要**：Codex 可以帮助执行这些调查和修改，但规范不能只靠它口头声称“已经遵守”；后续课程会教你建立独立的测试、检查和合并条件。

---

## 已核查的官方参考资料

> 以下是教材中真实仓库事实的核对入口。参考日期：2026-11-08。链接指向 `master`，因此未来内容可能变化；如果要长期精确追溯，应在后续实战中记录具体提交哈希并替换为对应固定版本链接。

1. [DeepSeek Harness GitHub 根目录](https://github.com/deepseek-ai/deepseek-harness)
2. [根目录 AGENTS.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/AGENTS.md)
3. [packages/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/README.md)
4. [根目录 package.json](https://github.com/deepseek-ai/deepseek-harness/blob/master/package.json)
5. [pnpm-workspace.yaml](https://github.com/deepseek-ai/deepseek-harness/blob/master/pnpm-workspace.yaml)
6. [packages/core/tools/package.json](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/package.json)
7. [npm 官方 package.json 文档（包含 private、workspaces 等字段）](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/)
8. [pnpm 官方 Workspace 文档](https://pnpm.io/workspaces)

**插图说明**：本教材当前使用 Mermaid 图和文本目录树，Obsidian 可以直接渲染；尚未嵌入从用户 Chrome 浏览器采集的真实 GitHub 截图，不能把示意图当成截图。若以后取得真实截图，应保存到对应章节的 `images/` 下，并补充图片拍摄日期、页面 URL、分支或提交信息。
