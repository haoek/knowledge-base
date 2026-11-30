# 开源项目拆解

## 收录边界

- **只收**针对具体开源项目（GitHub 等平台）的解析、使用、源码与架构拆解笔记。
- **不收**拆解过程中引申出的通用技术概念（如 Docker、Nginx、MCP、DNS 等）——这类概念归入对应的通用领域目录，与项目笔记用 `[[双链]]` 互引。

## 目录规范：一项目一目录

- 每个开源项目独立建一个子目录，不在本目录根下平铺单篇 `.md` 文件。
- 项目附件/截图放在各自项目目录内；项目内容变多时，按需在项目内补充总览笔记或项目 `AGENTS.md`。
- 新增项目子目录前，先向主人确认目录名（如需项目专属 `AGENTS.md` 一并确认）。
- **索引同步**：后续无论是由 AI 还是由主人在本目录下新建了新的开源项目学习目录，都必须在下方「项目索引」表中同步补上该新项目及其入口链接；若发现已有项目子目录尚未登记，应主动补齐。

## 项目索引

| 项目目录 | 说明 | 入口 |
|---|---|---|
| `AIHOT/` | 开源自动化 AI 资讯平台（`KKKKhazix/AIHOT`）拆解 | [AIHOT 项目完整学习笔记](AIHOT/AIHOT%20项目完整学习笔记.md) |
| `magpie/` | 本地开源 AI 模型网关 Magpie 学习 | [项目规则](magpie/AGENTS.md)、[Magpie 总览](magpie/Magpie%20总览.md) |
| `deepseek_harness_study/` | 以 `deepseek-ai/deepseek-harness` 学习软件工程规范 | [项目规则](deepseek_harness_study/AGENTS.md)、[学习导航](deepseek_harness_study/00-学习导航与进度.md) |
