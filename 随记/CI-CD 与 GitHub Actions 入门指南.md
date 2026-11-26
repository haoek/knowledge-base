---
tags: [CI-CD, GitHub Actions, 自动化部署, DevOps, Docker, 工程规范]
created: 2026-11-26
---

# CI/CD 与 GitHub Actions 入门指南

## 一句话结论

**CI/CD** 就是给软件项目搭一套**“自动质检（CI）+ 自动发货上线（CD）”的云端流水线**：你把代码 `git push` 到 GitHub 后，GitHub Actions 会自动租一台干净的临时电脑替你安装依赖、检查语法、跑测试、试构建；全部通过后，再自动（或等你点一下按钮）把最新版同步部署到线上服务器。

## 问题背景

当个人项目（如静态门户网站 `portal` 和带数据库/Docker 的全栈项目 `xiaohao-daily`）都已经托管到 GitHub 后，如果每次改完代码都要靠人肉记忆去跑检查命令、登录服务器拉代码、停旧服务、重建容器，不仅枯燥费时，还很容易漏步骤或把半成品误发上线。因此需要理解 CI/CD 的核心原理、GitHub Actions 的工作机制与界面用法，并结合实际项目安全落地。

## 解释

### 一、CI 和 CD 分别是什么意思？

CI/CD 其实是由两个紧密衔接的环节组成的缩写：

1. **CI（Continuous Integration，持续集成）= 自动质检员**
   - **做什么**：每次你往 GitHub 推送代码（`push`）或提交合并请求（`Pull Request`），系统立刻自动拉取最新代码，在一台**全新的干净电脑**上重跑一遍安装依赖、语法/类型检查、自动化测试、构建打包。
   - **价值**：第一时间发现“在我自己电脑上能跑，换台电脑就报错”的问题，把有 Bug 的代码拦在上线之前。
2. **CD（持续交付 / 持续部署）= 自动打包发货员**
   - 行业里 CD 有两层略有不同的含义，对个人开发者非常实用：
     - **持续交付（Continuous Delivery）**：CI 质检全部通过，安装包/镜像也准备好了，但**最后一步由人点一下“发布”按钮才上线**（适合带数据库、有改动风险的正式站）。
     - **持续部署（Continuous Deployment）**：CI 质检一通过，**全程无人值守自动更新到线上服务器**（适合纯静态网站或测试环境）。

**生活化例子：食品加工厂的自动化产线**
- 以前没有 CI/CD，就像**家庭小作坊**：厨师炒完菜（写完代码），自己尝一口觉得行，就亲自装盒、骑车送货（手动 SSH 登录服务器更新）。赶时间时容易忘尝咸淡、送错地址，甚至打翻汤。
- 有了 CI/CD，就像**现代食品产线**：菜一放上传送带（`git push`），先过**自动质检机**（CI：查重金属、测保质期、查包装漏不漏），任何一项不合格直接亮红灯踢出产线；全部绿灯合格后，进入**自动装车发货段**（CD：冷链车按固定路线准时送到门店，或者停在装货台等店长签字放行）。

**对应关系**：
- 厨师把做好的半成品放上传送带 ≈ 开发者把代码 `git push` 到 GitHub
- 质检仪器逐项检测 ≈ CI 自动运行语法检查、类型检查、单元测试、Docker 构建验证
- 自动冷链发货 / 店长签字发车 ≈ CD 自动部署到云服务器或 GitHub Pages

**类比边界（不能当真的地方）**：
- 现实产线每天耗材、机器都在持续运行；而 GitHub Actions 是**按次临时租机器**——平时不推代码时不占机器、不花时间，推一次代码才临时开一台全新的云端虚拟机，跑完立刻销毁。
- 现实质检机能查出物理变质，但软件的 CI **只能查出你提前写好规则和测试用例的问题**（例如“排版好不好看”“第三方 API 余额够不够”，如果没写对应检查，CI 也会给绿灯）。

**没有 CI/CD 会怎样？**
- 容易踩中经典的“在我电脑上是好的”（因为本机留着旧缓存、全局装过工具，换台干净机器立刻报错）；
- 每次上线都要靠人肉记忆敲一长串 SSH 和 Docker 命令，容易漏备份、忘停旧进程；
- 因为发布麻烦又怕搞挂线上，慢慢变得不敢频繁小步迭代，攒一大堆改动一次性上线反而更容易出大事故。

