---
tags: [CI-CD, GitHub Actions, GitHub Pages, 自动化部署, DevOps, Docker, 工程规范]
created: 2026-11-26
updated: 2026-11-27
---

# CI/CD 与 GitHub Actions 入门指南

## 一句话结论

**CI/CD** 是给软件项目搭一套**“自动质检（CI）+ 自动发货上线（CD）”的云端流水线**；**GitHub Actions** 就是 GitHub 内置的自动化引擎——你在仓库里放一份 `.yml` 配置文件/脚本，推代码后它自动租一台临时云端电脑替你敲命令检查、测试、打包，通过后再自动（或等你点按钮）部署到线上。

![CI/CD 完整闭环全景图（串联全部前置知识）](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/00-CICD全景闭环-串联前置知识-教学示意.svg)

## 问题背景

个人项目托管到 GitHub 后（例如 `haoek/personal-portal` 静态门户网站和 `haoek/xiaohao-daily` 全栈日报网站），需要系统搞清楚：CI 与 CD 的本质区别、GitHub 为什么能免费提供云端电脑、构建产物放哪及能否直接传给自己的云服务器、GitHub Pages 是什么、GitHub Actions 的 6 个核心零件与多 Workflow 协作规则，以及如何安全落到自己的项目上。

## 解释

### 一、CI 和 CD 分别是什么？彻底拆清 4 个核心问题

#### 1. CI（Continuous Integration，持续集成）= 自动质检

每次你把代码 `git push` 到 GitHub（或提合并请求 PR），系统自动拉一台**全新干净的云端电脑**，替你从头拉代码、装依赖、查语法/类型、跑自动化测试、试打包构建。只要任何一步报错就立刻亮红叉拦住，消灭“在我自己电脑上能跑，换台电脑就崩”的问题。

- **问题 A：GitHub 本身免费托管代码，为什么还肯每次 push 免费送一台云端电脑？服务器扛得住吗？**
  1. **背后是微软（Microsoft）的云计算基础设施（Azure）**：实力雄厚。
  2. **不是真给你一台长期占着的物理电脑**：每次只是在大型服务器上瞬间切出一小块**临时虚拟机**（如 4 核 CPU），几分钟跑完**立刻销毁回收**，算力马上腾给下一个人用，边际成本极低。
  3. **有限额 + 靠企业付费赚钱**：公开开源仓库免费（用来吸引全球开发者生态）；个人**私有仓库**每月免费送 **2,000 分钟** Linux 运行时长，超额需付费；大公司团队每月花高价买企业版和海量算力分钟数。

- **问题 B：“试打包构建”打出来的构建产物放在哪里？能不能直接传到我自己的云服务器，省得在自己服务器上打包？**
  - **默认存放位置**：打出来的产物（例如前端编译出的 `dist/` 文件夹或 Docker 镜像）默认就躺在那台**临时云端电脑的硬盘里**；任务跑完、临时电脑销毁时，它们也会**默认跟着清空**。
  - **如果想留下来或直接送去上线，完全可以！而且这正是低配云服务器的最佳实践**：
    - 很多个人云服务器内存较小（如 2GB/4GB），在本机跑 `npm run build` 或 `docker build` 容易把 CPU/内存吃爆、把正在运行的网站卡死；而 GitHub 临时电脑资源充足（Linux Runner 常见 4 核 16GB 内存）。
    - **两种打包部署路线对比**：
      - **方式 1（在自己的云服务器上打包）**：GitHub Actions 通过 SSH 通知你的云服务器执行 `git pull` + `docker compose build`。配置简单，但占用你自己服务器的性能。
      - **方式 2（在 GitHub 云端电脑打好包，把成品送到自己的云服务器）**：
        - 若是纯前端/静态构建产物（`dist/`）：GitHub 打好包后，直接用 `rsync` / `scp` 把成品传到云服务器网站目录。
        - 若是 Docker 项目（如 `xiaohao-daily`）：GitHub 打好 Docker 镜像 → 推到镜像仓库（如 GitHub 自带的 **GHCR** 或阿里云容器镜像服务）→ 你的云服务器只需 `docker compose pull` 把成品镜像拉下来启动，**自己完全不用 build**！
        - 若只是想给人下载留存：可在步骤里把产物上传到 GitHub 的 **Artifacts（构建产物暂存区）**。

#### 2. CD（持续交付 / 持续部署）= 自动打包发货上线

- **“上线（部署 / Deploy）”具体会做哪些事情？**
  本质就是把“躺在仓库里的新代码/成品”，变成“在公网服务器上真正跑起来、访客刷新网址就能看到的新版本”：
  - **纯静态网站（如 `portal`）**：把最新的 `index.html`、`styles.css`、`main.js`、`entries.js`、`assets/` 复制覆盖到云服务器的网站目录（如 `/var/www/portal/`），访客刷新页面即生效。
  - **带后端和数据库的全栈网站（如 `xiaohao-daily`）**：① 先备份数据库 → ② 拉取新代码或新 Docker 镜像 → ③ 停掉旧后端进程 → ④ 若表结构有变则执行数据库迁移 → ⑤ 启动新版程序 → ⑥ 做健康检查确认页面能打开。

