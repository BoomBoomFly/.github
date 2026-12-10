# JMU AIR LAB 协作规范（类 Linear 工作流）

本规范用于将实验室在 GitHub 组织 `BoomBoomFly` 下的多仓库研发、上机调试与知识沉淀统一到一套高效率轻量工作流中。结合 AI 辅助工具的高研发节奏，任务按 **1天 / 3天 / 7天** 拆解，对齐**每周一、周五组会**推进。

## 1. 角色分工：GitHub Projects × 仓库 × 知识库

- **GitHub Projects（[JMU AIR LAB 研发总控](https://github.com/orgs/BoomBoomFly/projects/2)）**：跨仓库汇总 `BoomBoomFly` 主仓、`uav_ws`、`ugv_ws`、`swarm_ws`、`air-arm`、`FPGA`、`mcu`、`BoomBoomFly_knowledgebase` 等所有任务与 PR，负责排优先级、标周期档位并按周推进。
- **各业务仓库（代码与 Issue/PR）**：具体任务和 Bug 建在对应仓库（主线默认建在 `BoomBoomFly` 主仓，资料整理建在 `BoomBoomFly_knowledgebase`），通过 PR 关联 `Closes #编号` 驱动状态自动流转。
- **`BoomBoomFly_knowledgebase`（长期知识沉淀）**：排障结论、实验 SOP、论文笔记、标定流程统一沉淀在 Obsidian 知识库（`20_调试` / `30_笔记` / `40_发布`），结项 Issue 回贴笔记路径。

## 2. 组织级 Project 字段定义（`JMU AIR LAB 研发总控`）

对标 Linear 的核心字段：

| 字段 | 类型 | 选项 / 说明 |
| --- | --- | --- |
| **Status** | Single select | `Triage（待分拣）`、`Backlog`、`Todo`、`In Progress`、`In Review / 上机测试`、`Done` |
| **任务周期** | Single select | `1天`（当日速战）、`3天`（短冲刺）、`7天`（周级交付） |
| **Priority** | Single select | `P0 紧急`、`P1 高`、`P2 中`、`P3 低` |
| **Track** | Single select | `UAV 无人机`、`UGV 地面机器人`、`Swarm 集群`、`Arm 机械臂`、`MCU & FPGA`、`Vision & 算法`、`文档与基建` |
| **Cycle** | Iteration | 每周一滚动的 **7 天**迭代周期（`Week 1 / Week 2 / ...`） |
| **任务类型** | Single select | `功能开发`、`上机调试 Bug`、`实验与仿真`、`文献调研`、`硬件/采购` |
| **Start date / Target date** | Date | 任务起止日期，供 Roadmap 时间线视图使用 |

## 3. 推荐看板视图（Views）

1. **本周冲刺 Cycle（Board 看板）**：按 `Status` 分列，过滤 `cycle:@current`，周一周五组会直接按列过进度与阻塞项。
2. **按周期节奏看任务（Table 表格）**：按 `任务周期` 分组（`1天` / `3天` / `7天`），一眼看清短周期速战与周级任务分布。
3. **按方向总览（Table 表格）**：按 `Track` 分组，各方向负责人快速查看各自积压与负责人。
4. **Roadmap 路线图（Roadmap 视图）**：使用 `Start date` 与 `Target date`，按比赛、答辩、论文或联调节点排时间轴。

## 4. 每周一 / 周五组会与日常协作节奏

- **周一例会（立项与排期）**：
  - 过一遍 `Triage（待分拣）` 与 `Backlog`，确认本周 `Week` Cycle 的 `Todo` 清单；
  - 给每张卡标好负责人、`Priority` 与 **`1天 / 3天 / 7天`** 周期（`3天` 任务刚好覆盖周一开干、周四收尾、周五展示）。
- **周中推进（开发与提 PR）**：
  - 开工时将卡片移至 `In Progress`；`1天` 任务尽量当日闭环；
  - 提 PR 时在正文写 `Closes #编号` 并勾选验证方式，卡片流转至 `In Review / 上机测试`。
- **周五例会（演示与复盘）**：
  - 重点过 `In Review / 上机测试` 与 `Done` 产出，演示实机/仿真效果，清理卡点；
  - PR 合入后 Issue 自动流转 `Done`；将本周踩坑、参数和 SOP 归档到 `BoomBoomFly_knowledgebase` 并贴回 Issue。
