---
tags: [Docker, 容器, 镜像, Dockerfile, Docker Compose, 运维, 服务器]
created: 2026-11-27
---

# Docker 是什么，镜像、容器与 Docker Compose 入门

## 一句话结论

**Docker** 是一套把**“软件代码 + 依赖包 + 运行环境（如 Node.js 24）+ 系统基础零件”全部打进一个标准化独立箱子（容器）里运行**的工具；**Docker Compose** 则是用来一键拉起并编排多个容器协同工作的“多容器总管家”。只要目标机器装了 Docker，拿到镜像一条命令就能跑出 100% 一致的环境，彻底终结“在我电脑上是好的，上服务器就报错”。

## 问题背景

现代网站往往不是一个单文件程序，而是一整套复杂依赖组合（例如 `xiaohao-daily` 需要特定版本的 Node.js 24、PostgreSQL 17 数据库、系统级工具 `pg_dump`、前后端进程和反向代理）。如果每次换电脑或换云服务器都要手动从零安装配置，极易因为版本不一致、端口冲突或依赖打架而失败。需要从零搞懂 Docker 的核心原理、常见概念与日常命令。

## 解释

### 一、没有 Docker 会怎样？（Docker 解决的 3 大痛点）

假设刚买了一台空白的腾讯云 Ubuntu 服务器，想把 `xiaohao-daily` 跑起来。**没有 Docker 时**：
1. **环境配置极易翻车**：得手动装指定版本的 Node.js 24（装成 Node 18 就报错）、手动装 PostgreSQL 17 数据库、建库建用户、装系统依赖 `postgresql-client`、`ca-certificates`。
2. **多项目互相打架**：哪天你在同一台服务器上再装第二个项目，它要求 Node 18 或另一个数据库版本，两个项目装在同一套系统里很容易冲突崩掉。
3. **迁移和重装极其痛苦**：换一台新服务器，上面 10 步脏活得重新手敲一遍，漏一步就启动不了。

**有了 Docker 之后**：每个软件连同它需要的所有运行环境，都封装在各自独立的“集装箱（容器）”里。服务器只要装好 Docker，**一条命令直接运行，环境 100% 一致，且多个容器彼此隔离互不打架**。

---

### 二、Docker 的 6 个核心零件（先看全图）

![Docker 核心原理：从配方文件到运行中的隔离容器](附件/Docker%20是什么，镜像、容器与%20Docker%20Compose%20入门/01-Docker核心四概念关系图-教学示意.svg)

顺着图把 6 个零件彻底分清：

| 零件 | 英文 | 一句话大白话 | 关键特点 |
|---|---|---|---|
| **① 制造配方** | `Dockerfile` | 一份纯文本清单，写明怎么一步步造出镜像 | 存在你的 Git 代码仓库里，包含 `FROM`、`COPY`、`RUN`、`CMD` |
| **② 镜像** | Image | 执行 `docker build` 照配方造出来的**只读成品模板** | 里面装着精简系统环境 + Node/Python + 依赖 + 代码；**还没通电运行** |
| **③ 容器** | Container | 执行 `docker run` 把镜像通电启动起来的**运行中隔离实例** | **1 个镜像可以同时开出多个容器**；秒级启动；删掉容器时，里面的临时文件会清空 |
| **④ 镜像仓库** | Registry | 存放和分发镜像的云端“应用商店” | 如 Docker Hub、GitHub GHCR、阿里云镜像仓库；`docker pull` 下载，`docker push` 上传 |
| **⑤ 端口映射** | Ports | 在封闭容器墙上开一扇门，把宿主机端口转发进容器 | 如 `"8080:3000"` = 服务器外面的 8080 端口连到容器里面的 3000 端口 |
| **⑥ 数据卷** | Volume | 把容器内的数据目录挂载到云服务器真实硬盘的**防丢数据保险柜** | **容器升级删旧建新时，挂在数据卷里的数据库和用户文件稳稳保留绝不丢失！** |

