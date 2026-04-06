# MySuperpowers 工作流说明

## 设计目标

这套框架解决的是两个常见问题：

1. 任务简单时，传统重流程会浪费大模型额度和执行时间。
2. 任务复杂时，完全自由发挥又容易失控。

所以 MySuperpowers 采用“默认轻量，必要时升级”的方式。

## 三种模式

### quick

适用于：

- 小改动
- 低风险
- 易回滚
- 不涉及架构、迁移、数据模型变化

特点：

- 通常隐式路由
- 不单独落盘文档
- 直接进入执行

### standard

适用于：

- 多步骤任务
- 有一定风险，但仍然局部可控
- 需要 brief、plan、验证，但不值得进入重流程

特点：

- 先 brief，再短 plan
- 默认不单独开很多回合
- 默认不启用 sub-agent

### deep

适用于：

- 架构调整
- API 或数据模型变化
- 安全、性能、并发敏感变更
- 迁移或长周期任务

特点：

- 默认保留 durable brief / plan
- 按 milestone 执行
- review 和验证强度更高

## 各 Skill 职责

### pair-route

决定走 `quick / standard / deep` 中的哪一种。

### pair-brainstorm

通过高信息密度的 yes/no 问题快速对齐需求，并产出最小 `brief`。

### pair-plan

把批准后的 brief 变成短而可执行的 plan。

### pair-execute

执行当前最小任务单元，默认本地串行推进。

### pair-debug-verify

用于根因追踪、缩小问题范围和验证修复有效性。

### pair-finish

用于干净收尾，明确验证结果、风险和后续动作。

### pair-improve-skill

用于持续优化这套框架本身。

## 额度优化原则

- 尽量减少额外回合，而不是只减少文档字数
- 不把简单任务无谓升级成复杂流程
- 不默认使用 sub-agent，因为它经常增加总调用量
- 对复杂任务保留必要的规划和验证，不为省额度牺牲质量
