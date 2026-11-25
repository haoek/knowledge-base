# 第二章 · 第 2 节：Codex 怎样找到、读取和使用 AGENTS.md？

> 本节目标：理解工作目录、项目根目录、规则发现路径、多层规则、同目录覆盖文件与规则加载时机。学完后，能解释 Codex 为什么会读取某份 `AGENTS.md`，也能识别哪些规则**尚未被自动加载**。

## 2.1 从一个实际困惑开始：电脑上这么多文件，Codex 为什么知道该读哪个？

我们上一节知道：`AGENTS.md` 是用 Markdown 写的工作指令文件，但它**不会自己运行**。Codex 的运行程序按照规则查找文件、读取其中的文字，再把相关要求交给模型。你可以把它类比成新员工上岗：人事部门先确定他属于哪个项目、在哪个部门工作，再提供公司制度与部门制度；不是让他把整栋办公楼里的每一份制度读一遍。

理解这件事要先认识三个不同的“位置”：

- **当前工作目录（Current Working Directory，CWD）**：这次 Codex 从哪个文件夹开始工作。假设在 PowerShell 中执行 `cd C:\项目\好记\docs`，再执行 `codex`，初始工作目录就是 `C:\项目\好记\docs`。
- **Git 仓库根目录**：Git 将哪一个文件夹作为当前仓库的顶层。通常该目录有一个 `.git` 标记。
- **Codex 识别的项目根目录**：Codex 根据自己的配置查找项目标记之后，决定在哪个位置停止向上查找。在常见 Git 项目里，它与 Git 仓库根目录重合；特殊场景或自定义配置下可能不同。

请注意：**目录名字不会决定谁是根目录**。一个文件夹恰好叫“项目”，并不意味着 Codex 就把它当根目录。

## 2.2 先看“好记”的完整示意目录

**来源类型：完全虚构的“好记”Windows 笔记软件，用于理解原理，不是 DeepSeek Harness 仓库。**

```text
C:\项目\
└── 好记\
    ├── .git\                  ← 项目根目录标记（普通 Git 仓库的例子）
    ├── AGENTS.md              ← 全项目共同规则
    ├── package.json
    ├── docs\
    │   ├── AGENTS.md          ← 文档专用规则
    │   └── git-tutorial.md
    └── packages\
        ├── AGENTS.md          ← 软件包开发规则
        └── notes\
            └── src\
```

`.git` 通常是隐藏文件夹，它保存 Git 需要的仓库内部数据。**在 Git worktree 等情况下，`.git` 也可能是文件**。Codex 默认关心的是有没有这个标记，而不是它一定是文件夹，也不是必须实际运行 `git` 命令才能找根目录。

这张图还有一个新知识：**同一个项目可以在不同目录设置不同范围的 `AGENTS.md`**。规则文件的用途与存放位置有关。

```mermaid
flowchart TD
  A[项目根目录：好记] --> R[根 AGENTS.md：共同规则]
  A --> D[docs 目录]
  A --> P[packages 目录]
  D --> DR[docs/AGENTS.md：文档专项规则]
  P --> PR[packages/AGENTS.md：软件包专项规则]
  classDef note fill:#f3f4f6,stroke:#6b7280,color:#111827;
  class R,DR,PR note;
```

## 2.3 Codex 先怎样确定项目根目录？

假设你在 Windows 中这样操作：

```powershell
cd C:\项目\好记\docs
codex
```

Codex 当前工作目录为 `C:\项目\好记\docs`。在默认配置下，它从这里开始向上找项目根目录标记，默认标记为 `.git`：

1. 检查 `C:\项目\好记\docs`：没有 `.git`，继续向上。
2. 检查 `C:\项目\好记`：发现 `.git`，停止向上寻找。
3. 所以把 `C:\项目\好记` 识别为这次的项目根目录。

```mermaid
flowchart BT
  D[当前工作目录 C:\项目\好记\docs\n未发现 .git] -->|向上一级| H[好记目录：发现 .git]
  H -->|停止向上寻找| ROOT[将 C:\项目\好记\n认作项目根目录]
```

