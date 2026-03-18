# OpenClaw / 小龙虾 发布说明

## 本 Skill 的发布形态
OpenClaw 使用 AgentSkills 兼容的技能目录。最简单的发布方式是直接发布 `invest-skill/` 目录。

## 本地安装
将 `invest-skill` 放入：
- `<workspace>/skills/invest-skill`，仅当前 workspace 生效
- `~/.openclaw/skills/invest-skill`，作为本机共享 skill

如果同名 skill 同时存在于多个位置，OpenClaw 以 workspace 目录优先，其次是 `~/.openclaw/skills`。

## ClawHub 发布建议
1. 清理无用文件，只保留 `SKILL.md` 和必要的 `references/`、`assets/`。
2. 确认 `SKILL.md` frontmatter 中 `name` 与目录名一致。
3. 为 skill 准备公开说明、标签和版本说明。
4. 使用 ClawHub CLI 发布或同步：
   - `clawhub install <skill-slug>` 用于安装
   - `clawhub sync --all` 用于扫描和发布更新
5. 发布前先在本地 workspace 验证 skill 是否能被 OpenClaw 正常加载。

## 仓库发布建议
- 仓库名建议：`invest-skill`
- README 说明：目标用户、使用方式、OpenClaw 配置要求、输入模板、输出模板、已知限制
- Release 建议：
  - `v0.1.0` 初始可发布版
  - 说明 8 个角色、红线检查、OpenClaw 配置与双语输出支持