- **“持续交付”和“持续部署”的唯一区别是什么？**
  **核心区别就在最后一道闸门——要不要人工点一下确认按钮**：
  - **持续交付（Continuous Delivery）**：CI 自动质检全绿、包也打好了，但**停在上线前，等人点一下发布按钮才真正更新线上服务器**（最适合带数据库、有风险的正式站）。
  - **持续部署（Continuous Deployment）**：CI 一变绿，**无人拦阻、全自动直接更新线上服务器**（最适合纯静态小站或测试站）。

- **持续交付里说的“在网页上点一下发布按钮”，这个网页指的是什么？**
  在使用 GitHub 的场景下，**指的就是 GitHub 仓库自己的网页**，常见两种形式：
  1. **手动触发按钮**：打开 GitHub 仓库 → 顶部 **Actions** → 左侧点你的部署工作流 → 右侧点 **`Run workflow`** 按钮。
  2. **审批放行按钮（Environment Approval）**：流水线跑完 CI 后走到部署阶段自动暂停变黄，在 GitHub 网页上弹出 **`Review deployments` → `Approve and deploy`（批准并部署）**，你点完它才继续部署。
  *(在公司大团队里，也可能是公司用的发布平台网页，如 Jenkins、GitLab、阿里云云效，原理相同。)*

#### 3. 顺带搞懂：GitHub Pages 是什么？

- **一句话定义**：**GitHub 免费送给你的“静态网页托管空间”**——不需要自己买云服务器、不用装 Nginx/Caddy、不用配 HTTPS 证书。
- **能放什么**：只能放**纯静态网页文件**（`HTML` + `CSS` + `JS` + 图片，比如 `personal-portal` 门户网站）。开启后 GitHub 会给你一个公网网址（如 `https://haoek.github.io/personal-portal/`，也支持绑自己的自定义域名）。
- **不能放什么**：**不能跑后端服务、不能跑数据库、不能跑 Docker**（所以 `xiaohao-daily` 不能用 GitHub Pages，必须放云服务器）。
- **免费账号限制**：GitHub 免费个人账号使用 GitHub Pages 要求仓库设为 **Public（公开）**；私有仓库开启 Pages 需要付费套餐。

---

### 二、GitHub Actions 是什么？用真实 31 行代码拆透 6 个零件

**GitHub Actions** 就是 **GitHub 内置的自动化干活引擎**（专门用来实现 CI/CD、定时任务等）。它的运行原理很简单：**在仓库固定目录 `.github/workflows/` 下放一份 `.yml` 脚本文件，命中触发条件时，GitHub 临时开一台云端 Ubuntu 电脑，按脚本顺序替你敲 CLI 命令，跑完立刻销毁这台电脑**（见 [[CLI 是什么]]）。

```text
【教学示意：GitHub Actions 完整执行流程】

你本地 git push ──► GitHub 仓库读取 .github/workflows/*.yml
                        │
                        ▼ 命中 on: 触发条件
                  GitHub 临时租一台干净的 Ubuntu 电脑 (Runner)
                        │
                        ├── 执行 Job 1（如 CI 质检：一步步跑 steps）
                        │      └─ 有错立刻红叉停机；全对则变绿
                        │
                        ├── (若配了 needs: ci) 执行 Job 2（如 CD 部署：从 Secrets 取私钥连服务器更新）
                        │
                        ▼ 任务结束
                  临时 Ubuntu 电脑立刻销毁回收
```

#### 直接拿真实文件学：`haoek/personal-portal/.github/workflows/portal-ci.yml`（全长仅 31 行）

下面这份就是 `haoek/personal-portal` 仓库里真实存在的 CI 脚本，正好把 6 个零件里的前 5 个一次看透：

```yaml
# 【零件 1：Workflow 工作流】整份文件就是一个 Workflow，name 是它在网页上显示的名字
name: Portal CI

# 【零件 2：Trigger / Event 触发器】规定“什么时候自动启动这份脚本”
on:
  pull_request:
    branches: [main]       # 有人向 main 分支提合并请求（PR）时触发
  push:
    branches: [main]       # 有人把代码 push 到 main 分支时触发

# 权限声明：本脚本只需要“只读”仓库代码，不需要写权限（最小权限更安全）
permissions:
  contents: read

# 【零件 3：Job 任务 / 大工段】一份脚本里可以有多个 Job；这里只有 1 个，名字叫 check
jobs:
  check:
    # 【零件 4：Runner 执行器】向 GitHub 临时租一台什么系统的电脑：最新版 Ubuntu Linux
    runs-on: ubuntu-latest

    # 【零件 5：Step 步骤】这台临时电脑开机后，从上到下按顺序一步步干的活
    steps:
      # Step 1（uses = 用别人写好的现成积木）：把你仓库里的代码下载到这台临时电脑里
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      # Step 2（uses = 现成积木）：在这台临时电脑上安装 Node.js 24
      - uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020 # v7.0.0
        with:
          node-version: 24
          package-manager-cache: false

      # Step 3（run = 直接在临时电脑的黑框框里敲 CLI 命令）：检查两个 JS 文件有没有语法写错
      - name: Check JavaScript syntax
        run: |
          node --check entries.js
          node --check main.js

      # Step 4（run = 敲命令）：在临时电脑里临时起一个本地网页服务器，再用 curl 挨个访问首页、CSS、JS、图片，
      # 确认它们全部能正常打开、不报 404，测试完自动关掉临时服务器
      - name: Check that the page and assets can load
        run: |
          python3 -m http.server 4173 --bind 127.0.0.1 > "$RUNNER_TEMP/portal-http.log" 2>&1 &
          server_pid=$!
          trap 'kill "$server_pid"' EXIT
          for path in "" styles.css main.js entries.js assets/blue-door.webp; do
            curl --fail --silent --show-error --output /dev/null \
              --retry 5 --retry-connrefused "http://127.0.0.1:4173/$path"
          done
```