这个机制来自 Codex 的 `agents_md.rs` 实现：默认向上查找最近的 `.git`，也支持通过 `project_root_markers` 改成其他标记。**如果一路向上找不到任何配置的标记，默认只考虑当前工作目录的项目级指令文件**；这不代表它会把整个磁盘上的所有 `AGENTS.md` 找出来。

官方实现（随版本可能变化）：https://github.com/openai/codex/blob/main/codex-rs/core/src/agents_md.rs

### 亲自查看 Git 仓库顶层位置

在 PowerShell 中，你可以执行：

```powershell
pwd

git rev-parse --show-toplevel
```

- `pwd`：显示当前目录。
- `git rev-parse --show-toplevel`：询问 **Git** 当前仓库的顶层目录。如果当前不在 Git 仓库里，命令会失败。

注意：第二个命令是 Git 的判断结果。它通常和 Codex 默认项目根目录一致，但不应在特殊嵌套仓库、特殊工作树或自定义标记配置下，未经检查就认定完全相同。

### `.git` 在不同位置会怎样？

以下均是假设 Codex 从 `C:\项目\好记\docs` 启动，且未自定义项目根目录标记：

| 最近找到的 `.git` 在哪里 | 默认找到的项目根目录 | 为什么 |
|---|---|---|
| `C:\项目\好记` | `C:\项目\好记` | docs 没有标记，向上一级就找到 |
| `C:\项目` | `C:\项目` | 好记也没有标记，继续向上找到 |
| `C:\项目\好记\docs` | `C:\项目\好记\docs` | 当前目录就有标记，马上停下 |
| 向上都没有标记 | 回退到当前目录处理项目级规则 | 不会无限向上把所有规则都加入 |

其中有个容易遗漏的事实：**Codex 找的是标记，不一定核验它是否属于一个功能完好的 Git 仓库。** 如果某个子目录意外出现了 `.git`，可能影响上层规则的加载。

## 2.4 找到项目根目录后，怎样查 AGENTS.md？

确定项目根目录后，Codex 从项目根目录开始，沿着**通往当前工作目录的这条路径**收集规则。

还是刚才的例子：

- 项目根目录：`C:\项目\好记`
- 当前工作目录：`C:\项目\好记\docs`

在没有同层覆盖文件或特殊设置的情况下，会检查：

1. `C:\项目\好记\AGENTS.md`
2. `C:\项目\好记\docs\AGENTS.md`

**它不会在启动时顺便把 `C:\项目\好记\packages\AGENTS.md` 也加载进来。** 因为 `packages` 不是“好记 → docs”这条路径上的目录，而是 `docs` 的兄弟目录。

```mermaid
flowchart TD
  ROOT[好记/AGENTS.md\n在起点路径上] --> DOC[好记/docs/AGENTS.md\n在起点路径上]
  ROOT -.-> PACK[好记/packages/AGENTS.md\n不在这次的启动路径上]
  DOC --> MODEL[Codex 组合适用的项目规则]
```

**来源说明：** 上图是虚构项目，用来表现 Codex 的真实规则发现机制，不是 DeepSeek Harness 的目录截图。

### 如果我从根目录启动，之后让 Codex 修改 docs 呢？

这一点尤其重要：**启动时自动加载的规则**与**修改某个具体文件时需要遵守的规则**，不能混淆。

假设你从 `C:\项目\好记` 启动 Codex，启动时一般先获得根目录适用的项目规则。接着让它修改 `C:\项目\好记\docs\git-tutorial.md`。

那么 `docs\AGENTS.md` 对这个被修改文件仍然有适用意义。Codex 应当在处理该目录文件时检查相应的子目录规则；但不能声称它已经在启动那一刻自动读完了**所有**子目录规则。

这个区别在官方的 Codex 指令中也有体现：当工作涉及当前工作目录以下的子目录，或者当前工作目录以外的文件时，需要检查还有没有适用于目标文件的 `AGENTS.md`。

官方规则说明：https://github.com/openai/codex/blob/main/codex-rs/protocol/src/prompts/base_instructions/default.md

## 2.5 用户级规则在哪里？

项目规则之外，Codex 也可以加载个人层面的常用指令。Windows 默认位置通常是：

```text
C:\Users\你的Windows用户名\.codex\AGENTS.md
```

如果设置了 `CODEX_HOME`，用户级目录可能不同。这个路径**不属于“好记”项目仓库**。

