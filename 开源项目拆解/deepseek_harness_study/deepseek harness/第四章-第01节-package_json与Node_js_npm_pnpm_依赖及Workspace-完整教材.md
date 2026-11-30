# 第四章 · 第01节：`package.json` 是什么？Node.js、npm、pnpm、依赖与 Workspace 的完整关系

> **课程**：DeepSeek Harness 工程学习课程 · 第四章《工程配置》  
> **学习状态**：课堂讲授及追问结束。本教材纳入本节首次讲解、全部补充答疑与易错题纠正。  
> **适用读者**：刚接触 JavaScript 工程化、需要逐个解释术语的初学者。  
> **真实仓库版本**：`deepseek-ai/deepseek-harness`，固定提交 `fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`。  
> **来源区别**：本教材将「真实 DeepSeek Harness 文件」「官方工具机制」「虚构好记项目示例」「示意性终端输出」分别注明。下列“好记”、`package-a`、`package-b` 均为虚构教学示例，不代表 DeepSeek Harness 真实文件与软件包。

## 学习目标

读完后，应当能够解释：

- JavaScript（JS）与 TypeScript（TS）属于编程语言，Node.js 属于运行环境，V8 是 JavaScript 引擎，npm 与 pnpm 属于包管理器。
- 为什么安装 Node.js 时通常同时得到 npm，却不等于 npm 承担 JavaScript 执行。
- `package.json` 中 `name`、`version`、`private`、`packageManager`、`engines`、`scripts`、`dependencies`、`devDependencies` 的作用。
- 为什么开发、构建、测试用的依赖和最终运行程序时用的依赖可以不同。
- pnpm 的共享存储、依赖安装优化、严格依赖结构与 Workspace 的实际意义。
- `pnpm install` 如何完成依赖解析、获取文件、组织目录和建立文件系统链接；为什么这不是“为每个软件包建立互联网网络连接”。
- 直接依赖与间接依赖的区别；依赖 B 作为 A 的依赖时，B 为什么不自动写进你项目的 `package.json`。
- `pnpm-workspace.yaml` 为什么是把多个软件包纳入**一个 Workspace**，而不是配置几条路径就创建几个 Workspace。

---

## 一、先给所有名字分配一个明确的角色

初学者遇到的第一个困难是：JS、TS、Node.js、npm、pnpm 经常同时出现，看起来像是同一种东西。其实它们解决的问题完全不同。

| 名称 | 它是什么 | 主要解决什么问题 | 常见具体例子 |
|---|---|---|---|
| **JavaScript / JS** | 编程语言 | 按什么语法写程序 | `hello.js` |
| **TypeScript / TS** | 在 JavaScript 基础上增加类型检查等能力的语言 | 开发时怎样减少某些类型错误 | `hello.ts` |
| **V8** | JavaScript 执行引擎 | 怎样执行 JavaScript | Node.js、Chrome 使用的引擎 |
| **Node.js** | JavaScript 运行环境 | 在浏览器之外怎样执行 JS，并访问文件、网络等功能 | `node hello.js` |
| **npm** | 包管理器及相关生态工具 | 怎样安装和管理项目的软件包、运行登记的脚本 | `npm install` |
| **pnpm** | 另一种包管理器 | 在包管理基础上优化共享存储、依赖组织与多包项目管理 | `pnpm install` |
| **`package.json`** | JSON 格式的软件包配置文件 | 把项目名称、版本、依赖和常用脚本写下来 | `"scripts": {"build": "..."}` |
| **Workspace** | 多软件包协同管理机制 | 怎样在同一个仓库内管理多个相关的软件包 | `apps/web`、`packages/shared` |

**重要结论**：JS 和 TS 主要是“写什么代码”；V8 和 Node.js 主要是“怎么运行代码”；npm 和 pnpm 主要是“怎么准备软件包与工具”。它们不能互相替代。

```mermaid
flowchart TD
  A[程序员] --> B[JavaScript .js]
  A --> C[TypeScript .ts]
  C --> D[类型检查与必要的转换]
  D --> B
  E[npm 或 pnpm] --> F[安装项目所需依赖]
  F --> B
  B --> G[Node.js 运行环境]
  G --> H[V8 引擎执行 JavaScript]
  G --> I[文件 网络 进程等运行时 API]
```