> [!NOTE] Docker 容器 vs 传统虚拟机（VM）有什么区别？
> - **传统虚拟机**（如 VMware、腾讯云整台云主机）：要虚拟出一整套完整的独立操作系统，笨重、开机几十秒、动辄吃掉好几个 GB 内存。
> - **Docker 容器**：**共用宿主机（你的云服务器）的 Linux 操作系统内核**，只隔离各自的进程、文件和网络，所以**1 秒就能启动、极其省内存**，一台小服务器轻松同时跑十几个容器。

---

### 三、亲眼看懂一份真实 `Dockerfile`（你的 `xiaohao-daily/Dockerfile`，仅 33 行）

```dockerfile
# ===== 第 1 阶段（base）：准备所有角色共用的基础底座 =====
# FROM：从官方镜像仓库拉一个装好 Node.js 24 的精简版 Linux 作为底子，起名 base
FROM node:24-trixie-slim AS base
# WORKDIR：在容器里面把当前工作目录切到 /app（相当于 cd /app）
WORKDIR /app
# RUN：在容器里装好备份数据库用的 postgresql-client 工具和 HTTPS 根证书
RUN apt-get update \
 && apt-get install -y --no-install-recommends postgresql-client ca-certificates \
 && rm -rf /var/lib/apt/lists/*

# ===== 第 2 阶段（build）：临时加工车间（装依赖 + 构建前端） =====
FROM base AS build
# ARG：允许构建时传入参数（例如大陆服务器传国内 npm 镜像加速地址）
ARG NPM_REGISTRY=
# COPY：先把 package.json 和锁文件拷进去装依赖（利用缓存，代码改了但依赖没改时不重装）
COPY package.json package-lock.json ./
# ...（省略各子模块 package.json 的 COPY 行）
RUN npm ci --no-audit --no-fund ${NPM_REGISTRY:+--registry=$NPM_REGISTRY}
# 把全部业务源码拷进容器
COPY . .
# 执行第 1 课学过的前端构建，构建完顺手删掉上线不需要的开发依赖（npm prune --omit=dev）
RUN npm run build -w @aihot/web && npm prune --omit=dev --no-audit --no-fund

# ===== 第 3 阶段（最终成品镜像）：只带走精简成品，扔掉临时垃圾 =====
FROM base
ENV NODE_ENV=production
# 只把第 2 阶段加工好的 /app 成品拷进这个干净镜像里（这叫“多阶段构建”，镜像更小更安全）
COPY --from=build --chown=node:node /app /app
RUN mkdir -p /data && chown node:node /data
USER node                     # 用普通用户而非最高权限 root 跑程序，更安全
EXPOSE 3000                   # 声明这个程序监听 3000 端口
CMD ["node", "apps/web/server.ts"]   # 容器启动时默认执行的命令
```

---

### 四、什么是 Docker Compose（`docker-compose.yml`）？

**为什么光有单个 Docker 容器还不够？**
一个真实网站往往要同时跑好几个容器配合干活。拿你的 `xiaohao-daily` 来说，一共需要 **6 个容器**：数据库 `db` + 初始化迁移 `setup` + 后端接口 `api` + 后台任务 `worker` + 网页前端 `web` + HTTPS 门卫 `caddy`。如果每次上线都要人手敲 6 条又长又复杂的 `docker run` 命令、自己盯着先后顺序，极易出错。

**Docker Compose 就是“多容器总管家”**：把所有容器的镜像、启动命令、环境变量（`env_file: .env`）、端口、数据卷和先后依赖（`depends_on`）统一写进一份 **`docker-compose.yml`** 文件里，以后只需**一条命令一键拉起全家桶**！

![Docker Compose 多容器编排实景：你的 xiaohao-daily 项目](附件/Docker%20是什么，镜像、容器与%20Docker%20Compose%20入门/02-Docker-Compose多容器编排-xiaohao-daily实景-教学示意.svg)