---

### 二、底层原理：GitHub Actions 是怎么跑起来的？

GitHub Actions 是 GitHub 内置的自动化流水线平台。它的工作原理并不神秘，本质就是**在云端按剧本自动敲 CLI 命令**（见 [[CLI 是什么]]）：

```text
【教学示意：GitHub Actions CI/CD 完整运行原理】

你的电脑 (本地改代码)
   │  1. 执行 git push，把代码推上 GitHub
   ▼
GitHub 仓库 (托管代码 + .github/workflows/*.yml 剧本)
   │  2. 触发事件 (如 push 到 main 分支 / 手动点按钮)
   ▼
GitHub Actions 调度中心
   │  3. 临时租一台全新的云端虚拟机 (Runner，例如 ubuntu-latest)
   ▼
┌────────────────────────────────────────────────────────┐
│  云端临时 Ubuntu 电脑 (Runner)                          │
│                                                        │
│  【Job 1：CI 自动质检】                                 │
│    Step 1: 拉取仓库代码 (actions/checkout)              │
│    Step 2: 安装运行环境 (如 Node.js 24)                 │
│    Step 3: 装依赖、跑语法/类型检查、跑测试、试构建       │
│         │                                              │
│         ├─ 有一步报错 ──► 立刻亮红叉停止，发失败通知！   │
│         └─ 全部绿灯通过                                 │
│                ▼                                       │
│  【Job 2：CD 自动发布】(需要 needs: ci 通过才跑)        │
│    Step 1: 从 GitHub Secrets 保险箱取出 SSH 私钥        │
│    Step 2: 连上你的云服务器 / 或推送到 GitHub Pages     │
│    Step 3: 按安全顺序更新线上文件或重启 Docker 容器      │
└────────────────────────────────────────────────────────┘
   │  4. 任务结束，这台临时 Ubuntu 电脑立刻被彻底销毁！
   ▼
你的线上网站已更新，访客刷新即可看到最新版
```

#### 看懂配置必须认识的 6 个核心零件

| 英文词 | 中文意思 | 一句话解释 | 在配置里长什么样 |
|---|---|---|---|
| **Workflow** | 工作流 / 剧本 | 一整套自动化流程，存放在仓库的 `.github/workflows/` 目录下，后缀是 `.yml` 或 `.yaml` | `.github/workflows/check.yml` |
| **Event / Trigger** | 触发器 | 规定“什么时候自动开跑”（推代码、提 PR、定时、或手动点按钮） | `on: [push, pull_request, workflow_dispatch]` |
| **Job** | 任务 / 大工段 | 剧本里的大任务（如 `ci`、`docker`、`deploy`）。**默认并行跑**；要排队等前一个通过再跑，加 `needs:` | `jobs:` 下的每一项 |
| **Step** | 步骤 / 小动作 | 每个 Job 里从上到下依次执行的动作：用现成积木写 `uses:`，直接敲命令写 `run:` | `steps:` 下的每一条 `-` |
| **Runner** | 执行器 | GitHub 临时借给你跑任务的云端虚拟机（最常用 Linux：`ubuntu-latest`） | `runs-on: ubuntu-latest` |
| **Secrets** | 机密变量 | GitHub 提供的密码保险箱（在仓库 `Settings → Secrets and variables → Actions`），用来存 SSH 私钥、服务器 IP、API Key | `${{ secrets.VPS_SSH_KEY }}` |

> [!CAUTION] 密钥管理铁律
> 服务器的 SSH 私钥、密码、数据库密码、大模型 API Key **绝对不能直接写进 `.yml` 文件或提交到 Git 仓库**。必须存进 GitHub 的 **Secrets**，运行时由 GitHub 安全注入，且日志里会自动打码隐藏为 `***`。

---

### 三、真实 GitHub 界面认路（截图导览）

> 说明：个人私有仓库在未登录浏览器下无法直接公开访问，以下 3 张截图采集自 GitHub 官方公开样板仓库 `actions/starter-workflows` 的真实页面，**页面布局、标签位置、任务节点图和步骤日志与登录自己私有仓库后看到的界面完全一致**。

#### 1. Actions 总览列表页