*图1：这些工具在常见 Node.js 后端开发流程中的角色。图中是逻辑关系，实际编译、构建、部署可以采用不同方案。*

### 1. JavaScript 源代码为什么不等于正在运行的程序

例如，在 `C:\项目\好记\hello.js` 写下：

```javascript
const a = 10;
const b = 20;
console.log(a + b);
```

源文件只是磁盘上的文字。可以使用 Node.js 执行它：

```powershell
node hello.js
```

示意结果为 `30`。浏览器也能执行合适的 JavaScript；并不是所有 JS 都必须由 Node.js 执行。前端 JavaScript 代码通常最终交给浏览器运行，后端 JavaScript 则常由 Node.js 等运行时执行。

### 2. TypeScript 与 JavaScript 的区别

同一个加法函数可以写成：

```javascript
// JavaScript
function add(a, b) { return a + b; }
```

```typescript
// TypeScript
function add(a: number, b: number): number { return a + b; }
```

`a: number` 告诉 TypeScript 检查工具 `a` 应是数字。输入 `add("hello", 20)` 时，通常会得到类型问题的提示。JavaScript 本身不使用这里的 TypeScript 类型标注。许多项目会先对 TS 做类型检查和代码转换，最终执行 JS；现代 Node.js 也有一定直接处理 TypeScript 语法的能力，但**直接处理语法**不代表完整类型检查，也不代表所有 TS 特性在任何 Node.js 版本中都无需构建。要按项目实际要求选择方法。

---

## 二、“引擎”究竟是什么意思？V8 与 Node.js 不是一回事

软件领域的**引擎（Engine）**通常指一套负责某类核心工作的组件。引擎不是统一的文件格式，也不是一个固定大小的程序。JavaScript 引擎负责执行 JS；搜索引擎负责搜索与索引；数据库存储引擎负责数据存取；游戏引擎则可能是集成很多能力的大型平台。

以汽车类比：发动机负责动力，但汽车除了发动机还需要刹车、方向系统等。类似地，**V8 是 Node.js 的核心 JavaScript 执行组件之一，Node.js 还提供大量程序实际工作需要的能力**。

```mermaid
flowchart TB
  P[你的 JavaScript 后端程序] --> N
  subgraph N[Node.js 运行环境]
    V[V8 JavaScript 引擎]
    API[文件 网络 路径 进程等 API]
    EV[事件循环与其他底层组件]
  end
  N --> OS[操作系统 文件系统 网络等资源]
```

*图2：Node.js 不等于 V8；该图是帮助建立概念的简化框图。*

例如，Node.js 自带文件读取模块：

```javascript
import { readFile } from 'node:fs/promises';
const content = await readFile('笔记.md', 'utf8');
console.log(content);
```

`node:fs/promises` 是 Node.js 内置模块，不是为了使用它就必须通过 npm 安装一个同名第三方包。程序当然需要适当的文件路径与读取权限。这里的 **API** 就是 Node.js 提供给开发者调用的功能接口。

还要特别避免误解 `package.json` 里的 `engines`：

```json
"engines": { "node": ">=24.9.0" }
```

这里是在声明所需 Node.js 的版本范围，不是在指定 V8 引擎的名字。`>=` 表示“大于或等于”。

---

## 三、为什么安装 Node.js 后通常也能使用 npm？

Node.js 官方的常见安装程序通常会把 **npm 一起安装**。所以在 Windows 终端中可分别尝试：

```powershell
node -v
npm -v
```

但它们职责不同：

- `node`：执行合适的 JavaScript 程序。
- `npm`：安装项目依赖、管理软件包，以及运行项目在 `package.json` 中登记的命令。
- `pnpm`：同类包管理工具，通常需要另行准备或通过适当的管理工具启用。

例如：

```powershell
node hello.js
```

执行 `hello.js` 时，并不需要先去安装一个叫 `javascript` 的 npm 软件包。**JavaScript 是语言，不是每次执行 JS 都要额外安装的第三方依赖。**

### npm、pnpm 与 npm 注册表还不是一回事

`npm` 既用于指包管理器名称，也经常出现在软件包注册表服务的名称中；但在理解依赖时要把它们分开：npm 与 pnpm 是软件工具，而**注册表（Registry）**是提供软件包元数据和下载内容的服务。pnpm 通常也可以从 npm 注册表安装包，并不是使用一种完全不相容的 JavaScript 包。