#### 第 6 个零件：`Secrets`（机密保险箱）

- 上面这份 `portal-ci.yml` **没用到 Secrets**，因为它只做了 CI（只检查代码，不连你自己的云服务器）。
- 等你以后要加 CD 去连自己的腾讯云服务器时，**绝对不能把服务器 IP、密码或 SSH 私钥直接明文写进 `.yml` 文件里**（`.yml` 会进 Git 历史！），而是存进 GitHub 仓库的 **`Settings → Secrets and variables → Actions`** 保险箱，在 `.yml` 里用 `${{ secrets.VPS_SSH_KEY }}` 读取，运行日志里会自动打码成 `***`。

#### 6 个核心零件 & 12 个高频英文关键词“汉化字典”

很多新手看不懂 `.yml` 文件，其实不是逻辑难，而是被满屏英文词吓住了。下面这张解剖图 + 汉化字典覆盖了日常 90% 的 `.yml` 写法：

![GitHub Actions 的 .yml 脚本结构解剖](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/07-GitHub-Actions-YML脚本结构解剖-教学示意.svg)

**写 YAML（`.yml`）只需记牢 3 条死规矩**：
1. **`名字: 值`** —— 冒号后面**必须留一个空格**（如 `name: Portal CI`）；
2. **靠 2 个空格缩进表示“谁归谁管”** —— 绝对不能按 `Tab` 键；
3. **短横线加空格 `- ` 表示列表里的一条** —— `steps:` 下面的每一步都用 `- ` 开头。

| 英文关键词 | 中文直译 | 大白话作用 | 常见写法 |
|---|---|---|---|
| `name` | 名字 | 流水线（或某一步）在网页上显示的名字 | `name: Portal CI` |
| `on` | 触发器 | 什么时候自动启动这条流水线 | `push`（推代码）、`pull_request`（提 PR）、`workflow_dispatch`（手动点按钮）、`schedule`（定时） |
| `permissions` | 权限 | 限制脚本对仓库的权限（最小权限更安全） | `contents: read`（只读代码） |
| `jobs` | 大任务清单 | 一个 `.yml` 里的大工段；**默认并行跑**，每个 Job 独立分一台临时电脑 | `check:`、`deploy:` |
| `runs-on` | 运行环境 | 向 GitHub 租什么系统的临时电脑 | `runs-on: ubuntu-latest` |
| `needs` | 需要/依赖 | **把并行改成串行排队**：等指定 Job 绿灯通过才跑我 | `needs: check` |
| `if` | 如果（条件） | 满足条件才执行（常用于“提 PR 不部署，push 进 main 才部署”） | `if: github.event_name == 'push'` |
| `env` | 环境变量 | 往临时电脑进程内存塞 `名字=值` 配置纸条 | `SITE_URL: http://127.0.0.1:3000` |
| `steps` | 步骤清单 | 同一台临时电脑里从上到下按顺序干的小活 | 下面每一条 `-` |
| `uses` | 使用插件 | 直接调用别人写好的现成积木 | `uses: actions/checkout@v4` |
| `with` | 附带参数 | 传给上面 `uses` 插件的配置项 | `node-version: 24` |
| `run` | 运行命令 | 直接在临时电脑黑框框里敲 CLI 命令；多行命令加竖线 `\|` | `run: node --check entries.js` |

> [!TIP] 为什么 `portal-ci.yml` 里 `uses:` 后面跟着一长串像乱码的字符（如 `@3d3c42e...`）？
> 那是把插件版本**锁死在某一次具体的 Git Commit SHA** 上（后面 `# v7.0.1` 是写给人看的注释）。相比直接写 `@v4`，锁死具体哈希值可以防止外部插件作者（或黑客盗号）偷偷篡改原标签代码，是高安全规范写法。

> [!TIP] 为什么提一个 PR 再合并，`Portal CI` 会跑两次（`#1` 和 `#2`）？
> 因为 `on:` 同时写了 `pull_request` 和 `push` 两个触发器：
> - 提 PR 时触发 `#1`（**合进主干前先体检**，不通过就不合并）；
> - 点 Merge 合并进 `main` 后相当于往 `main` 推了一笔新提交，触发 `#2`（**合进主干后最终确认**，未来加上 `if: github.event_name == 'push'` 后，真正上线部署只会在这一次执行，绝不会在提 PR 时就把半成品发上线）。

