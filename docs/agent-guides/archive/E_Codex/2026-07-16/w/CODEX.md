# Workspace Rules

- `work/`：临时检查、草稿和中间文件。
- `outputs/`：需要交付给用户的文件。
- 根目录仅保存工作区规则与任务摘要，例如 `CODEX.md`、`Abstract.md`。
- 不修改 Codex 系统配置、密钥或全局依赖，除非用户明确批准。
- 涉及技能时，先检查实际目录和 `SKILL.md`；不直接修改系统技能或插件缓存。
- 修改后至少验证目标文件存在、YAML 头部包含 `name` 与 `description`。