打开任意 GitHub 仓库，点击顶部导航栏的 **Actions** 标签进入总控台：

![GitHub Actions 列表页真实截图](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/01-github-actions-列表页.png)

重点看四个区域：
- **顶部标签栏**：高亮的 `Actions` 就是流水线总入口（旁边的 `Settings` 用来配置 `Secrets` 和 `Pages`）。
- **左侧 Workflows 列表**：列出你 `.github/workflows/` 文件夹里的每一个 `.yml` 剧本（例如在 `xiaohao-daily` 仓库里，左边会看到 `Check`）。点进某一个剧本后，如果它配了 `workflow_dispatch`，右上角还会出现一个 `Run workflow` 手动触发按钮。
- **中间运行历史列表**：每次推代码都会多出一行记录。绿色对勾 = 全部通过；红色叉号 = 某步出错；黄色旋转圆圈 = 正在跑；黄色感叹号 = 等待人工审批/确认。
- **右侧时间与耗时**：显示什么时候触发、一共跑了多久。

#### 2. 单次运行详情页与可视化任务图

点击列表里的任意一条运行记录，可以看到这次流水线的全局摘要和 Job 关系图：

![GitHub Actions 运行详情与任务图真实截图](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/02-github-actions-运行详情与任务图.png)

重点看三个区域：
- **顶部摘要条**：显示是谁/什么事件触发、对应哪一次 Git 提交（如 `e3c451d` on `main`）、最终状态（`Success` / `Failure`）和总耗时。
- **左侧 `All jobs`**：列出本次运行包含的所有大工段（比如 `xiaohao-daily` 里会列出 `check` 和 `docker` 两个 Job）。
- **中间可视化节点图**：直观展示哪些 Job 并行跑、哪些 Job 有先后依赖（配置了 `needs:` 时，两个卡片之间会出现一条箭头连线，前一个绿了才跑后一个）。

#### 3. 单个 Job 的步骤清单与排错日志

继续点进左侧的任意一个 Job，就能看到这台临时电脑从开机到关机每一步干了什么：

![GitHub Actions 单个 Job 步骤列表真实截图](附件/CI-CD%20与%20GitHub%20Actions%20入门指南/03-github-actions-单个Job步骤列表.png)

- 每一行对应 `.yml` 里的一个 `Step`（例如拉取代码 `Checkout repository`、安装依赖、运行测试等），右边标着单步耗时。
- 登录自己账号后，点击任意一步（尤其是出现**红叉**的那一步）可以展开完整的终端输出日志——把报错日志复制给 AI，就能快速定位哪行代码或配置出了问题。

---

### 四、结合两个真实项目：现状解剖与分步落地方案

下面直接对照本地实际存在的两个仓库（只读分析，未改动业务代码）来拆解怎么用：

| 对比维度 | 项目一：`portal`（个人门户网站） | 项目二：`xiaohao-daily`（小好的日报） |
|---|---|---|
| 项目形态 | 纯静态网页（`index.html`、`styles.css`、`entries.js`、`main.js`、`assets/`），无数据库、无构建步骤 | 全栈应用（Node.js 24 + TypeScript + PostgreSQL 17 + Docker Compose + Caddy HTTPS） |
| 当前 CI 状态 | **暂无**（没有 `.github/workflows/`） | **已有完整专业 CI**（`.github/workflows/check.yml`，含 `check` 与 `docker` 两个 Job） |
| 当前 CD 状态 | **暂无**（目前靠手动核对与发布） | **暂无**（目前按 `docs/deploy.md` 手动备份并更新容器） |
| 推荐上手顺序 | **第 1 步先练手**：结构最简单，几秒跑完，最适合亲手跑通完整 CI + CD | **第 2 步进阶**：先学会看懂现成 CI 日志，再加“手动点按钮触发”的安全 CD |

---

#### 案例一：先看懂 `xiaohao-daily` 仓库里已有的真实 CI（`.github/workflows/check.yml`）

你其实不用从零想象，你的 `xiaohao-daily` 仓库里已经躺着一份教科书级别的 CI 剧本，核心结构拆解如下：

