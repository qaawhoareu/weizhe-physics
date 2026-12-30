# 维哲物理建模系统架构

## 分层设计

1. 输入层：题干、图片、页面和题目元数据。
2. 感知层：Physics Vision，产出带证据的视觉对象与标注。
3. 建模层：Physics Constraint 与 Physics Topology，形成统一物理模型。
4. 计算层：Physics Solver，生成可追溯方程和数值结果。
5. 验证层：Physics QA，独立检查模型与结果。
6. 表达层：Physics Renderer，输出示意图、图表和动态场景。

## 统一模型建议

统一中间表示（IR）至少包含：
- entities：物体、元件、几何结构和场景实体。
- variables：符号、数值、单位、范围和方向约定。
- relations：接触、连接、支承、电连接和运动关系。
- constraints：几何、运动学、动力学、边界及初始条件。
- phases：过程阶段及阶段切换事件。
- evidence：每项数据/关系的文本或图像来源。
- uncertainty：置信度、候选解释和待确认项。
- equations：方程、来源、适用阶段和求解状态。
- validation：独立检查结果和失败原因。

## 关键架构原则

- 感知、物理推理、求解、渲染和验证职责分离。
- 统一对象 ID，保证跨模块追踪。
- 不确定性贯穿全流程，不在模块交接时丢失。
- 允许模型返回 PARTIAL 或 UNDETERMINED，不强迫输出完整答案。
- QA 独立于生成链路，避免自我验证。
