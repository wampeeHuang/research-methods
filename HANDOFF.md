# HANDOFF — 2026-06-24

## 本次完成

- 创建 `D:\workspace\lab\research-methods\` 调研方法画廊
- 从 4 个技能提取方法论为 runbook：project-scheme、solution-design、seller-research、B站选题调研
- 统一格式：流程总览 → 每步做什么/搜什么/产出什么/门禁标准
- 版式：editorial-scroll（Swiss 滚动长页 + 明暗主题切换）
- 方法论与版式通过 `{{FILL}}` 接口解耦

## 4 种方法

| 方法 | 场景 | 来源技能 |
|------|------|---------|
| content-channel-scout | 内容频道选题方向 | 深渊放映厅 Phase 1 调研 |
| product-decision-gate | 产品/方案该不该做 | project-scheme (B→A→C) |
| architecture-renovation | 系统架构重设计 | solution-design (五阶段) |
| seller-product-research | 电商选品可行性 | seller-research (初筛+四关) |

## 决策

- **文件 > 技能**：项目库可进化成网站（选场景→出报告），技能做不到
- **方法泛化**：content-channel-scout 不写死 B站，B站是参数不是方法
- **版式固定**：只有一种 editorial-scroll，自带明暗主题。等 ≥3 种版式再建路由
- **技能原文件不动**：runbook 是从技能提取的副本，技能目录保持原样继续服务现有触发词

## 目录

```
D:\workspace\lab\research-methods\
├── CLAUDE.md
├── HANDOFF.md
├── layouts\editorial-scroll\
│   ├── skeleton.html        ← CSS 内嵌，{{FILL}} 占位
│   └── style.css            ← CSS 规范源
└── methods\
    ├── CLAUDE.md
    ├── content-channel-scout\    ← 选题调研
    ├── product-decision-gate\    ← 产品决策门禁
    ├── architecture-renovation\  ← 架构旧改
    └── seller-product-research\  ← 电商选品
```

## 下一步

- 宪法接路由：接到调研任务 → 查 research-methods/CLAUDE.md 匹配方法
- 有 ≥3 种版式后建版式路由
- 技能触发词逐步迁移到"读 runbook → 执行"
