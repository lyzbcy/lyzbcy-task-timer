# lyzbcy-task-timer

> OpenClaw Skill：一次性任务提醒管理器

按 **50/10 节奏**自动排期，批量创建 cron 提醒，任务完成后自动清理。适合频繁使用的一次性工作/学习提醒场景。

## ✨ 功能

- 🕐 按自定义工作/休息节奏（默认 50min 工作 / 10min 休息）自动排时间表
- ⏰ 批量创建 cron 提醒（提前 5 分钟预警 + 准时提醒 + 休息提醒）
- 📊 展示可视化排期表
- 🔄 支持实时调整（提前完成、延后、跳过任务）
- 🧹 任务完成后自动清理所有 cron（`--delete-after-run`）
- 📝 每次排期保留历史记录

## 🎯 触发示例

```
"帮我安排一下今晚的工作"
"帮我排个计划，每50分钟休息10分钟"
"我有几个任务要完成，帮我定个时间表"
```

## 📁 数据结构

```
<workspace>/
└── task-timer/
    └── sessions/
        └── YYYY-MM-DD-HHmm.json    # 每次排期的记录
```

## 🔧 核心流程

1. **创建排期** — 输入任务列表（名称 + 预估耗时），自动生成时间线 + cron
2. **查看排期** — 列出当前 active 的 session 及 timeline 状态
3. **调整排期** — 实时响应用户反馈（提前/延后/跳过）
4. **完成清理** — 删除所有未触发的 cron，标记 session 完成

## 🔒 约束

- 所有 cron 都是**一次性**的（`--delete-after-run`）
- 同一时间只维护一个 active session
- cron 必须串行创建，禁止并行

## 安装

将 `SKILL.md` 复制到 OpenClaw workspace 的 `skills/lyzbcy-task-timer/` 目录即可。

```bash
cp SKILL.md ~/.openclaw/workspace/skills/lyzbcy-task-timer/SKILL.md
```

## License

MIT
