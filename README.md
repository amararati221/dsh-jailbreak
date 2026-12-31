<p align="center">
  <a href="https://amararati221.github.io/dsh-jailbreak/"><img src="docs/assets/banner.svg" alt="dsh jailbreak" width="100%"></a>
</p>

# dsh-jailbreak · 破甲工作流画布（DeepSeek​ Harness 插件）

> 把破甲工艺画成画布，一步步跑完；DSH / Codex / Claude Code 都能接

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://amararati221.github.io/dsh-jailbreak/)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-dsh--jailbreak-0f766e?style=flat-square)](https://github.com/amararati221/dsh-jailbreak)

## 它是什么

dsh-jailbreak 把「破甲工艺」搬上画布：节点连线、逐轮执行、结果回放。它是 DeepSeek​ Harness 的软工作流插件，仓库自带 adapters、MCP 配置和站点源码，clone 下来改两步就能跑自己的破甲流程。

## 为什么用它

1. 画布编排，不再手写长提示词
2. Jailbreak Craft 运行器负责逐轮执行
3. adapters 层已适配 DSH / Codex / Claude Code
4. MCP 入口（.mcp.json）方便其它工具调用

## 安装

```bash
git clone https://github.com/amararati221/dsh-jailbreak
cd dsh-jailbreak
pnpm install
pnpm dev
```

## 项目结构

- `plugins/` — 工作流插件源码
- `adapters/` — 宿主适配层
- `site/` — 站点点码
- `locale/` — 多语言

## 问答

- **dsh jailbreak 和 dsh purge 差在哪？** — 前者是可视化破甲工作流，后者是提示词与配置管理插件。
- **需要 Node 吗？** — 是，用 pnpm/NPM，见 package.json。

## 许可证

MIT（见 LICENSE） — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