例如你希望所有项目中的 Codex 都在回答技术问题时使用易懂的中文，可以把这类工作偏好放在用户级规则中。

**来源类型：虚构的用户级规则示例，不是 DeepSeek Harness 的真实规则。**

```markdown
# 我的 Codex 通用要求

- 解释技术概念时使用通俗中文。
- 专业名词第一次出现时解释含义。
- 在说明危险操作前解释影响。
- 未实际执行的检查不能声称已经通过。
```

当你在好记项目的 docs 目录启动 Codex 时，模型可能同时获得用户级偏好、项目共同规则和文档目录规则。这不是把用户目录放进项目内，而是运行程序把多层指令汇集起来。

```mermaid
flowchart TD
  U[用户级 AGENTS.md\n例如：通俗解释] --> M[本次 Codex 所用的规则集合]
  R[好记/AGENTS.md\n例如：修改后做相关测试] --> M
  D[好记/docs/AGENTS.md\n例如：教程分步骤写] --> M
  M --> T[结合本次用户任务工作]
```

## 2.6 同一个目录还可能存在 AGENTS.override.md

`override` 可以理解为“覆盖、替代”。在同一个目录中，Codex 优先检查 `AGENTS.override.md`，然后才考虑 `AGENTS.md`；如有配置，还可能考虑其他后备文件名。**同一目录通常选一个适用的文件，不是把该目录的 `AGENTS.md` 和 `AGENTS.override.md` 两份都照单加载。**

例如：

```text
C:\项目\好记\
├── AGENTS.md
└── docs\
    ├── AGENTS.md
    ├── AGENTS.override.md
    └── git-tutorial.md
```

当查到 `docs` 这一层时，会优先使用：

`C:\项目\好记\docs\AGENTS.override.md`

而不是同目录下的普通 `AGENTS.md`。

**注意**：这并不等于根目录 `C:\项目\好记\AGENTS.md` 被取消了。它替代的是**同一目录层级**的优先级较低的规则文件。

```mermaid
flowchart TD
  A[检查 docs 目录] --> B{存在 AGENTS.override.md？}
  B -->|是| C[选用 docs/AGENTS.override.md]
  B -->|否| D{存在 AGENTS.md？}
  D -->|是| E[选用 docs/AGENTS.md]
  D -->|否| F[再看配置的后备文件名，或本层无规则]
```

不要把“文件名含 override”误解为它可以覆盖一切系统安全要求。这里讨论的是**同一目录规则文件的选择顺序**。

## 2.7 规则怎样交给 AI 模型？

我们前面学习过：Codex 不只是一个 AI 模型，还包括负责读取文件、运行命令等操作的运行程序。

规则文件本身是普通文本，不是自动运行的程序。大致过程如下：

1. Codex 确定用户级指令和适用的项目级规则来源。
2. 从项目根目录到当前工作目录，按路径顺序收集项目规则文本。
3. 将这些规则作为本次会话的指导信息提供给模型。
4. 模型收到用户当前任务时，需要同时考虑这些指导信息。
5. 当任务涉及其他目录时，还应该检查那些目标文件对应的专项规则。

这叫做**加载指令**，并不是执行脚本。它也不能保证 Codex 每次都百分之百遵守所有要求。最终仍要通过文件差异、测试结果、权限审批等证据来核实。

## 2.8 修改 AGENTS.md 后，当前会话会自动更新吗？

**不能一概而论，更不能保证即时生效。** Codex 一般在建立会话时加载初始规则；修改磁盘上的文件，不意味着已经建立的模型上下文会自动、即时被替换。

最稳妥的操作是：修改规则 → 启动一个新会话（保持正确的项目/工作目录）→ 核实新会话实际采用了什么指导。已有会话也可能主动读取磁盘上修改过的内容，但这与“启动时自动加载规则”是不同的事情。

还需记住：即使某份规则真实存在，因路径不适用、文件被替代、权限问题或文件内容过长等原因，也不一定能完整进入模型上下文。Codex 项目规则加载还存在可配置的总字节预算 `project_doc_max_bytes`，因此**不是规则越多越可靠**。

## 2.9 回到真实的 DeepSeek Harness 仓库

