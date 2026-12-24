# VideoSkill

用于 AI 视频制作的可复用 Agent Skill，当前版本：**video-production-director v0.3**（设计门禁逻辑已测试，真实预演评测待验证）。

## 内容

- [Skill 入口](.agents/skills/video-production-director/SKILL.md)：导演方向、真实产品上下文、参考调研、剧本与分镜、设计门禁、混合渲染、动态资产、语义转场、音画、独立审片和迭代预算。
- [规范](.agents/skills/video-production-director/references/)：按需读取相关专题，避免全量加载。
- [模板](.agents/skills/video-production-director/templates/)：简报、分镜、审片记录、动效资产。
- [案例与动效目录](.agents/skills/video-production-director/catalogs/)：待核实的案例线索和待积累的动效资产。
- [评测计划](.agents/skills/video-production-director/evals/README.md)：对照实验、成片盲评、质量与成本独立记录。

## 使用

在支持仓库级 Agent Skills 的 Codex 环境中打开本仓库，使用 Skill 名称 video-production-director；或将完整的 .agents/skills/video-production-director 目录复制到支持的 Skill 目录。其他客户端的发现与调用方式以其官方文档为准。

## 静态验证

运行：

    python .agents/skills/video-production-director/scripts/validate.py

检查元信息、引用路径、JSON、模板必填字段和资产审批条件。设计门禁逻辑回归：

    python .agents/skills/video-production-director/scripts/test_design_gate.py

运行门禁时使用项目自己的镜头表与评审证据。此检查不代表真实模型运行、连续成片盲评、音画同步或 Token 效率验证通过。候选动效库初始为空，参考案例仍需核验。

本次上传仅包含通用 Skill 及其原有评测计划，不包含任何项目私有素材、成片、账户数据或模型凭证。