> [!NOTE] 补充：如果代码修改涉及“数据库表结构变化”，CD 怎么处理？
> **绝不是把数据库推倒重建**（那样会清空全部线上老数据）！而是靠**增量数据库迁移（Migration）**：开发者新增按编号排队的迁移脚本（如 `0093_add_col.sql`，里面写 `ALTER TABLE ... ADD COLUMN ...`），数据库里有一张“迁移账本表”记着之前跑过哪些编号。CD 上线时（先备份库、停旧后端），运行迁移程序只补跑尚未执行的新脚本，保留所有老数据、安全加上新表/新字段，迁移成功后再启动新版服务。

---

### 三、关键追问：一个项目能配多个 Workflow 吗？CD 会自动等所有 Workflow 通过吗？

1. **能不能配多个 Workflow？**
   **可以！** 只要在 `.github/workflows/` 里放多个 `.yml` 文件就行（比如 `portal-ci.yml` 管质检、`deploy.yml` 管部署、`backup.yml` 管定时备份）。
2. **配了多个 Workflow，每次 push 都会全跑一遍吗？**
   **不会！每个 Workflow 只认它自己的 `on:` 触发器**：
   - 写了 `on: push` 的，push 时才跑；
   - 写了 `on: workflow_dispatch` 的，只有你手动点按钮才跑；
   - 写了 `on: schedule` 的，到了设定时间才跑。
3. **CD 会不会默认自动等所有 Workflow 都通过才跑？**
   **默认不会！不同 `.yml` 文件之间默认互不认识**。要做到“必须 CI 全绿才允许 CD 部署”，必须由你显式配置关联，常用 3 种做法：
   - **做法 1（最简单，新手首选）**：把 `ci` 和 `deploy` 写在**同一个 `.yml` 文件里作为两个 Job**，给 `deploy` 加上 **`needs: ci`**。只要 `ci` 挂了一步，`deploy` 绝不会启动。
   - **做法 2（拆成两个 `.yml` 文件时）**：给 `deploy.yml` 配 `on: workflow_run`，指定监听 `Portal CI` 跑完且结果为 `success` 时才触发。
   - **做法 3（团队规范：分支保护规则）**：在 GitHub 仓库 `Settings → Branches` 里设置——“必须指定的 CI 全部通过，才允许把代码合并到 `main` 分支”，而部署只监听 `main`。

---

### 四、真实 GitHub Actions 界面逐块认路（基于 `haoek` 账号 6 张实景截图）

#### 1. `personal-portal` 的 Actions 总控台列表页

![personal-portal Actions 列表页](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/01-portal-actions-列表页.png)

逐块认清页面上每个按钮和区域的作用：
- **顶部导航栏**：`haoek / personal-portal` 带小锁图标表示私有仓库；当前高亮 **`Actions`** 标签就是自动化流水线总控台（右侧 `More` 或 `Settings` 用来进设置页配密钥）。
- **左侧 `Workflows` 列表**：列出 `.github/workflows/` 目录下的每一个 `.yml` 配置文件，这里显示的 **`Portal CI`** 就是 `portal-ci.yml` 第一行的 `name: Portal CI`。点击某个具体工作流后，若配置了 `workflow_dispatch`，右侧会出现手动运行的 **`Run workflow`** 按钮。
- **右上角 `New workflow` 按钮**：在网页上直接用官方模板新建一个 `.yml` 配置文件（实际开发通常在本地编辑器写好后随代码 `git push`）。
- **中间筛选栏与运行历史**：可按 `Workflow`（哪个脚本）、`Event`（哪种触发方式）筛选；每条记录左侧的图标表示状态（绿勾 = 成功，红叉 = 失败，黄圈 = 运行中，黄三角 = 待审批）。图中 `#1` 由 **`Pull request #1`** 触发（9s），`#2` 由合并后 **`push` 到 `main`** 触发（10s）。

#### 2. `personal-portal` 单次运行详情页与任务图

![personal-portal 运行详情与任务图](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/02-portal-run-详情与任务图.png)

逐块认清详情页里的核心按钮：
- **右上角 `Re-run all jobs` 按钮**：如果某次失败只是因为临时网络波动（如拉依赖超时），不用改代码重新 push，直接点它就能让 GitHub 重新租台电脑重跑一遍！
- **顶部摘要卡片**：显示谁在何时通过什么事件触发（`haoek pushed e9a51ed main`）、最终状态 `Success`、总耗时 `10s`，以及 **`Artifacts: —`**（构建产物暂存区：若脚本上传了打包成品，这里会出现下载链接；没上传就显示横杠）。
- **左侧 `Run details`**：
  - **`Usage`**：点开可看这次运行扣了你多少分钟的免费额度（私有仓库每月 2,000 分钟 Linux 额度）；
  - **`Workflow file`**：点开直接查看触发这次运行那一刻的 `.yml` 脚本源码快照。
- **中间可视化任务图**：显示 `portal-ci.yml`（`on: push`）下有 1 个 Job：`check`（`7s`）。未来加上 `deploy` 且写 `needs: check` 后，图里会出现一条从 `check` 指向 `deploy` 的箭头连线。

#### 3. `personal-portal` 单个 Job 的步骤列表与真实终端日志

![personal-portal check Job 步骤与日志](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/03-portal-job-步骤与真实日志.png)

