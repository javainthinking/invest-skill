---
name: invest-skill
description: openclaw 投委会式投资研究 skill。用于在 openclaw / 小龙虾 中搭建或运行 8 个 agent 协作的投资研究流程，包含 agent-to-agent 通讯开启要求、角色分工、证据优先分析、交叉质询、veto 机制、国资红线检查、正式报告结构、角色决策附录，以及自然语言或自然语言加文件的最简输入方式。适用于把单一问答升级为可发布、可复用、可审计的 openclaw 投资研究 skill。
---

# Invest Skill

为 OpenClaw / 小龙虾提供一套可发布、可复用的投委会式投资研究工作流。

## 快速开始

当用户要求“搭建投资研究多 Agent 系统”“在 OpenClaw 中做 8 Agent 投委会流程”“把投资研究方法沉淀为可复用 skill”“给出正式投委会报告结构”时，使用本 skill。

优先执行：
1. 将用户输入标准化为任务卡。
2. 建立事实与证据底稿。
3. 按 8 个角色运行分析、博弈、审计和仲裁。
4. 生成正式结论与附录摘要。
5. 如用户要在 OpenClaw 中落地，给出 agent-to-agent、workspace、agentDir、skills 目录和发布方式说明。

## 最简输入

若用户只给自然语言，将其整理为：

```yaml
target: ""
question: ""
horizon: ""
notes: ""
attachments: []
```

若用户未提供更多信息，使用以下默认值：
- 报告语言：默认中文，必要处补英文术语或双语标题
- 语气：正式审慎 + 投委会专业
- 结论集合：`invest` / `do_not_invest` / `continue_due_diligence` / `insufficient_evidence`
- 国资红线：合规风险、国有资产保值增值、产业协同、技术安全、数据安全、政治与舆情风险、国家战略匹配度

更具体的输入样例见 `references/user-template.md`。

## 8 个角色

固定使用以下 8 个角色：
1. `researcher`
2. `industry_analyst`
3. `company_analyst`
4. `dpi_modeler`
5. `fact_checker`
6. `assumption_auditor`
7. `bear_case_agent`
8. `coordinator`

仅允许 `coordinator` 作为对外统一入口。角色职责、禁止项和附录字段见 `references/agent-specs.md`。

## 工作流

除非用户明确要求缩小范围，否则使用以下顺序：
1. 任务标准化
2. 证据收集与事实底稿
3. 各角色初始立场
4. 提取 3 至 5 个关键分歧
5. 交叉质询
6. 补证、修正、降置信度或标记未解决
7. 事实审计与假设审计
8. 红线检查
9. 仲裁与最终建议
10. 生成主报告与各角色附录摘要

## 证据与风控规则

### 证据优先
- 重要判断必须附来源、时间、置信度。
- 关键数字缺失时标记为 `unknown` 或 `unverified`。
- 不得把推测伪装成既定事实。
- 原始事实只能被标记 `valid` / `weak` / `stale` / `invalid` / `conflicting`，不得被静默改写。

### 防止假共识
- 不得为了推进流程而压平分歧。
- `fact_checker` 与 `assumption_auditor` 拥有 veto 权。
- `bear_case_agent` 必须保留最强下行情景，即使其他角色偏乐观。

### 防止记忆漂移
- 角色输出必须结构化。
- 同一指标、情景名、假设名必须前后一致。
- 附录必须记录：输入、主张、证据、假设、收到的质疑、修正、未解决问题。

## 输出要求

正式输出至少包括：
- 执行摘要
- recommendation
- 支持理由
- 反对理由
- 未解决分歧
- 结论翻转条件
- 下一步尽调问题
- 角色决策附录

完整模板见 `references/report-template.md`。

## OpenClaw / 小龙虾 落地规则

当用户要求在 OpenClaw 中启用该 skill：
- 将外部消息只路由到 `coordinator`。
- 每个 agent 必须使用独立 `workspace`。
- 每个 agent 必须使用独立 `agentDir`。
- 严禁复用 `agentDir`。
- 必须显式开启 `agentToAgent` 并将 8 个角色加入 allowlist。
- skill 可以放在 `<workspace>/skills/invest-skill`，也可以作为共享 skill 放到 `~/.openclaw/skills/invest-skill`。
- 如要发布到 ClawHub，先整理 skill 目录与说明，再按 `references/openclaw-publish.md` 执行。

OpenClaw 配置片段见 `references/openclaw-config.md`。

## 参考文件

按需读取：
- `references/agent-specs.md`
- `references/openclaw-config.md`
- `references/openclaw-publish.md`
- `references/user-template.md`
- `references/report-template.md`
- `references/red-line-checklist.md`
- `references/bilingual-guidelines.md`
- `references/github-release-guide.md`

## 结果格式

向用户给结果时，优先输出：
1. 当前结论
2. 核心支持论据
3. 核心反对论据
4. 未解决分歧
5. 结论翻转条件
6. OpenClaw 落地建议（若用户要部署）

如用户要求完整报告，再按 `references/report-template.md` 展开。