```yaml
# 剧本名称：会显示在 GitHub Actions 左侧菜单里
name: Check

# 触发条件：满足以下任意一条就自动开跑
on:
  push:
    branches: [main]       # 1. 往 main 分支推代码时自动跑
  pull_request:            # 2. 提合并请求（PR）时自动跑
  workflow_dispatch:       # 3. 允许在 GitHub 网页上手动点“Run workflow”按钮开跑

# 并发控制：如果短时间连续 push 两次，自动取消旧的那次，省时间省免费额度
concurrency:
  group: check-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  # ===== 大工段 1：代码与业务功能全套质检 =====
  check:
    runs-on: ubuntu-latest          # 向 GitHub 租一台最新 Ubuntu 虚拟机
    timeout-minutes: 25             # 最多跑 25 分钟，防止死循环白耗额度
    services:
      postgres:                     # 顺手在同一台机器旁起一个临时 PostgreSQL 17 数据库
        image: postgres:17-alpine
    steps:
      - uses: actions/checkout@...  # 把仓库代码拉进临时电脑
      - uses: actions/setup-node@... # 装好 Node.js 24
      - name: Install
        run: npm ci                 # 严格按锁文件装依赖
      - name: Online migration safety
        run: node scripts/check-migrations.ts ... # 检查数据库迁移是否会锁表
      - name: Typecheck
        run: npm run typecheck      # TypeScript 类型检查
      - name: Build web
        run: npm run build -w @aihot/web # 试构建前端网页
      - name: Web tests
        run: npm run test:web       # 用 Playwright 跑浏览器测试
      - name: Backend tests
        run: npm test               # 跑后端自动化测试
      - name: Smoke check of the built site
        env:
          COLLECT_ENABLED: "false"      # 关掉采集和模型调用，绝不花真实的模型费用！
          MODEL_CALLS_ENABLED: "false"
        run: ...                    # 真实启动前后端，检查 /api/health 与 MCP 接口是否正常

  # ===== 大工段 2：Docker 容器化打包与启动验证（与 check 并行跑） =====
  docker:
    runs-on: ubuntu-latest
    steps:
      # 生成一份临时测试 .env（同样关闭采集与模型调用）
      # 执行 docker compose up -d --build 真实构建并启动 5 个容器
      # 对容器版站点跑一次冒烟检查，最后 docker compose down -v 清理
```

**现在就能做的观察**：登录 GitHub 打开 `haoek/xiaohao-daily` → 点顶部 **Actions** → 左侧点 **Check**，就能看到你之前推送代码触发过的真实运行记录！

---

#### 案例二：拿 `portal`（个人门户网站）亲手搭第一条完整 CI + CD

`portal` 只有几个静态文件，结合 `portal/AGENTS.md` 里的发布注意事项，最适合做成“**自动语法检查 + 防 `localhost` 误发检查 + 自动部署**”。

##### 方案选型（CD 往哪发？）

| 发布路线 | 适合情况 | 优点 | 注意点 |
|---|---|---|---|
| **路线 A：GitHub Pages** | 门户独立展示，不需要和腾讯云服务器混放 | 免费、免维护、不用配 SSH 密钥、自动配 HTTPS，可绑自定义域名 | 国内访问速度受 GitHub Pages 线路影响；私有仓库使用 GitHub Pages 通常需公开仓库或付费方案 |
| **路线 B：SSH 自动同步到自己的云服务器**（推荐，因你已有腾讯云服务器与自定义域名） | 门户和日报共用同一台服务器/域名（由 Caddy 或 Nginx 托管） | 国内访问稳、私有仓库完全免费、控制权 100% 在自己手里 | 需要一次性把服务器的部署 SSH 密钥配进 GitHub Secrets |

##### 参考剧本示例（以路线 B：同步到云服务器为例）

在 `portal` 仓库新建文件 `.github/workflows/ci-deploy.yml`：