例如，虚构项目要安装一个真实存在的 HTTP 请求工具包 `axios`：

```powershell
npm install axios
# 或选择 pnpm
pnpm add axios
```

两条命令目的相近，但锁文件和依赖目录的组织机制可能不同；**不要在现有项目里未经验证地随意交替使用 npm、pnpm 来维护依赖**。

---

## 四、真实的 DeepSeek Harness `package.json` 应该怎样读？

**固定版本真实路径**：`deepseek-harness/package.json`。  
**来源**：[查看该提交中的文件](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/package.json)

以下是原文件中相关字段的**有选择节选**，不是它的全部配置：

```json
{
  "name": "@deepseek-ai/dsh-root",
  "version": "0.2.2-rc.1",
  "private": true,
  "packageManager": "pnpm@11.28.5",
  "engines": { "node": ">=24.9.0" },
  "scripts": {
    "build": "tsx scripts/build.ts",
    "verify-md-links": "tsx scripts/verify-md-links.ts"
  }
}
```

**字段逐项理解**：

| 字段 | 意思 | 最常见的误解 |
|---|---|---|
| `name` | 软件包名称，例如 `@deepseek-ai/dsh-root` | 误认为它一定是仓库文件夹路径 |
| `version` | 这个包的版本标识 | 误认为本教材固定提交里的值就是今天的最新版 |
| `private: true` | 避免将此包按正常流程发布到 npm 注册表 | **不意味着** GitHub 仓库是私有仓库 |
| `packageManager` | 指定包管理器名称及版本 | 误认为有了 pnpm 就不需要 Node.js |
| `engines` | 声明运行环境版本要求 | 误认为等于 V8 引擎设置或自动安装 Node.js |
| `scripts` | 给常用项目操作登记命令 | 误认为写在这里就自动执行 |
| `dependencies` | 通常用于生产运行阶段需要的依赖 | 误以为开发时不需要安装 |
| `devDependencies` | 通常用于开发、测试、构建的依赖 | 误以为生产环境绝对不能安装 |

### `scripts` 如何调用真实程序？

如果项目登记：

```json
"scripts": { "verify-md-links": "tsx scripts/verify-md-links.ts" }
```

在环境、依赖、工作目录都准备好时：

```powershell
pnpm run verify-md-links
```

意味着让 pnpm 找到并执行对应脚本。`tsx` 是执行 TypeScript 脚本的工具，`scripts/verify-md-links.ts` 才是仓库里的真实检查程序。**登记命令不等于命令已成功执行；真实结果仍要查看终端日志和退出状态。**

在 DeepSeek Harness 的固定提交中，另一个真实脚本是：

```json
"test:docs": "tsx scripts/run-gates.ts doc-quick"
```

它的作用是以 `doc-quick` 模式调用检查调度器，而不是让模型自动编写所有文档。

---

## 五、dependencies 与 devDependencies 为什么要分开？

最关键的思路：**开发软件需要的工具，不一定是用户使用成品软件时需要的工具。**

用面包店举例：做面包可能需要烤箱、搅拌机；顾客吃面包不需要把烤箱买回家。类似地，开发者需要编译器、测试框架，但生产服务器只运行已构建好的 JS 时，不一定再需要这些工具。

四种工作阶段：

1. **开发（Development）**：写和修改代码，例如编写 TS 的笔记查询逻辑。
2. **构建（Build）**：把源码转换、组合成可交付的形式，例如转换 TS、打包网页静态文件。简单 JS 项目不一定要单独构建。
3. **测试（Test）**：运行自动化检查，确认程序符合预期。开发、测试、构建可以反复交错进行，并不是永远只能按固定顺序进行一次。
4. **运行（Runtime）**：成品实际提供业务能力，例如用户通过“好记”后端查询笔记。

### 虚构“好记”后端示例

*下列代码只是展示分类的教学示例，并未安装或运行这些依赖，也不是 DeepSeek Harness 的真实配置。版本号仅为示意，具体兼容性请以项目实际依赖确定。*

```json
{
  "name": "haoji-server",
  "version": "1.0.0",
  "scripts": {
    "build": "tsc",
    "test": "vitest run",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "better-sqlite3": "^12.0.0"
  },
  "devDependencies": {
    "typescript": "^5.9.0",
    "vitest": "^3.0.0"
  }
}
```

