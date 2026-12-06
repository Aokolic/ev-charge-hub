# EV Charge Hub

[![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.162%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)](https://www.sqlalchemy.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8%20%2F%209%20InnoDB-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Tests](https://img.shields.io/badge/Acceptance%20Tests-86%20Passed-22C55E)](#quick-start)

面向新能源充电运营商的多租户充电运营与结算后端平台。系统采用 **DDL-First（数据库唯一真源）** 架构，贯通场站与充电设施资产管理、高并发扫码启停与分时计费、按月分区遥测监控与告警工单闭环、隐私脱敏与优惠券核销、运营商月结对账与发票红冲全链路，提供 **80 个 REST 接口**、**5 类 RBAC 角色隔离视图** 及 **86 项独立临时库自动化验收测试**。

---

## 系统架构

```mermaid
flowchart TB
    FE[Multi-Role Web Console\ndriver / fleet / ops / settlement / admin] --> API[FastAPI REST API · 80 Endpoints]
    API --> AUTH[Security & Auth Middleware\nPBKDF2-100k · HS256 JWT 403 Freeze Check · 423 Brute-Force Lock]
    API --> ERR[Global MySQL Error Translator\n1062→409 · 1451/1452/3819/1644→400]
    AUTH --> SVC[Domain Services & DAO Layer\nstation · order · monitor · user · settle]
    SVC --> DB[(MySQL InnoDB · DDL-First\n21 Tables · 21 RBAC Views · 7 Procs · 19 Triggers\nSTORED Generated Columns · Monthly RANGE Partitions)]
```

---

## 核心工程设计

* **引擎层高并发防重与资金一致性**：
  * 充电订单表通过 **STORED 生成列（`active_gun_id`）+ 唯一索引（`uk_gun_active`）** 配合 `SELECT ... FOR UPDATE` 固定加锁序，在数据库引擎层彻底杜绝同枪并发重复开单、一车多绑与超付/超核销；
  * 金额、电价、电量与功率全程严格保持 `DECIMAL` / `Decimal` 精确计算，发票表触发器禁止物理删除并强制通过 `red_flush_of` 负数红冲保留完整财务审计链。
* **多租户 RBAC 与企业级安全底座**：
  * 21 个 **RBAC 隔离视图**在数据库层裁剪敏感字段与行级数据权限（车主、企业车队、场站运维、结算专员、平台管理员 5 类角色严格隔离）；
  * 实现 **PBKDF2-HMAC-SHA256（10 万次迭代）** 口令哈希、**HS256 JWT 库内实时账号冻结拦截（HTTP 403）**、原子 SQL 计数 5 次失败锁定 15 分钟防暴破（HTTP 423），以及 **Fernet (AES-128-CBC + HMAC) 密文 + SHA-256 盲索引 + 脱敏展示** 三列敏感数据存储；
  * 全局异常转译器统一将 MySQL 底层错误码（`1062` / `1451` / `1452` / `3819` / `1644`）映射为语义化 HTTP 状态码与业务提示。
* **高频遥测分区与可维护性**：
  * 遥测表 `pile_telemetry` 采用按月 **`RANGE COLUMNS`** 分区，支持分区裁剪查询与秒级 `DROP PARTITION` 归档，并配套 Binlog PITR 恢复方案。

---

## 核心业务域

| Module | Route Prefix | Core Capabilities |
| :--- | :--- | :--- |
| **Auth & Security** | `/api/auth` | 登录防暴破锁定、车主注册、RBAC 角色上下文、HS256 JWT 实时冻结核验 |
| **Station & Assets** | `/api/stations` | 运营商 → 场站 → 充电桩 → 充电枪三级资产建档、存储过程验收投运与心跳超时离线巡检、状态审计日志 |
| **Order & Billing** | `/api/orders` | 扫码高并发开单、分时电价规则、存储过程峰平谷计费、支付幂等防重与结算退款 |
| **Monitor & SLA** | `/api/monitor` | 分钟级遥测写入与分区查询、多级告警触发升级、维修工单派单/接单/修复 SLA 闭环 |
| **User, Fleet & Coupon** | `/api/users` | 车主与车辆隐私加密脱敏绑定、企业车队授信额度管理、优惠券发放与并发核销 |
| **Settlement & Invoice** | `/api/settle` | 运营商月度结算单自动汇总、差异对账核销、电子发票开具与红冲审计 |

---

## 实测性能与并发基准

> 测试环境：FastAPI + SQLAlchemy 2.0（`pool_size=10, max_overflow=20`）+ MySQL 9.7.1（InnoDB, `utf8mb4_unicode_ci`）。

### 1. 慢查询治理（MySQL `EXPLAIN ANALYZE` 实测）

| 核心业务查询场景 | 优化前（反模式基线） | 优化后（索引与查询重构） | 性能提升 |
| :--- | :---: | :---: | :---: |
| 4 表关联：活跃运营商营业场站总功率与直流快充枪统计 | `24.7–24.8 ms`（索引列函数包裹 + 3 标量相关子查询） | **`1.22–1.33 ms`**（等值谓词 + 派生表聚合下推 + 覆盖索引 `idx_pile_station_status`） | **18.6×** |
| 4–5 表关联：近 30 天各营业场站异常变更与未闭环待办统计 | `12.9 ms`（`DATE()` 致全表扫描 + 双 `LEFT JOIN`） | **`1.66 ms`**（SARGable 常量时间下界 + `UNION ALL` 命中复合索引范围扫描） | **7.8×** |

### 2. 高并发抢单防重与接口吞吐压测

| 压测场景 | 参数与接口 | 实测结果 | 结论 |
| :--- | :--- | :--- | :--- |
| **同枪并发抢单（50 并发）** | `POST /api/orders/start`，50 并发 × 5 轮（250 请求） | 每轮严格 1 单 `201`，49 次 `400` 拦截；**0 重复开单 / 0 死锁 / 0 HTTP 500** | 行锁 + 生成列唯一索引稳定生效 |
| **同枪并发抢单（100 并发）** | `POST /api/orders/start`，100 并发 × 5 轮（500 请求） | 5 轮均严格 1 单成功；**0 重复开单 / 0 死锁 / 0 HTTP 500** | 验证连接池（30 上限）在百并发瞬时峰值下的排队边界 |
| **鉴权稳态吞吐** | `GET /api/auth/me`，20 并发持续 8s（单进程 uvicorn） | **633 req · 0% 错误率 · 79.1 QPS**（P50 `225 ms` / P95 `421 ms`） | 含 JWT 验签与库内实时冻结查询 |
| **RBAC 视图分页吞吐** | `GET /api/stations/overview`，20 并发持续 8s | **552 req · 0% 错误率 · 69.0 QPS**（P50 `259 ms` / P95 `387 ms`） | 隔离视图分页查询稳定无报错 |

---

## Quick Start

### 1. 环境配置与数据库初始化

```powershell
Copy-Item .env.example .env
# 编辑 .env 填入本地 MySQL 连接串（DATABASE_URL）
```

按以下顺序在 MySQL 中导入 DDL、视图、存储过程/触发器与初始化数据（严禁调用 `Base.metadata.create_all()`）：

```text
sql/01_ddl.sql  →  sql/02_views.sql  →  sql/03_procs_triggers.sql  →  sql/04_seed.sql
```

### 2. 启动服务

```powershell
uv sync
.venv\Scripts\uvicorn.exe app.main:app --reload --port 8000
```

* Web 演示工作台：`http://127.0.0.1:8000/`
* OpenAPI / Swagger 文档：`http://127.0.0.1:8000/docs`
* 数据库健康检查：`GET http://127.0.0.1:8000/health/db`

### 3. 运行自动化验收测试（独立临时库，零污染开发库）

```powershell
.venv\Scripts\python.exe -m unittest discover -s tests -v
```
