# Skill 来源核对

核对日期：2026-12-04

本页记录本机 `user-installed` skills 中已由历史维护记录和 GitHub `SKILL.md` 路径共同确认的来源。CAD、机器人和制造类 skills 按用户要求排除。这里只记录来源元数据，不复制第三方 skill 正文；许可仍未逐项核实。

## 已核实来源

| 上游仓库 | 本机 skill | GitHub 对应路径 | 证据 |
|---|---|---|---|
| [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 19 个 `nature-*` skills，含 `nature-shared` | `skills/<name>/SKILL.md`；19 个路径均已逐项读取验证 | 历史维护记录列为 Nature skills 来源；仓库 README 说明 `skills/` 下 `nature-*` 是可安装单元，`nature-shared` 是共享支持包 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | `academic-paper`、`academic-paper-reviewer`、`academic-pipeline`、`deep-research` | 同名目录下的 `SKILL.md`；4 个路径均已验证 | 历史维护记录列为来源；仓库路径与本机 skill 名称一致 |
| [WUBING2023/PaperSpine](https://github.com/WUBING2023/PaperSpine) | `paper-spine` | `src/skill/SKILL.md` | 历史维护记录列为来源；仓库文档说明其 Codex 安装名为 `paper-spine` |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | `ppt-master` | `skills/ppt-master/SKILL.md` | 历史维护记录列为来源；仓库路径与本机 skill 名称一致 |

## 未映射项

清单中其余 skills 的 `upstream` 保持 `null`。插件缓存目录名和插件版本只能说明本机安装包位置，不能单独证明其 GitHub 上游。CAD、CAD viewer、URDF、SRDF、SDF、DXF、G-code、Bambu、SendCutSend 和 step-parts 均不参与本次来源统计。