排错必看的界面：
- **顶部 `Search logs` 搜索框**：日志有几千行时，直接搜 `error` 或 `failed` 瞬间定位报错行；右侧齿轮图标可选择显示每行的时间戳或下载完整纯文本日志。
- **每一行折叠面板 = 一个 `Step`**：
  - `Set up job`（1s）：GitHub 启动并准备临时 Ubuntu 电脑；
  - `Run actions/checkout@...`（1s）：拉取仓库代码；
  - `Run actions/setup-node@...`（1s）：装好 Node.js 24；
  - `Check JavaScript syntax`（0s）：点开即可看到真实执行的命令 `node --check entries.js`、`node --check main.js`（以及所用 Shell `/usr/bin/bash`）；
  - `Check that the page and assets can load`（1s）：运行冒烟测试，临时起 Python 本地服务并用 `curl` 逐个验证网页和图片能正常打开。
- **排错操作**：一旦某次运行变红叉，直接点进带红叉的 Job → 展开带红叉的 Step → 复制最后十几行红色报错给 AI，就能快速定位修复。

#### 4. 仓库设置里的 Secrets 保险箱、Variables、Pages、Environments 与分支保护

![personal-portal Secrets 与设置页](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/04-portal-secrets-保险箱设置页.png)

一张图同时看清动手配 CD 前的 5 个核心安全与配置入口（位于仓库顶部 `Settings` 内）：
- **顶部 `Secrets` vs `Variables` 标签**：
  - **`Secrets`（机密保险箱）**：存泄露会出大事的敏感信息（SSH 私钥、密码、API Key、Webhook 密钥）。存完后**连你自己都再也看不到明文**（只能覆盖或删除），在 `.yml` 里用 `${{ secrets.xxx }}` 读取，日志里会自动打码成 `***`。
  - **`Variables`（普通变量）**：存不敏感但可能常改的参数（如目标路径、域名、版本号），明文可见，在 `.yml` 里用 `${{ vars.xxx }}` 读取。
- **中间 `Repository secrets` vs `Environment secrets`**：
  - `Repository secrets` 整个仓库共用（个人小项目最常用）；
  - `Environment secrets` 绑定到特定环境（如测试站 `staging` 和正式站 `production` 各用各的服务器 IP 和密钥，彻底隔离防发错机器）。
- **左侧 `Environments`（持续交付的“人工审批闸门”）**：可新建 `production` 环境并勾选 `Required reviewers`（必填审批人选你自己）。在 `.yml` 的 `deploy:` 加上 `environment: production` 后，CI 跑完绿灯走到部署会自动暂停变黄，等你点 **`Review deployments → Approve and deploy`** 才真正发布！
- **左侧 `Branches`（分支保护规则）**：可给 `main` 主干加锁，开启 `Require status checks to pass` 后，必须等指定 CI 全部变绿，GitHub 才允许把 PR 合并进 `main`。
- **左侧 `Pages`**：GitHub Pages 静态托管开关入口（免费个人账号要求公开仓库）。

#### 4.1 CD 怎么免密码安全连上云服务器？（SSH 专用部署密钥原理）

![CD 自动部署安全原理：SSH 专用密钥对 + GitHub Secrets 保险箱](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/08-CD部署SSH密钥与Secrets安全原理-教学示意.svg)

标准一次性准备（绝不用登录密码，也绝不混用自己日常最高权限私钥）：
```bash
# 1. 生成一把“专门给 GitHub Actions 部署用的新钥匙对”（-N "" 表示不设口令，方便自动化）
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_deploy_key -N ""
# 生成两个文件：
# - github_deploy_key.pub（公钥/锁芯）→ 追加进云服务器的 ~/.ssh/authorized_keys
# - github_deploy_key    （私钥/钥匙）→ 复制全部文字，点绿色 New repository secret 存入 VPS_SSH_KEY
```
每次触发 CD 时，GitHub 把私钥安全注入临时电脑内存 → 临时电脑拿私钥连云服务器 22 端口 → 服务器拿公钥核对通过即免密放行 → 部署完成，临时电脑连同内存里的私钥瞬间销毁。哪天想停用或怀疑泄露，从服务器删掉那一行公钥立刻作废，完全不影响你平时 SSH 登录！

#### 5. `xiaohao-daily` 的 Actions 列表页（其实也自带 CI！）

![xiaohao-daily Actions 列表页](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/05-daily-actions-列表页.png)

- 左侧显示 **`Check`** 工作流（来自从上游模板继承的 `.github/workflows/check.yml`）。
- 每次向 `main` 推送代码时，它已经在后台默默帮你跑过全套质检并全部绿勾通过（最新一次 `feat: add daily GitHub stars leaderboard` 总耗时 `6m 18s`）。

#### 6. `xiaohao-daily` 单次运行详情页：一眼看懂“Job 默认并行跑”

![xiaohao-daily 双 Job 并行对比](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/06-daily-run-双Job并行对比.png)

- 仔细看耗时：`check` 用了 **`6m 15s`**，`docker` 用了 **`1m 18s`**，但右上角总耗时（`Total duration`）不是两者相加的 `7m 33s`，而是 **`6m 18s`**！
- 这就是最直观的证据：**同一个 Workflow 里的多个 Job 默认并行运行**——GitHub 同时租了**两台**临时 Ubuntu 电脑，一台跑 `check`、一台跑 `docker`，互不等待，所以总时间只取决于较慢的那一台。

---

