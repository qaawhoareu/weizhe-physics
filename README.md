# 维哲物理（Weizhe Physics）技能仓库

本仓库用于维护高中物理智能建模工具的专业 Skills、测试规范与架构文档。

## 目标

建立从题干/图像理解，到物理对象与约束建模、方程求解、场景渲染和独立验证的可复用工作流。重点支持北京高中物理及通用高中物理题型。

## Skills

| Skill | 职责 |
|---|---|
| [physics-vision](skills/physics-vision/SKILL.md) | 题干与物理图像联合理解、视觉要素提取 |
| [physics-constraint](skills/physics-constraint/SKILL.md) | 物理条件、边界条件和约束方程提取 |
| [physics-topology](skills/physics-topology/SKILL.md) | 物体、电路、绳轮、接触和连接拓扑 |
| [physics-solver](skills/physics-solver/SKILL.md) | 符号/数值求解与物理一致性检查 |
| [physics-renderer](skills/physics-renderer/SKILL.md) | 从结构化模型生成二维/三维场景描述 |
| [physics-qa](skills/physics-qa/SKILL.md) | 独立验证、盲测、错误分类和回归测试 |

## 建议工作流

1. Vision 提取题干、图像和读数证据。
2. Constraint 与 Topology 构建结构化物理模型。
3. Solver 建立并求解方程组。
4. QA 独立验证物理正确性和模型完整性。
5. Renderer 在模型通过必要校验后生成可视化。

## 重要原则

- 不把题库中的已有答案或固定模型作为识别模板。
- 明确区分题目直接给出的事实、视觉推断和待确认假设。
- 不确定的图像读数、连接关系或接触状态必须标注置信度，不能伪装成确定事实。
- 物理求解与图形渲染分离；渲染结果不能作为物理正确性的证据。
- 所有关键结果保留可追溯的证据、方程、单位和验证记录。
- 失败时报告失败原因，不用猜测补齐缺失条件。

## 目录

- `skills/`：六个专业 Skill。
- `tests/benchmark/`：盲测基准规范。
- `tests/regression/`：回归测试规范。
- `docs/`：统一模型和系统架构说明。

## 使用说明

每个 Skill 目录包含独立的 `SKILL.md`。将需要使用的 Skill 目录放入支持 Agent Skills 的运行环境所规定的 Skills 路径，并按该环境的规则启用。仅将文件存入 GitHub 仓库，不会自动使 ChatGPT 对话加载这些 Skills。
