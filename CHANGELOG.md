# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

### 新增

- 注册子模块：`apps/qtcloud-health`、`packages/quanttide-health-toolkit`、`examples/default`
- 注册子模块：`data/context`、`data/journal`
- 注册子模块：`data/intention`（意图仓库，含个人/家庭/企业 + 数据安全产品思路）

### 变更

- 卸载 `apps/qthealth` 子模块（仓库移交 quanttide-archive 归档；`health.quanttide.com`、`studio.health.quanttide.com` 下线，域名/DNS/OSS 桶已删除）

- 实验室子模块改名：`examples/default` → `examples/quanttide-health-lab`（仓 quanttide-laboratory-of-health-management → quanttide-health-lab）
- 领域边界细化：个人（全面）/ 家庭（大病管理）/ 企业（共同问题管理），强调健康数据安全（与安全工程协同）
- qtcloud-health 补充产品定位（数据安全底线）

## [0.1.0] - 2026-08-16

### 新增

- 初始化健康管理领域仓库