```yaml
# 剧本名称：个人门户自动质检与发布
name: Portal CI & Deploy

on:
  push:
    branches: [main]       # 推送到 main 分支时自动执行
  workflow_dispatch:       # 也支持在 GitHub 网页手动点按钮触发

jobs:
  # ===== 第一段（CI）：自动质检 =====
  ci:
    runs-on: ubuntu-latest
    steps:
      # 1. 拉取仓库代码到临时电脑
      - name: 拉取代码
        uses: actions/checkout@v4

      # 2. 装好 Node.js，用来做 JS 语法检查
      - name: 准备 Node 环境
        uses: actions/setup-node@v4
        with:
          node-version: 24

      # 3. 检查两个 JS 文件有没有拼写/语法错误（对应 portal/AGENTS.md 里的验证要求）
      - name: 检查 JS 语法
        run: |
          node --check entries.js
          node --check main.js

      # 4. 关键防坑检查：防止把本机调试用的 http://localhost:3000 误发到线上！
      - name: 检查是否残留 localhost 链接
        run: |
          if grep -q "localhost:3000" entries.js; then
            echo "错误：entries.js 里还留着 localhost:3000，发布前请改成公网地址！"
            exit 1
          fi

  # ===== 第二段（CD）：质检通过后自动同步到云服务器 =====
  deploy:
    needs: ci              # 关键！必须等上面的 ci 任务绿灯通过才会执行
    runs-on: ubuntu-latest
    steps:
      - name: 拉取代码
        uses: actions/checkout@v4

      # 把静态文件通过 SSH + rsync 增量同步到云服务器的网站目录
      # 注意：所有敏感信息都从 GitHub Secrets 读取，绝不写死在文件里
      - name: 同步静态文件到云服务器
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}         # 服务器公网 IP
          VPS_USER: ${{ secrets.VPS_USER }}         # 登录用户名（如 ubuntu）
          VPS_SSH_KEY: ${{ secrets.VPS_SSH_KEY }}   # 专用部署 SSH 私钥
          TARGET_DIR: ${{ secrets.PORTAL_DIR }}     # 服务器上存放门户静态文件的目录
        run: |
          mkdir -p ~/.ssh
          echo "$VPS_SSH_KEY" > ~/.ssh/id_deploy
          chmod 600 ~/.ssh/id_deploy
          # 只同步网站运行需要的静态文件，排除 .git、.github 和 AGENTS.md
          rsync -avz --delete \
            -e "ssh -i ~/.ssh/id_deploy -o StrictHostKeyChecking=accept-new" \
            --exclude='.git/' \
            --exclude='.github/' \
            --exclude='AGENTS.md' \
            ./ "$VPS_USER@$VPS_HOST:$TARGET_DIR/"
```

##### 落地配置步骤（路线 B 一次性准备）

1. **在服务器上准备一把专用 SSH 钥匙**（只给部署用，别拿个人最高权限私钥到处放）：生成密钥对，把公钥追加进服务器 `~/.ssh/authorized_keys`。
2. **把敏感信息放进 GitHub 保险箱**：打开 GitHub 上 `personal-portal` 仓库 → 顶部 **Settings** → 左侧 **Secrets and variables** → **Actions** → 点击 **New repository secret**，依次填入 `VPS_HOST`、`VPS_USER`、`VPS_SSH_KEY`、`PORTAL_DIR`。
3. **提交 `.github/workflows/ci-deploy.yml` 并 `git push`**：打开仓库的 **Actions** 标签页，看着 `ci` 先变绿，接着 `deploy` 自动变绿，刷新线上门户页面即可看到最新改动。

---

#### 案例三：给 `xiaohao-daily` 加 CD 时必须守住的安全原则

`xiaohao-daily` 和 `portal` 完全不是一个风险量级——它有 **PostgreSQL 数据库、数据库迁移、付费大模型调用、5 个 Docker 容器**。

> [!IMPORTANT] 强烈建议：先做“持续交付（手动点按钮）”，不要直接做“一 push 就全自动上线”
> - **方案推荐**：保留现有的 `check.yml` 每次 `push` 自动跑 CI；另外新建一个专门的 `.github/workflows/deploy.yml`，触发条件只写 `workflow_dispatch`（手动点按钮触发），并且必须先确认线上测试站或当前 commit 的 `Check` 已经全绿。
> - **更新顺序必须严格遵守 `docs/deploy.md`**：先备份数据库 → `git pull` → `docker compose build` → 停止 `api`、`worker`、`web`（等进行中的付费模型调用正常收尾，并避免旧代码和数据库迁移打架）→ 跑 `docker compose run --rm setup` 执行迁移 → **只有迁移成功才执行 `docker compose up -d` 启动新容器**。
> - **`.env` 永远只留在服务器本地硬盘**，绝不放进 GitHub 仓库。

参考骨架（手动触发安全部署工作流 `.github/workflows/deploy.yml`）：

