# OpenClaw 多 Agent 配置说明

## 推荐设计
将 `coordinator` 作为唯一外部入口。所有外部消息先进入 `coordinator`，再由其调用其余 7 个内部角色。

## 必须满足的条件
- 每个 agent 使用独立 workspace
- 每个 agent 使用独立 agentDir
- 不得复用 agentDir
- 必须显式开启 agent-to-agent 通讯
- 必须将 8 个角色加入 allowlist

## 推荐 JSON5 配置片段
```json5
{
  agents: {
    list: [
      { id: "coordinator", default: true, workspace: "~/.openclaw/workspace-coordinator", agentDir: "~/.openclaw/agents/coordinator/agent" },
      { id: "researcher", workspace: "~/.openclaw/workspace-researcher", agentDir: "~/.openclaw/agents/researcher/agent" },
      { id: "industry_analyst", workspace: "~/.openclaw/workspace-industry", agentDir: "~/.openclaw/agents/industry_analyst/agent" },
      { id: "company_analyst", workspace: "~/.openclaw/workspace-company", agentDir: "~/.openclaw/agents/company_analyst/agent" },
      { id: "dpi_modeler", workspace: "~/.openclaw/workspace-dpi", agentDir: "~/.openclaw/agents/dpi_modeler/agent" },
      { id: "fact_checker", workspace: "~/.openclaw/workspace-fact", agentDir: "~/.openclaw/agents/fact_checker/agent" },
      { id: "assumption_auditor", workspace: "~/.openclaw/workspace-auditor", agentDir: "~/.openclaw/agents/assumption_auditor/agent" },
      { id: "bear_case_agent", workspace: "~/.openclaw/workspace-bear", agentDir: "~/.openclaw/agents/bear_case_agent/agent" },
    ],
  },
  bindings: [
    { agentId: "coordinator", match: { channel: "telegram" } },
  ],
  tools: {
    agentToAgent: {
      enabled: true,
      allow: [
        "coordinator",
        "researcher",
        "industry_analyst",
        "company_analyst",
        "dpi_modeler",
        "fact_checker",
        "assumption_auditor",
        "bear_case_agent",
      ],
    },
  },
}
```

## 运行原则
除非有强理由，不建议让用户直接管理全部 8 个 agent。优先使用 `coordinator` 统一入口。
