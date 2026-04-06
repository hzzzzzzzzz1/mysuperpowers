# MySuperpowers

MySuperpowers 是一套为你和 Codex 配对开发定制的本地 skills 框架。

它保留了 `superpowers` 里“先对齐、再规划、再执行、再验证”的开发纪律，但去掉了过重的流程编排、默认 sub-agent 依赖和过多文档产物，更适合真实日常开发。

## 核心特点

- `quick / standard / deep` 三档分流
- 默认走最轻安全流程，减少大模型额度消耗
- 保留 `brainstorm` 和 `plan`，但不强制冗长文档
- 默认单线程执行，sub-agent 仅在收益明确时启用
- 调试阶段强调根因追踪和显式验证
- 面向用户的说明优先使用中文

## 包含的 Skills

- `pair-route`
- `pair-brainstorm`
- `pair-plan`
- `pair-execute`
- `pair-debug-verify`
- `pair-finish`
- `pair-improve-skill`

## 与 Superpowers 的差异

- 不默认展开完整 spec 流程
- 不把 TDD 作为全局硬约束
- 不把 sub-agent 作为执行中心
- `standard` 任务默认内联推进
- 只在确有必要时落盘 `brief / plan`

## 安装到 Codex

让 Codex 执行：

```text
Fetch and follow instructions from https://raw.githubusercontent.com/hzzzzzzzzz1/mysuperpowers/refs/heads/main/.codex/INSTALL.md
```

详细说明见 [docs/README.codex.md](docs/README.codex.md)。

## 仓库结构

- [skills](skills)：核心 skills
- [docs](docs)：使用与安装文档
- [.codex](.codex)：Codex 安装入口

## 文档

- [Codex 安装说明](docs/README.codex.md)
- [工作流说明（中文）](docs/WORKFLOW.zh-CN.md)

## License

MIT