- `better-sqlite3`：假设本软件运行时确实直接用它访问 SQLite，那么是运行时依赖。
- `typescript`：假设只在开发或构建时进行 TypeScript 类型检查与编译，则是开发依赖。
- `vitest`：假设只在测试阶段运行，则是开发依赖。

```mermaid
flowchart TD
  A[开发电脑] --> B[安装运行依赖与开发依赖]
  B --> C[编写 TS 和运行 Vitest 测试]
  C --> D[使用 TypeScript 工具及其他工具构建]
  D --> E[生成 JavaScript 构建产物]
  E --> F[交付给生产运行环境]
  F --> G[Node.js 运行 JavaScript]
  H[仍需的生产依赖 例如数据库驱动] --> G
```

*图3：一种常见部署方式：开发/CI 先构建，生产环境运行构建产物。不是所有软件的唯一流程。*

**边界情况**：如果服务器自己也要构建 TS，构建时仍要具备构建依赖；如果生产程序直接依赖 `tsx` 等工具来运行 TS，相关工具也可能是生产运行必需项。`dependencies` 与 `devDependencies` 是为了描述主要用途，并非任何情况下都存在绝对的物理隔离。npm 的安装还可以通过选项省略开发依赖，省略的是安装到磁盘的范围，不代表开发依赖永远不会用于构建。

### 包管理器到底管理谁的包？

npm 和 pnpm **主要管理当前软件项目所使用的第三方软件包，也管理正在开发的软件包的依赖和脚本**，并不是只管理“Node.js 自身的组件”。

- Node.js 内置 `node:fs`、`node:path` 等模块，通常无需 npm 安装。
- 项目直接用第三方数据库驱动时，通常要在自己的依赖中声明并安装。
- TS 编译器、Vitest 等开发工具同样可以作为依赖安装。
- 你自己开发的公共库也可以有 `package.json`，成为别的项目可使用的软件包。
- 浏览器前端项目也可能用 npm/pnpm 在开发阶段安装构建工具和前端依赖，而最终用户浏览网页时不需要安装 Node.js。

---

## 六、为什么有了 npm，还要 pnpm？

**结论**：不是 npm 无法工作，而是两种工具选择了不同的依赖管理实现。npm 足以处理大量普通项目；pnpm 特别重视依赖文件复用、默认依赖布局与多包项目体验。

### 1. 节省重复占用的磁盘空间

假设项目 A、B、C 都依赖同一版本的某软件包，各自保留完整独立副本会重复占空间。pnpm 使用**共享内容存储（Content-addressable Store）**，尽量复用相同内容的文件；再通过硬链接、符号链接或系统支持的其他机制，为项目提供可用的依赖目录。

- **硬链接**：同一份文件数据可以通过多个文件路径访问；不等于 Windows 桌面上的普通快捷方式。
- **符号链接**：一种指向其他文件或目录位置的文件系统链接。
- **缓存**：已经取得过的内容可留在本机用于以后复用。npm 也有缓存，所以不能说 npm 每次安装同一包都必须重新联网下载。

这种优化不意味着每次安装都一定更快；性能仍受网络、磁盘、操作系统、缓存状态和安装脚本影响。

### 2. 更重视声明依赖的边界

依赖 A 自己需要 B，但你的项目只声明了 A，你的代码直接导入 B 就是不可靠的“未声明依赖”。pnpm 的默认链接式安装布局通常只把项目直接声明的依赖连接到项目根级 `node_modules`。这可使遗漏直接声明的问题更容易暴露，但**不是编辑器层面的强制禁写**，也不是在所有配置下都能绝对阻止访问间接依赖。兼容性提升（hoisting）、`nodeLinker` 和其他配置可影响可见性。

### 3. 多软件包的 Workspace 管理

一个仓库里可有前端、后端、工具包和其他内部包，各自有 `package.json`，由一个 Workspace 协同管理；npm 也有 Workspace 功能，pnpm 提供自己的过滤命令、`workspace:` 依赖协议与工作区管理机制。

### 4. 为什么必须尊重项目自己的包管理器

