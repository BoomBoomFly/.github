# JMU AIR LAB 协作规范（类 Linear 工作流）

本规范用于将实验室在 GitHub 组织 `BoomBoomFly` 下的多仓库研发、上机调试与知识沉淀统一到一套轻量工作流中。

## 1. 角色分工：GitHub Projects × 仓库 × 知识库

- **GitHub Projects（过程与排期总控）**：跨仓库汇总 `BoomBoomFly` 主仓、`uav_ws`、`ugv_ws`、`swarm_ws`、`air-arm`、`FPGA`、`mcu` 等所有任务与 PR，负责排优先级、按组会 Cycle 推进。
- **各业务仓库（代码与 Issue/PR）**：具体任务和 Bug 建在对应仓库（主线默认建在 `BoomBoomFly` 主仓），通过 PR 关联 `Closes #编号` 驱动状态自动流转。
- **`BoomBoomFly_knowledgebase`（长期知识沉淀）**：排障结论、实验 SOP、论文笔记、标定流程统一沉淀在 Obsidian 知识库（`20_调试` / `30_笔记` / `40_发布`），结项 Issue 回贴笔记路径。

## 2. 组织级 Project 字段定义（`JMU AIR LAB 研发总控`）

对标 Linear 的核心字段：

| 字段 | 类型 | 选项 / 说明 |
| --- | --- | --- |
| **Status** | Single select | `Triage（待分拣）`、`Backlog`、`Todo`、`In Progress`、`In Review / 上机测试`、`Done` |
| **Priority** | Single select | `P0 紧急`、`P1 高`、`P2 中`、`P3 低` |
| **Track** | Single select | `UAV 无人机`、`UGV 地面机器人`、`Swarm 集群`、`Arm 机械臂`、`MCU & FPGA`、`Vision & 算法`、`文档与基建` |
| **Cycle** | Iteration | 按实验室组会周期滚动（建议 1~2 周一个 Cycle） |
| **Type** | Single select | `功能开发`、`上机调试 Bug`、`实验与仿真`、`文献调研`、`硬件/采购` |

## 3. 推荐看板视图（Views）

1. **当前组会 Cycle（Board 看板）**：按 `Status` 分列，过滤 `Cycle = @current`，组会直接按列过进度与阻塞项。
2. **按方向总览（Table 表格）**：按 `Track` 分组，各方向负责人快速查看各自积压与负责人。
3. **Triage 待分拣（Table 表格）**：过滤 `Status = Triage`，新提交的问题统一在此定优先级、指派负责人并放入对应 Cycle。
4. **Roadmap 路线图（Roadmap 视图）**：按比赛、答辩、论文或联调节点排时间轴。

## 4. 日常协作节奏

1. **提任务 / 报 Bug**：在对应仓库点击 **New Issue**，选用对应模板填写目标或复现环境，自动进入总看板 `Triage` 或 `Backlog`。
2. **组会排期**：确认本 Cycle 要推进的卡片，将状态改为 `Todo`，指定 `Assignees` 与 `Priority`。
3. **开发与提 PR**：
   - 开始动手时将卡片拖到 `In Progress`。
   - 提交 PR 时在正文填写 `Closes #编号` 并勾选验证方式；PR 创建后卡片流转至 `In Review / 上机测试`。
4. **验收与沉淀**：PR 合入后 Issue 自动关闭并流转至 `Done`；如有踩坑或新 SOP，在 `BoomBoomFly_knowledgebase` 补笔记并把路径贴回 Issue。
