<p align="center">
  <a href="https://amararati221.github.io/dsh-jailbreak/"><img src="docs/assets/banner.svg" alt="dsh jailbreak" width="100%"></a>
</p>

# dsh-jailbreak · 破甲工作流画布（DeepSeek​ Harness 插件）

> 把破甲工艺画成画布，一步步跑完；DSH / Codex / Claude Code 都能接

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://amararati221.github.io/dsh-jailbreak/) [![version-1.4.0](https://img.shields.io/badge/version-1.4.0-0f766e?style=flat-square)](https://github.com/amararati221/dsh-jailbreak/releases) [![DSH-0.2.x](https://img.shields.io/badge/DSH-0.2.x-1d4ed8?style=flat-square)](https://github.com/amararati221/dsh-jailbreak) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-dsh--jailbreak](https://img.shields.io/badge/keyword-dsh--jailbreak-a855f7?style=flat-square)](https://github.com/amararati221/dsh-jailbreak)

## 这是什么

把破甲词的生产做成一条可复用流水线：在画布上编排节点（画布 → 执行破甲词制作 → 任意 AI 破甲），运行、回放、再导出成 .wf.zip 分享。仓库同时提供 stdio MCP Server 模式和本地画布模式（127.0.0.1:4318，SSE 同步）；内置「破甲制作 v4」起始工作流与官方工作流在线更新（SHA-256 校验）。

## 功能要点

1. 画布编排破甲工艺 → 一键跑到任意 AI 破甲
2. 双形态：stdio MCP Server / 本地画布（SSE 实时同步）
3. 内置「破甲制作 v4」起始工作流，.wf.zip 一键导入
4. 官方 7 套工作流一键更新（下载 → SHA-256 校验 → 无损替换）
5. 跨宿主：DeepSeek​ Harness / Antigravity / Claude Code / Codex / Grok
6. adapters/ 适配层 + site/ 站点源码随仓库

## 目录说明

- `AGENTS.md` — 仓库协作说明
- `CHANGELOG.md` — 更新日志
- `README.en.md` — 英文说明
- `README.ja.md` — 日文说明
- `THIRD_PARTY_NOTICES.md` — 第三方声明
- `adapters` — 各 AI 宿主适配层
- `assets` — 图标与素材
- `biome.json` — 代码风格配置
- `cordis.patch.yml` — 宿主补丁配置
- `docs` — 文档与站点
- `llms.txt` — 面向 LLM 的仓库说明
- `locale` — 多语言文案
- `package.json` — 依赖与脚本
- `plugins` — 工作流插件主体（画布与运行时）
- `pnpm-lock.yaml` — 依赖锁
- `pnpm-workspace.yaml` — 工作区配置
- `scripts` — 构建与发布脚本
- `site` — 站点源码
- `src` — 核心源码
- `tests` — 单元测试
- `tsconfig.build.json` — TS 构建配置
- `tsconfig.json` — TS 配置
- `tsdown.config.ts` — 打包配置
- `vitest.config.ts` — 测试配置

## 安装

```bash
git clone https://github.com/amararati221/dsh-jailbreak
cd dsh-jailbreak
pnpm install
pnpm dev
```

## 问答

- **dsh jailbreak 和 dsh purge 差在哪？** — 前者是可视化破甲工作流，后者是提示词与配置管理插件。
- **需要 Node 吗？** — 是，用 pnpm/NPM，见 package.json。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
