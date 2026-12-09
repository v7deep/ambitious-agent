# Ambitious Agent

面向 AI Agent 的目标驱动工程技能。**V0.1 实验版**。

不是新的 Harness，也不是专家人设提示词，而是让 Agent 理解目标、采用专业方法、探索更优解、用外部证据验收的可复用元技能。

## 使用

1. 将整个 [skills/ambitious](skills/ambitious) 目录复制到你的 Harness 配置的技能目录，保留 references 和 assets。
2. 按对应 Harness 的文档加载或调用；不支持原生 Skill 时，明确要求 Agent 读取 SKILL.md 和相关参考文件。
3. 提出真实需求，例如：“使用 ambitious，降低渲染总耗时，不降低画质，先建立基线，最后提交可复现证据。”
4. 根据验收证据而不是完成报告判断结果。

Skill 本身不需要额外运行时。实际能力取决于工具、权限和模型；目前未完成 Claude Code、Pi、OpenCode 等环境的实测适配。

## 核心原则

- 提升目标层级，但不越过用户授权；明确实现要求不可擅自替换。
- 使用专业人员实际采用的工具和方法。
- 区分最低验收、预期目标、极限探索；极限目标不等于承诺。
- 按需组合能力、并发探索；简单任务直接做。
- 使用独立证据验收，不能为了通过而修改标准。
- 只沉淀真正可复用、非敏感且经过验证的经验。

参考：[核心技能](skills/ambitious/SKILL.md)、[目标契约](skills/ambitious/assets/goal-contract.schema.json)、[评估设计](evals/README.md)、[路线图](docs/roadmap.md)。

本项目是独立实践，不代表 Anthropic。尚无对照实验结果；许可证由仓库所有者另行决定。