DeepSeek Harness 的固定版本配置了 `"packageManager": "pnpm@11.28.5"`。因此应优先依据该项目的安装说明使用相应 pnpm 版本，不要无理由把它随意换成 npm 并引入另一种锁文件。包管理器默认安装结构、锁文件格式和工作区行为并不完全一样。

---

## 七、Workspace 详细讲解：多条路径不是多个工作区

**固定提交真实文件**：`deepseek-harness/pnpm-workspace.yaml`。  
来源：[查看固定版本文件](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/pnpm-workspace.yaml)

其中包含这些真实配置项（节选，省略其他成员与设置）：

```yaml
packages:
  - vendor/*
  - packages/*/*
  - native/system
  - apps/*
```

这整个文件服务于同一个 **DeepSeek Harness pnpm Workspace**。`packages:` 下的多条规则只是说明在哪些目录寻找 Workspace 成员，**不是每写一行就产生一个独立工作区**。

逐条解释：

- `vendor/*`：候选为 `vendor` 下第一层符合条件的子目录。
- `packages/*/*`：候选为 `packages` 下两层匹配目录，例如 `packages/core/tools`；不因为这一条就把 `packages/core/tools/src` 也当成独立软件包。
- `native/system`：明确指定这个目录。
- `apps/*`：候选为 `apps` 下直接子目录，例如 `apps/cli`、`apps/desktop` 等。

**星号 `*`** 可把它理解为“这一级目录中匹配某个名称”。它不代表无限向下的所有子目录。最终目录仍须满足软件包识别要求（如包含有效 `package.json`）。Workspace 根项目也可成为成员。

```mermaid
flowchart TD
  W[一个 pnpm Workspace: deepseek-harness] --> R[根目录 package.json]
  W --> V[vendor/*]
  W --> P[packages/*/*]
  W --> N[native/system]
  W --> A[apps/*]
  P --> P1[packages/core/tools]
  P --> P2[packages/core/session]
  A --> A1[apps/cli]
```

*图4：多条匹配规则把不同目录下的软件包组织进同一个 Workspace；这里刻意只画部分真实目录位置。*

### Workspace 与依赖关系不是一回事

即使 A、B 都在一个 Workspace 中，A 想使用 B 的代码，通常仍需正确声明 B 是它的依赖。**“同属一个工作区”不等于“所有成员自动相互依赖”。**

固定提交中的真实 `packages/core/tools/package.json` 与根目录 `package.json` 各自有名称、依赖等配置；它们同在仓库里不是因为有重复错误，而是分别描述不同的软件包。

真实来源：[tools 软件包配置](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/packages/core/tools/package.json)

---

## 八、`pnpm install` 内部到底做什么？

初学者听到“依赖解析、获取文件和建立连接”时，容易误以为这是软件每次运行的三项工作。正确理解是：**这是包管理器安装和准备依赖时执行的工作**。更准确的最后一个词是**建立文件系统链接（Linking）**，而不是“建立互联网连接”。

下面虚构两个软件包：

**好记项目自己的 `package.json`**：

```json
{
  "name": "haoji",
  "dependencies": {
    "package-a": "1.0.0"
  }
}
```

**package-a 自己的 `package.json`**：

```json
{
  "name": "package-a",
  "version": "1.0.0",
  "dependencies": {
    "package-b": "2.0.0"
  }
}
```

所以是：好记 → A → B。好记只直接声明 A；B 是通过 A 间接需要的依赖。

### 第一步：依赖解析（Dependency Resolution）

包管理器需要确定究竟安装哪些包、哪些版本，以及这些包依赖谁。这不仅需要读取好记的 `package.json`，还要结合锁文件及相关包的依赖元数据，发现 A 还需要 B、B 是否有其他依赖。若 A 和 C 对 B 的版本要求不同，还要确定各自适用的版本和依赖关系。**不是执行 JavaScript 的解析，也不是导入 JS 模块时的模块解析**。

### 第二步：获取文件（Fetching）

把需要的软件包文件准备到本机。可能从注册表对应的下载地址获取，也可能直接复用 pnpm 已保存的共享存储内容。**并不意味着每次安装都必须重新联网下载所有软件包**。

### 第三步：计算目录结构并建立链接（Directory Structure / Linking）

要在 `node_modules` 中为需要使用 A 的项目提供 A 的入口，为需要 B 的 A 提供 B 的入口。pnpm 的典型链接布局会用 `node_modules/.pnpm` 保存其虚拟依赖目录结构，项目根级主要链接自己直接声明的软件包。