```yaml
name: Deploy Xiaohao Daily (Manual)

# 只允许手动在 GitHub Actions 页面点“Run workflow”按钮触发，避免误推代码直接动线上库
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
      - name: 通过 SSH 登录服务器按安全顺序更新
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
          VPS_USER: ${{ secrets.VPS_USER }}
          VPS_SSH_KEY: ${{ secrets.VPS_SSH_KEY }}
          APP_DIR: ${{ secrets.DAILY_APP_DIR }}   # 服务器上 xiaohao-daily 的目录
        run: |
          mkdir -p ~/.ssh
          echo "$VPS_SSH_KEY" > ~/.ssh/id_deploy
          chmod 600 ~/.ssh/id_deploy

          # 远程登录服务器，严格按 docs/deploy.md 顺序执行（任何一步出错 set -e 会立刻停下）
          ssh -i ~/.ssh/id_deploy -o StrictHostKeyChecking=accept-new "$VPS_USER@$VPS_HOST" "
            set -e
            cd '$APP_DIR'
            # 1. 更新前先做一次数据库备份（示例：落盘到备份目录，按实际备份脚本调整）
            mkdir -p backups
            docker compose exec -T db pg_dump -U aihot aihot > backups/pre-deploy-\$(date +%Y%m%d-%H%M%S).sql
            # 2. 拉取最新代码
            git pull origin main
            # 3. 构建新镜像（国内服务器可按需加 --build-arg NPM_REGISTRY=https://registry.npmmirror.com）
            docker compose build
            # 4. 迁移前先停旧的 api/worker/web（让 worker 收尾正在跑的付费任务）
            docker compose stop api worker web
            # 5. 执行数据库迁移与种子数据，只有成功才启动新服务（带 HTTPS 时保留 --profile https）
            docker compose run --rm setup && docker compose --profile https up -d
          "
```

---

## 易混淆 / 关键点

1. **免费额度与私有仓库计费**：
   - GitHub 个人免费账号对**公开仓库**提供免费的 Actions 运行时长；对**私有仓库**每月提供 **2,000 分钟**免费额度（Linux Runner 1 分钟计 1 分钟，macOS 计 10 倍，所以尽量都用 `ubuntu-latest`）。
   - `xiaohao-daily` 的 `check.yml` 包含两个大任务（装 Playwright、起数据库、建 Docker 镜像），每次推送大约耗费几分钟到十几分钟；若频繁推送私有仓库，可在 GitHub 个人设置 `Billing and licensing` 中留意当月剩余分钟数。
2. **持续交付（Delivery）vs 持续部署（Deployment）**：
   - 两者都叫 CD，区别只在最后一步“需不需要人点一下确认按钮”。静态小站适合全自动持续部署，带数据库的业务系统更适合先做手动确认的持续交付（或只全自动发到测试站）。
3. **CI 绿灯 ≠ 线上绝对无故障**：
   - CI 只能保证“你写进检查脚本里的项目全通过了”。视觉样式偏差、服务器磁盘空间不足、外部模型 API 欠费、域名证书过期等，仍需要健康检查、告警和人工抽查兜底。
4. **本地 Git Hooks vs 云端 CI**：
   - 本地电脑装的提交前检查（Git Hooks）只在本机生效、容易被跳过；云端 CI 跑在 GitHub 提供的全新干净虚拟机上，绕不开、环境完全一致，才是最终把关的“独立裁判”。
5. **`.yml` 缩进极其严格**：
   - YAML 文件靠空格缩进表示层级（不能用 Tab 键，通常 2 个空格一层），缩进错一格 GitHub Actions 就会直接报语法错误不运行。

## 延伸

- 理解云端 Runner 里每一步 `run:` 背后执行的工具形态：[[CLI 是什么]]
- 理解 CD 部署时如何通过加密通道遥控云服务器：[[SSH 是什么，能干什么]]
- 理解本笔记提到的 MCP 接口检查、API 与 SDK 概念：[[Skill、MCP、API 与 SDK 的区别与形态]]
- 理解服务器镜像与环境变量管理基础：[[云服务器的镜像是什么，怎么选]]
- 后续系统课程中也有专门章节深入学习大型仓库的 GitHub CI/CD 规范：见 `deepseek_harness_study/06-GitHub-CI-CD/`（尚未开始学习）