### 五、两个真实项目当前在 GitHub 上的真实状态对照

通过 GitHub 账号 `haoek` 核实到的两仓库现状：

| 项目 | GitHub 仓库 | 真实 CI 现状 | 真实 CD 现状 | 后续建议 |
|---|---|---|---|---|
| **个人门户网站** | `haoek/personal-portal`（私有） | **已有轻量 CI**：GitHub 远端已有 `.github/workflows/portal-ci.yml`（31 行，查 JS 语法 + 临时起服务查页面和图片加载；注意本地 `portal/` 目录需先 `git pull` 同步） | **暂无** | 最适合练手加 CD：按需加一条防 `localhost:3000` 检查，然后选 **SSH/rsync 自动同步到云服务器**（若公开仓库也可用 GitHub Pages） |
| **小好的日报** | `haoek/xiaohao-daily`（私有） | **其实已有完整 CI**：仓库自带 `.github/workflows/check.yml`（从上游模板 `AIHOT` 继承，含 `check` 和 `docker` 两个大 Job，起 PostgreSQL 17 测类型/构建/前后端测试/Docker 冒烟，且关闭采集与模型调用不花模型钱） | **暂无** | 带数据库与付费模型调用，建议先做**持续交付（手动点 `Run workflow` 按钮确认触发）**，并严格按 `docs/deploy.md` 顺序（备份 → 拉代码/镜像 → 停旧容器 → 迁移成功才启动） |

---

### 六、实战 1：给 `personal-portal`（纯静态门户）配齐完整 CI + CD

#### 1. 两条部署路线对比（选哪条？）

| 对比项 | 路线 A：SSH + `rsync` 同步到腾讯云服务器（推荐） | 路线 B：部署到 GitHub Pages |
|---|---|---|
| **是否需要公开仓库** | ❌ 不需要，私有仓库完全免费 | ✅ 免费个人账号要求仓库改为 **Public（公开）** |
| **国内访问速度** | 极快、稳定（走你自己的腾讯云服务器与域名） | 海外线路，国内偶尔偏慢 |
| **服务器/证书维护** | 和 `xiaohao-daily` 共用一台服务器与 Caddy 统一管 HTTPS | 零服务器运维，GitHub 自动配免费 HTTPS |
| **需要配什么** | 一次性配 4 个 Secrets（SSH 密钥/IP/用户名/目录） | `Settings → Pages` 将 Source 选为 `GitHub Actions` |

#### 2. 路线 A 完整配置（在现有 `portal-ci.yml` 上升级：补防 `localhost` 检查 + 接上 `deploy`）

```yaml
name: Portal CI & Deploy

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:        # 顺手加上手动按钮，方便随时在网页点一下重发

permissions:
  contents: read

jobs:
  # ===== 工段 1（CI）：语法检查 + 防 localhost 误发 + 冒烟测试 =====
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020 # v7.0.0
        with:
          node-version: 24
          package-manager-cache: false
      - name: 检查 JS 语法
        run: |
          node --check entries.js
          node --check main.js
      # 防止把本机联调用的 http://localhost:3000 误发到公网！
      - name: 检查是否残留 localhost 调试地址
        run: |
          if grep -q "localhost:" entries.js; then
            echo "错误：entries.js 残留本地 localhost 链接，发布前请改成公网地址！"
            exit 1
          fi
      - name: 页面与静态资源冒烟测试
        run: |
          python3 -m http.server 4173 --bind 127.0.0.1 > "$RUNNER_TEMP/portal-http.log" 2>&1 &
          server_pid=$!
          trap 'kill "$server_pid"' EXIT
          for path in "" styles.css main.js entries.js assets/blue-door.webp; do
            curl --fail --silent --show-error --output /dev/null \
              --retry 5 --retry-connrefused "http://127.0.0.1:4173/$path"
          done

  # ===== 工段 2（CD）：只有 check 全绿、且是 push 到 main（或手动触发）才部署 =====
  deploy:
    needs: check
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    steps:
      # deploy 是全新的临时电脑，必须重新拉一次代码
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: 通过 SSH + rsync 增量同步静态文件到云服务器
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}         # 云服务器公网 IP
          VPS_USER: ${{ secrets.VPS_USER }}         # 登录用户名（如 ubuntu）
          VPS_SSH_KEY: ${{ secrets.VPS_SSH_KEY }}   # 专用部署 SSH 私钥
          TARGET_DIR: ${{ secrets.PORTAL_DIR }}     # 服务器门户目录（如 /var/www/portal）
        run: |
          mkdir -p ~/.ssh
          echo "$VPS_SSH_KEY" > ~/.ssh/id_deploy
          # 必须改权限为 600（仅本人可读写），否则 Linux SSH 会嫌权限太松直接拒连！
          chmod 600 ~/.ssh/id_deploy
          # rsync = 智能增量同步工具：-a 保持属性、-v 打印清单、-z 压缩传输、--delete 清理旧删文件
          # --exclude 排除工程文件，防止把 .git 历史或 AGENTS.md 传进公网网页目录
          rsync -avz --delete \
            -e "ssh -i ~/.ssh/id_deploy -o StrictHostKeyChecking=accept-new" \
            --exclude='.git/' --exclude='.github/' --exclude='AGENTS.md' \
            ./ "$VPS_USER@$VPS_HOST:$TARGET_DIR/"
```