看懂图里 3 个极其精妙的设计：
1. **1 个镜像开 4 个不同角色的容器**：`setup`、`api`、`worker`、`web` 全部复用同一个 `aihot-app` 镜像，只是在 `docker-compose.yml` 里各自覆写了不同的启动 `command`！
2. **容器间靠“名字”在私有内网通信**：`web` 找后端不用记复杂 IP，直接访问 `http://api:3001`；`api` 连数据库直接连 `db:5432`；而且 `db` 不写 `ports:` 对外暴露，外网黑客根本扫不到你的数据库端口！
3. **自动按依赖顺序启动（`depends_on`）**：先起 `db` 等健康检查通过 → 再跑一次性 `setup` 容器执行数据库迁移并自动退出 → 迁移成功后才启动 `api`、`worker` → 最后起 `web` 和 `caddy`。

---

### 五、真要上手用 Docker：日常最常用的 8 条命令速查

| 场景 | 命令 | 干什么用 |
|---|---|---|
| **一键构建并后台启动** | `docker compose up -d --build` | 按 `Dockerfile` 构建镜像，并按顺序在后台（`-d` = detached 后台静默运行）拉起所有容器 |
| **带 HTTPS 门卫启动** | `docker compose --profile https up -d --build` | 顺带把带 `profiles: ["https"]` 标记的 `caddy` 容器一起拉起来 |
| **看所有容器活得好不好** | `docker compose ps` | 列出每个容器的状态（`Up` 正常运行 / `Exited` 已退出）和端口映射 |
| **看实时报错日志（排错神器）** | `docker compose logs -f api` | 持续滚动查看 `api` 容器里打印的文字日志（按 `Ctrl+C` 退出查看，不会关停容器） |
| **优雅停止指定容器** | `docker compose stop api worker web` | 停掉旧服务容器（更新前迁移数据库时必做），**不会删数据** |
| **临时跑一次任务并清理** | `docker compose run --rm setup` | 临时启动 `setup` 跑数据库迁移，跑完自动删除这个临时容器（`--rm`） |
| **钻进运行中的容器干活** | `docker compose exec -T db psql -U aihot -d aihot` | 直接进到 `db` 数据库容器里执行 SQL 查询或备份 |
| **拉取云端现成镜像** | `docker compose pull` | 当镜像是 GitHub Actions 打好推到仓库时，服务器只需 `pull` 下载现成镜像，自己不用 `build` |

## 易混淆 / 关键点

1. **线上绝对不要随便敲 `docker compose down -v`！**
   - `docker compose down` 会停掉并移除容器和虚拟网络，但会保留你的数据卷（数据安全）；
   - **加上 `-v` 会把挂载的数据卷（`db` 数据库、`data` 文件）一起彻底删除！** 只有在 CI 临时测试机或彻底清空重来时才用 `-v`。
2. **绝不把 `.env` 密钥打进 Docker 镜像里**：
   - 镜像是可分发模板，密码和 API Key 应该留在服务器本地 `.env` 文件里，通过 `docker-compose.yml` 的 `env_file: .env` 在容器启动时动态注入。
3. **并不是所有项目都要上 Docker**：
   - 像 `xiaohao-daily` 这种多进程 + 数据库 + 复杂环境的全栈项目非常适合 Docker；
   - 像 `personal-portal` 这种只有 5 个静态 HTML/CSS/JS 文件的小页面，直接放网页目录即可，硬套 Docker 反而多此一举。
4. **记得定期清理废弃旧镜像**：
   - 每次重建镜像，旧版本镜像会留在硬盘里占空间；小硬盘云服务器隔阵子可以运行 `docker image prune` 清理不再使用的无用旧镜像。

## 延伸

- 理解 Dockerfile 里执行的前端构建过程：[[源码、编译、打包、构建与构建产物是什么]]
- 理解容器内外通过命令行交互的基础：[[CLI 是什么]]
- 理解在云服务器上远程敲 Docker 命令的入口：[[SSH 是什么，能干什么]]
- 理解在 CI/CD 中如何由 GitHub Actions 自动验证和构建 Docker 镜像：[[CI-CD 与 GitHub Actions 入门指南]]