```mermaid
flowchart TD
  START[执行 pnpm install] --> META[读取 package.json 和锁文件]
  META --> R[解析依赖关系: 好记 需要 A; A 需要 B]
  R --> F[获取或复用 A 和 B 的文件]
  F --> L[计算 node_modules 结构并建立文件系统链接]
  L --> GOOD[好记能访问 A; A 能访问 B]
```

*图5：逻辑依赖关系；真实 pnpm 可以让不同软件包的工作阶段交错推进，并不一定严格等全部包完成解析才开始其余工作。*

### 为什么 pnpm 在安装阶段有优化空间？

如果所有软件包必须等上一阶段完全完成才能进入下一阶段，某个较慢的软件包可能拖住其他已经准备好的工作。pnpm 官方的设计介绍指出，软件包准备好后就可以进入后续阶段，从而重叠部分工作；但依赖信息和文件仍须满足必要的先后条件。具体还要看版本、缓存与环境。

### 它们发生在软件工程的哪个阶段？

| 场景 | 是否可能发生依赖安装 |
|---|---|
| 新同事第一次下载并设置项目 | 是，通常要运行 `pnpm install` |
| 增加第三方软件包 | 是，可能运行 `pnpm add ...` |
| 自动化测试的环境准备 | 可能要先安装依赖 |
| 部署生产环境 | 视部署方案而定，可安装生产依赖或直接交付已构建产物 |
| 用户每次正常打开成品软件 | 一般不需要再重新安装整套开发依赖 |

**不要混淆“依赖解析”和“模块解析”**：包管理器安装时解析“项目需要什么包、具体版本是什么”；运行环境或构建工具遇到 `import 'package-a'` 时还要解析“这个导入名称对应哪个实际文件”。两个过程相关但不完全相同。

---

## 九、直接依赖与间接依赖到底怎样存放？

还是好记 → A → B。使用默认 pnpm 链接式结构时，可想象出以下**简化版目录布局**：

```text
好记/
├── package.json               # 好记只声明 package-a
├── pnpm-lock.yaml             # 记录已确定的版本及依赖关系
└── node_modules/
    ├── package-a -> .pnpm/package-a@1.0.0/node_modules/package-a
    └── .pnpm/
        ├── package-a@1.0.0/
        │   └── node_modules/
        │       ├── package-a/  # A 的实际文件入口
        │       └── package-b -> ../../package-b@2.0.0/node_modules/package-b
        └── package-b@2.0.0/
            └── node_modules/
                └── package-b/  # B 的实际文件入口
```

其中箭头是**文件系统链接**示意，不是互联网网络连接，也不表示把 B 直接写进好记的 `package.json`。实际目录还受 pnpm 版本、对等依赖、提升配置和平台等影响；硬链接与符号链接是不同机制。

```mermaid
flowchart TB
  H[好记 package.json: 直接声明 A] --> P[根级 node_modules 中 A 的入口]
  P --> A[package-a]
  A --> B[package-b 作为 A 的依赖可被找到]
  H -.没有自动声明为直接依赖.-> X[好记 package.json 中没有 B]
  B --> K[pnpm-lock.yaml 会记录对应依赖关系与版本]
```

*图6：好记需要 A，A 需要 B；直接依赖声明与实际安装的间接依赖不是同一个列表。*

### `pnpm install` 会不会把 B 自动追加进好记的 package.json？

**不会因为“B 是 A 的依赖”这一事实就自动追加 B**。通常：

1. 好记 `package.json` 只记录直接声明的 A。
2. B 作为间接依赖出现在锁文件所记录的完整依赖关系中。
3. pnpm 会安装 B，使真正需要它的 A 能找到它。

只有好记**自己也决定直接使用 B**，才应在好记自己的依赖配置里添加它，例如在正确项目目录中运行：

```powershell
pnpm add package-b
```

安装命令会按实际包版本和配置决定写入什么版本范围；不能把教学例子中的版本号误当成确定的操作结果。

### pnpm 能不能阻止你在编辑器里输入 import B？

**不会锁住键盘，也不会在你刚敲完 import 时自动删掉代码**。你可以写出：

```javascript
import something from 'package-b';
```