以下是已经核实的真实文件，使用固定提交 `fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`；**这些链接是实际文件，不是虚构的“好记”项目示例**。

- 根规则完整仓库路径：`deepseek-harness/AGENTS.md`  
  https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/AGENTS.md
- 文档专项规则完整仓库路径：`deepseek-harness/docs/AGENTS.md`  
  https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/AGENTS.md
- 软件包专项规则完整仓库路径：`deepseek-harness/packages/AGENTS.md`  
  https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/packages/AGENTS.md

真实的根规则开头明确要求，在修改 `packages/` 之前阅读架构文档；进行文档工作时，遵守 `docs/AGENTS.md`。这说明仓库确实把共同要求与专项要求分开维护。

但是注意：**存在 `docs/AGENTS.md`，不等于从仓库根目录启动的 Codex 已经自动预先读取了它。** 若 Codex 要改动 `deepseek-harness/docs/` 下的文件，它应根据该目录的适用范围去检查和遵守对应规则。

## 2.10 常见混淆与纠正

| 容易误解的说法 | 更准确的理解 |
|---|---|
| 当前工作目录就是项目根目录 | 不一定。当前目录可能是项目的某个子文件夹。 |
| 文件夹名字叫“项目”，Codex 就会认作根目录 | 不会。默认主要依据 `.git` 等配置的项目标记。 |
| 只要电脑上有 AGENTS.md，Codex 都会读 | 不会。要看用户级位置、工作目录、项目根目录以及目标文件适用范围。 |
| 从根目录启动就已经读完所有子目录 AGENTS.md | 不对。启动时主要沿根目录到当前工作目录的路径读取。 |
| docs/AGENTS.md 只能在从 docs 启动时才有意义 | 不对。即使从根目录启动，修改 docs 中的文件也需要考虑其专项规则。 |
| AGENTS.override.md 会让所有上级规则失效 | 不对。它主要优先替代**同目录**的普通规则文件。 |
| 我改了 AGENTS.md，当前 Codex 一定自动采用新内容 | 不能保证。重新开会话并核实更加可靠。 |
| AGENTS.md 是可执行的脚本 | 不是。它是供支持这种机制的 Agent 读取的 Markdown 指令文件。 |

## 2.11 用 Windows 自己核实位置

你可以在 PowerShell 输入：

```powershell
# 当前终端所在目录
pwd

# Git 识别的当前仓库根目录（要求位于 Git 仓库内）
git rev-parse --show-toplevel

# 显示当前目录的隐藏文件，例如 .git
Get-ChildItem -Force
```

这些命令主要用于观察位置，不会自动修改项目文件。注意 Codex 也可能通过配置使用其他项目根目录标记，所以不要把 Git 的输出当作 Codex 在任何配置下都必然采用的结果。

### 如何检查本次会话实际有哪些规则？

可以让 Codex 报告所依据的规则路径，但**仅凭模型自己说“我已经读了”并不能作为绝对证据**。需要时可在具有相应权限的环境中查看实际文件、启动日志或相关配置，避免仅根据猜测认定它已经加载。

## 2.12 本节自测

**第 1 题：** 从 `C:\项目\好记\docs` 启动 Codex，最近的 `.git` 在 `C:\项目\好记`。默认项目根目录是哪一个？

A. `C:\项目`　B. `C:\项目\好记`　C. `C:\项目\好记\docs`

**第 2 题：** 如果 `docs` 和 `好记` 目录都存在 `.git`，从 docs 启动时默认会先选哪个？

A. 好记　B. docs　C. 项目

**第 3 题：** 在好记根目录启动 Codex 后让它修改 `docs\git-tutorial.md`，能否推断 docs 的规则已经在启动时自动加载？

A. 一定加载了　B. 不能；修改 docs 文件时仍应检查其目录规则

**第 4 题：** `docs` 下同时有 `AGENTS.md` 与 `AGENTS.override.md`，该目录通常优先选哪个？

A. 普通 AGENTS.md　B. AGENTS.override.md

**理解检查的答案与解释：** 1.B；2.B；3.B；4.B。第一、二题取决于最近的根目录标记；第三题考查“启动时自动加载”与“目标文件适用规则”的差别；第四题考查同层优先选用规则。