#### 3. 路线 B 参考（如果选择公开仓库部署到 GitHub Pages）

只需在仓库 `Settings → Pages` 把 Build and deployment 的 Source 改成 **`GitHub Actions`**，并给顶部加 `pages: write` / `id-token: write` 权限，把 `deploy` 换成官方现成插件即可（不用配任何 SSH 和 Secrets）：

```yaml
  deploy:
    needs: check
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: '.'        # 纯静态项目直接上传根目录（若需构建的前端则填 './dist'）
      - id: deployment
        uses: actions/deploy-pages@v4
```

#### 4. 亲手落地 `personal-portal`（路线 A）5 步操作清单
1. 本地 `portal` 目录先执行 `git pull`，把 GitHub 远端已有的 `portal-ci.yml` 同步到本地；
2. 云服务器建好静态目录（如 `/var/www/portal`），并在 Caddy/Nginx 配好门户域名指向它；
3. 生成部署专用 SSH 密钥对，把 `.pub` 公钥追加到服务器 `~/.ssh/authorized_keys`；
4. 在 GitHub `haoek/personal-portal` 的 `Settings → Secrets and variables → Actions` 填入 `VPS_HOST`、`VPS_USER`、`VPS_SSH_KEY`、`PORTAL_DIR`；
5. 提交更新后的 `.github/workflows/portal-ci.yml` 并 `git push`，去 Actions 页看 `check ──► deploy` 双绿勾跑通，刷新门户网页验收！

---

### 七、实战 2：看透 `xiaohao-daily` 复杂 CI，并掌握全栈 Docker 项目的安全 CD 与回滚

#### 1. `xiaohao-daily/.github/workflows/check.yml` 里的 4 招进阶高阶写法
相比 `personal-portal` 的 31 行轻量 CI，全栈项目 `check.yml`（124 行）多用了 4 个大厂级实用技巧：
1. **`concurrency`（按分组防重复跑）**：写上 `group: check-${{ github.event.pull_request.number || github.ref }}` 和 `cancel-in-progress: true`。**它只认分组名（分支/PR 号），不认账号**：
   - 不同人或不同分支先后合并到同一个 `main` 分支时，分组名相同，后一次（包含全部最新改动）会自动取消前一次旧运行，省额度；
   - 推送到两个不同开发分支（如 `feat-a` 和 `feat-b`）或两个不同 PR 时，分组名不同，互不干扰、各自跑完。
   - **安全红线**：`cancel-in-progress: true` **只能用在 CI 质检，绝不要用在 CD 部署任务上**（部署到停容器/跑迁移一半时被强行掐断会让线上卡在半死状态；CD 部署应设 `cancel-in-progress: false` 排队等前一次做完）。
2. **`services: postgres`（顺手起临时测试数据库）**：在临时电脑旁边自动起一个全新的 `postgres:17-alpine` 容器供测试用，跑完随临时机销毁，绝不碰线上真实数据库。
3. **关闭烧钱外部开关**：测试环境变量里显式把 `COLLECT_ENABLED: "false"`、`MODEL_CALLS_ENABLED: "false"`，保证 CI 测试绝不消耗真实大模型费用。
4. **`if: failure()`（失败自动保留排错现场）**：平时成功不刷屏，只有某一步报错时才执行 `docker compose logs --tail 80` 或 `tail -n 60` 打印最后几十行日志方便定位。

> [!NOTE] 一个项目在 CI 里要做哪些检查？是固定的还是自己定的？
> **骨架是行业通用的“4 层安检模板”，具体跑哪几层完全由开发者按项目大小自己挑着写**：
> 1. **格式与语法检查**（秒级）：如 `node --check`、ESLint、Prettier；
> 2. **静态类型检查**（秒～几十秒）：如 TypeScript `npm run typecheck`；
> 3. **自动化测试**（几十秒～几分钟）：单元测试、Playwright 端到端测试；
> 4. **试构建打包 + 冒烟测试**：如 `npm run build`、`docker compose build`、`/api/health` 验活；
> 此外还可按项目特点加专属规则（如 `xiaohao-daily` 的迁移锁表检查、`portal` 的防残留 `localhost:` 检查）。小项目只需挑 1～2 层（10 秒搞定），大项目则 4 层全上。

#### 2. 全栈 Docker 项目的 2 种 CD 部署路线对比

| 对比项 | 方案 1：SSH 通知服务器本机 `build`（入门首选） | 方案 2：GitHub 打好镜像推 GHCR → 服务器只 `pull`（进阶标准） |
|---|---|---|
| **打包在哪干** | 在你自己的云服务器上跑 `docker compose build` | 在内存 16G 的 GitHub 临时电脑上 `docker build` 并推到镜像仓库（如 GHCR） |
| **配置难度** | 简单，不需要配置镜像仓库登录与版本标签 | 略多几步（需配镜像仓库权限、改 `docker-compose.yml` 指向远端镜像） |
| **对云服务器要求** | 建议内存 ≥ 4GB（低配 2G 机容易构建卡顿） | 2G 小内存服务器也能飞快上线、不吃本机 CPU |