但如果好记没有把 B 声明成直接依赖，而且 B 在好记可直接解析的依赖范围里不可见，Node.js 或构建工具尝试解析时就可能出现“找不到包”的错误。正确办法一般不是依赖它“碰巧在磁盘上”，而是把自己需要的包声明清楚。

**默认严格≠绝对隔离**：pnpm 的链接模式、`hoist`、`nodeLinker` 等配置可能改变实际可见范围。pnpm 也有兼容旧包生态的依赖提升机制。结论应该表述为“默认布局通常减少对未声明间接依赖的意外访问”，而不是“无论什么配置都百分之百禁止”。

---

## 十、锁文件为什么会出现？下节预习

现在你已经知道：`package.json` 可能只写 A，但实际安装还要有 A 所需的 B。

那就自然产生新问题：如果过几个月重新安装，怎样知道 A 当时实际选择了哪个版本、B 又是什么版本？多个开发者的环境如何尽量一致？

这正是 **`pnpm-lock.yaml`** 要帮助解决的问题。它不是软件包源代码，也不是用来代替 `package.json` 的。通常 `package.json` 记录人提出的依赖要求，锁文件记录已解析确定的依赖结果。这个区别会在**第四章第02节**详细讲解。

固定提交真实入口：[DeepSeek Harness 的 pnpm-lock.yaml](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/pnpm-lock.yaml)。

---

## 十一、常见误区速查

| 误解 | 正确认识 |
|---|---|
| “Node.js 就是 npm。” | Node.js 是运行环境，npm 是包管理器；它们常一起安装，但职责不同。 |
| “使用 JS 必须先 npm install javascript。” | JS 是语言，Node.js 本身就可以执行合适的 JS 代码。 |
| “V8 就是完整的 Node.js。” | V8 是 JS 引擎，Node.js 还提供文件、网络等运行时能力。 |
| “Node.js `engines` 字段指 V8。” | `engines.node` 用于声明 Node.js 版本条件。 |
| “开发时需要编译器，所以生产一定需要编译器。” | 如果已构建完成且运行时不再使用它，生产环境通常不需要。 |
| “npm 只管理 Node.js 自带模块。” | npm/pnpm 管理软件项目的第三方包与脚本，也可服务于前端开发。 |
| “Workspace 配置写四行，就有四个 Workspace。” | 这些路径可以共同为一个 Workspace 指定多个成员位置。 |
| “建立链接就是给包建立网络连接。” | 链接是本机文件系统中的文件、目录引用关系。 |
| “A 依赖 B，B 会自动写进好记 package.json。” | B 通常是间接依赖：可安装并进锁文件，但不会因此成为好记直接声明的依赖。 |
| “pnpm 禁止你写 import B。” | 并不禁止输入；未声明依赖可能在模块解析或构建时失败。 |
| “pnpm 永远比 npm 快。” | 性能受很多条件影响；pnpm 的设计有潜在优势，但不是绝对保证。 |

---

## 十二、课堂答题回顾与纠错

为了避免正式笔记把用户曾经答错的选项误写成正确概念，本表保留**正确知识与错因**，而非原始聊天流水账。

- 原课堂四题：`scripts` 执行入口 **B**；`private: true` 不代表 GitHub 私有仓库 **A**；第三方包可成为项目依赖 **B**；多 `package.json` 与 Workspace **A**。当时第四题未提供最终选项。
- JS/TS/Node/npm 补充三题：Node.js 执行简单 JS 不需要先安装 JavaScript 包，**B**；构建后不需要 TS 编译器的生产环境可不安装它，**A**；多个路径属于同一个 Workspace，**B**。曾错选前两题，现已解释纠正。
- 引擎和 pnpm 补充三题：V8 与 Node.js 的关系 **B**；共享存储的作用 **A**；按仓库要求使用 pnpm **A**。均正确。
- 安装阶段、间接依赖补充三题：B 不自动成为好记的直接依赖 **B**；“建立链接”是本机引用组织而非永久互联网连接 **A**；好记确实直接使用 B 应自行声明 **A**。最后一组曾将第二题错选为 B，因此**建立链接与网络连接的区别要重点记忆**。

---

## 十三、复习练习（附标准答案和解释）

**题 1**：你已经写好不依赖任何第三方包的 `hello.js`，只是希望执行它，哪种做法正确？  
A. 必须执行 `npm install javascript`。  
B. 在适当的 Node.js 环境里执行 `node hello.js`。