#### 3. 方案 1 完整安全部署脚本（持续交付：手动输入 `deploy` 确认 + 6 步安全顺序 + 上线冒烟验活）

```yaml
name: Deploy Xiaohao Daily (Manual)

# 只允许在 GitHub Actions 网页手动点 Run workflow 并输入 deploy 才执行
on:
  workflow_dispatch:
    inputs:
      confirm:
        description: '输入 deploy 确认发布到线上服务器'
        required: true
        type: string

jobs:
  deploy:
    # 防止手滑误点：没输入 deploy 就直接跳过
    if: ${{ inputs.confirm == 'deploy' }}
    runs-on: ubuntu-latest
    steps:
      - name: 通过 SSH 登录服务器按安全顺序更新并验活
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
          VPS_USER: ${{ secrets.VPS_USER }}
          VPS_SSH_KEY: ${{ secrets.VPS_SSH_KEY }}
          APP_DIR: ${{ secrets.DAILY_APP_DIR }}
          SITE_URL: ${{ secrets.DAILY_SITE_URL }}   # 如 https://ai-test.xiaohaoxek.com
        run: |
          mkdir -p ~/.ssh
          echo "$VPS_SSH_KEY" > ~/.ssh/id_deploy
          chmod 600 ~/.ssh/id_deploy

          # set -e：任何一步报错立刻中止，绝不带着坏状态往下跑！
          ssh -i ~/.ssh/id_deploy -o StrictHostKeyChecking=accept-new "$VPS_USER@$VPS_HOST" "
            set -e
            cd '$APP_DIR'
            # 1. 先备份线上数据库（出事的救命后悔药）
            mkdir -p backups
            docker compose exec -T db pg_dump -U aihot aihot > backups/pre-deploy-\$(date +%Y%m%d-%H%M%S).sql
            # 2. 拉取最新代码（服务器本地 .env 始终不动）
            git pull origin main
            # 3. 提前构建新镜像（此时旧网站仍在正常服务，不影响访客）
            docker compose build
            # 4. 迁移前先停旧的 api/worker/web（让 worker 收尾付费模型调用，避免旧代码与新表结构打架）
            docker compose stop api worker web
            # 5. 执行增量数据库迁移，只有迁移成功才启动新版容器
            docker compose run --rm setup && docker compose --profile https up -d
          "

          # 6. 上线后冒烟验活：隔几秒访问线上健康检查接口，确认真的活着！
          sleep 5
          curl --fail --silent --show-error --retry 5 --retry-delay 3 "$SITE_URL/api/health"
```

#### 4. 万一上线后发现严重 Bug：怎么快速回滚（Rollback）？

1. **纯改代码/页面、没动数据库表结构（占 90% 情况）**：
   - **最稳妥做法**：在 GitHub 上对那次出问题的 PR/Commit 点 **`Revert`**（生成一笔“撤销提交”推回 `main`），等 CI 变绿后再点一次 `Deploy` 重新发布；或紧急时 SSH 上服务器切回上一个好版本再重启容器。
2. **本次更新动了数据库迁移（涉及删表/改列等破坏性变更）**：
   - 先停掉新版 `api / worker / web` → 用第 1 步刚备份的 `backups/pre-deploy-xxx.sql` 恢复数据库 → 切回旧代码/旧镜像重新 `docker compose up -d` 满血复活。

## 易混淆 / 关键点

- **GitHub MCP 密钥 vs 浏览器登录状态**：API/MCP 密钥只能让工具通过接口读写 GitHub 数据；网页截图需要浏览器里真实的账号登录态（Cookie），两者互相独立。
- **免费额度与 Runner 计费**：私有仓库每月 2,000 分钟免费额度，Linux 1 倍扣费、macOS 10 倍扣费，因此默认始终优先选 `ubuntu-latest`。
- **CI 绿灯 ≠ 线上绝对无故障**：CI 只保证写进脚本里的检查项通过，视觉效果、服务器磁盘空间、外部 API 余额、证书到期等仍需监控与抽查。
- **YAML 缩进极其严格**：必须用空格缩进（通常 2 个空格一层），不能混用 Tab 键，否则工作流无法解析。

## 延伸

- 理解云端 Runner 里每一步 `run:` 背后执行的命令行工具：[[CLI 是什么]]
- 理解代码如何编译、打包、构建成产物：[[源码、编译、打包、构建与构建产物是什么]]
- 理解 Docker 镜像、容器、数据卷与 Docker Compose：[[Docker 是什么，镜像、容器与 Docker Compose 入门]]
- 理解反向代理（Nginx / Caddy）与 HTTPS 证书：[[Web 服务器、反向代理（Nginx 与 Caddy）与 HTTPS 证书是什么]]
- 理解环境变量的 4 种来源与 `.env`：[[环境变量与 .env 文件是什么]]
- 理解 CI 与上线后的快速验活检查：[[冒烟测试（Smoke Test）是什么]]
- 理解 CD 部署时通过加密通道遥控云服务器：[[SSH 是什么，能干什么]]
- 理解 API、SDK、MCP、Skill 的分工与配合：[[Skill、MCP、API 与 SDK 的区别与形态]]
- 后续系统课程中也有专门章节学习大型仓库的 CI/CD 工程规范：`deepseek_harness_study/06-GitHub-CI-CD/`（尚未开始）