**题 2**：`package.json` 的 `private: true` 主要用于什么？  
A. 阻止这个包按普通发布流程发布到 npm 注册表。  
B. 自动将 GitHub 仓库设置为私有。

**题 3**：软件已经提前把 TS 构建成 JS，生产环境只需要运行 JS，关于 TS 编译器哪项正确？  
A. 生产服务器不一定需要它。  
B. 只要代码曾经用过 TypeScript，生产服务器永远都需要它。

**题 4**：`pnpm-workspace.yaml` 里写 `apps/*`、`packages/*/*`，意味着什么？  
A. 这些匹配规则通常为同一个 Workspace 寻找多个软件包成员。  
B. 两种模式必然产生两个互不相关的 Workspace。

**题 5**：安装依赖阶段的“依赖解析”在干什么？  
A. 确定需要哪些软件包、版本和它们之间的依赖关系。  
B. 根据用户搜索关键词返回笔记内容。

**题 6**：pnpm 的“建立链接”主要是什么？  
A. 在本地文件系统中建立包的引用关系。  
B. 为每个包建立永久的互联网通信连接。

**题 7**：好记声明依赖 A，A 声明依赖 B。直接使用 B 的正确做法是什么？  
A. 好记应该自行声明 B。  
B. 直接依靠 A 的间接依赖，永远不用修改好记的配置。

**题 8**：为什么不同环境可能需要不同类型的依赖？  
A. 开发和构建工具不一定在成品运行时继续需要。  
B. 开发用的工具无论什么情况都必须随产品一起安装。

**标准答案**：1-B，2-A，3-A，4-A，5-A，6-A，7-A，8-A。

**答案说明**：

1. Node.js 可直接执行适合它的 JS 程序。
2. `private` 是 npm 包发布层面的配置。
3. 编译器是否为运行依赖取决于真实运行方式。
4. 模式定义成员位置，不是工作区数量。
5. 解析是确定依赖关系、版本及安装要求。
6. pnpm 所说的链接是文件系统中的链接。
7. 自己直接使用的包应自行声明，不能依靠间接依赖碰巧存在。
8. 开发/构建/测试与产品运行是不同用途；依赖分类取决于实际需要。

---

## 十四、来源与事实边界

### DeepSeek Harness 固定 Git 提交（真实）

- [`deepseek-harness/package.json`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/package.json)：真实包名、版本、pnpm 版本、Node 版本、脚本。
- [`deepseek-harness/pnpm-workspace.yaml`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/pnpm-workspace.yaml)：真实 Workspace 路径匹配规则（正文只节选）。
- [`deepseek-harness/packages/core/tools/package.json`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/packages/core/tools/package.json)：真实子软件包配置存在的例子。
- [`deepseek-harness/docs/development.md`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/docs/development.md)：真实开发环境与 Node、pnpm 要求。
- [`deepseek-harness/pnpm-lock.yaml`](https://github.com/deepseek-ai/deepseek-harness/blob/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159/pnpm-lock.yaml)：下节将研究的真实锁文件；本节未逐行展开其内容。

### 官方资料（关于通用机制）

- [npm: 指定 dependencies 和 devDependencies](https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file/)
- [pnpm: 安装速度、内容存储、严格依赖布局的设计动机](https://pnpm.io/motivation)
- [pnpm: 使用符号链接的 node_modules 结构](https://pnpm.io/11.x/symlinked-node-modules-structure)
- [pnpm: Workspace](https://pnpm.io/workspaces/)
- [pnpm: 常见问题](https://pnpm.io/faq)
- [Node.js: 文件系统 API](https://nodejs.org/api/fs.html)
- [TypeScript: 官网及相关学习资料](https://www.typescriptlang.org/docs/)

### 教学示例（虚构）

- “好记”后端、`haoji-server`、`package-a`、`package-b`、模拟 `node_modules` 目录、面包店类比及示意输出，均为教学构造。
- 本教材未声称在真实 DeepSeek Harness 仓库执行安装、构建或测试。示例命令仅用于解释工作原理，执行前必须确认依赖、工作目录、环境和实际项目规则。

**学完本节后继续**：第四章第02节《`pnpm-lock.yaml` 是什么？为什么需要锁文件？》
