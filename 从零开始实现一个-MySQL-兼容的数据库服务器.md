
<div align="center">

![](https://github.com/zhukovaskychina/xmysql-server/blob/main/xmysql-logo.png)

**从零开始实现一个 MySQL 兼容的数据库服务器**

[![Go Version](https://img.shields.io/badge/Go-1.19+-blue.svg)](https://golang.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://github.com/your-repo/xmysql-server-engine)

</div>

## 系列介绍

本系列教程将带你从零开始，用 Go 语言实现一个 MySQL 兼容的数据库服务器。通过 30+ 篇深度技术文章，你将学会数据库系统的核心原理和实现技巧，掌握从网络协议到存储引擎的完整技术栈。

## 学习目标

- **深度理解** 数据库系统的内部工作原理
- **掌握核心技术** 存储引擎、查询优化、事务处理、并发控制
- **提升工程能力** 大型系统设计、性能优化、故障排查
- **拓展技术视野** 分布式数据库、云原生架构、新兴技术趋势

## 系列目录

### 导读与整体设计

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [01](https://github.com/zhukovaskychina/xmysql-server/wiki/%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0-MySQL-%E2%80%90-%E7%AC%AC-01-%E7%AF%87%EF%BC%9A%E5%86%99%E5%9C%A8%E5%89%8D%E9%9D%A2%EF%BC%9A%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E8%87%AA%E5%B7%B1%E5%AE%9E%E7%8E%B0%E4%B8%80%E4%B8%AA-MySQL) | 写在前面：为什么要自己实现一个 MySQL | 已完成 | 项目动机、技术价值、学习路径 |
| [02](https://github.com/zhukovaskychina/xmysql-server/wiki/%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0-MySQL-%E2%80%90-%E7%AC%AC-02-%E7%AF%87%EF%BC%9AMySQL-%E6%9E%B6%E6%9E%84%E5%85%A8%E6%99%AF%E5%9B%BE%E4%B8%8E%E5%88%86%E5%B1%82%E8%AE%BE%E8%AE%A1) | MySQL 架构全景图与分层设计 | 已完成 | 整体架构、模块划分、数据流向 |
| [03](https://github.com/zhukovaskychina/xmysql-server/wiki/%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0-MySQL-%E2%80%90-%E7%AC%AC-03-%E7%AF%87%EF%BC%9A%E5%BC%80%E5%8F%91%E8%AF%AD%E8%A8%80%E9%80%89%E6%8B%A9%E4%B8%8E%E5%9F%BA%E7%A1%80%E5%B7%A5%E5%85%B7%E9%93%BE) | 开发语言选择与基础工具链 | 已完成 | Go/C++/Rust 对比、工具链选择 |
| [04](./04-data-flow.md) | 数据流向：从客户端请求到存储层的全链路解读 | 已完成 | 请求处理流程、模块交互 |

### 网络协议层

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [05](./05-protocol-basics.md) | MySQL 协议基础：握手、认证、包格式 | 已完成 | 协议规范、包结构、状态机 |
| [06](./06-handshake-auth.md) | 实现握手协议与身份认证 | 已完成 | 握手流程、密码验证、安全机制 |
| [07](./07-command-handling.md) | COM_QUERY、COM_PING 等命令处理 | 已完成 | 命令分发、结果集返回 |
| [08](./08-connection-management.md) | 连接池、会话状态管理、SSL/TLS 安全连接 | 进行中 | 连接复用、状态维护、加密传输 |

### 存储引擎层

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [09](./09-storage-structure.md) | 存储层结构设计：表空间、段、区、页 | 已完成 | 物理存储结构、空间管理 |
| [10](./10-page-management.md) | 页面管理与文件布局 | 已完成 | 页面类型、文件组织、缓存策略 |
| [11](./11-btree-index.md) | B+ 树索引实现：聚簇索引 + 二级索引 | 进行中 | 索引结构、插入删除、分裂合并 |
| [12](./12-buffer-pool.md) | 缓冲池设计：LRU、预读、脏页管理 | 进行中 | 内存管理、缓存算法、刷盘策略 |
| [13](./13-redo-undo-log.md) | Redo / Undo 日志设计与崩溃恢复 | 计划中 | 日志格式、恢复算法、检查点 |
| [14](./14-mvcc-transaction.md) | MVCC 与事务一致性：四种隔离级别 | 计划中 | 多版本控制、读写分离、一致性 |
| [15](./15-lock-deadlock.md) | 锁管理与死锁检测机制 | 计划中 | 锁类型、锁升级、死锁算法 |

### SQL 处理层

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [16](./16-sql-parser.md) | SQL 解析器设计：从语法到 AST | 已完成 | 词法分析、语法分析、AST 构建 |
| [17](./17-query-dispatch.md) | 查询分发与引擎选择 | 已完成 | 语句路由、引擎接口、执行计划 |
| [18](./18-query-optimizer.md) | 查询优化器：基于代价的优化策略 | 进行中 | 统计信息、代价模型、优化规则 |
| [19](./19-query-executor.md) | 查询执行器：火山模型与迭代器模式 | 进行中 | 执行模型、算子实现、并行执行 |
| [20](./20-concurrent-query.md) | 多线程并发查询调度 | 计划中 | 线程池、任务调度、资源管理 |

### 运维与管理功能

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [21](./21-config-system.md) | 配置系统与参数管理 | 已完成 | 配置加载、动态调整、参数验证 |
| [22](./22-monitoring.md) | 性能监控与指标暴露 | 进行中 | 指标收集、监控接口、性能分析 |
| [23](./23-logging.md) | 日志系统：慢查询日志、错误日志 | 已完成 | 日志分类、格式化、轮转策略 |
| [24](./24-backup-recovery.md) | 备份与恢复方案设计 | 计划中 | 备份策略、增量备份、恢复流程 |

### 高级特性与扩展

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [25](./25-distributed-transaction.md) | 实现分布式事务与两阶段提交 | 计划中 | 2PC 协议、分布式一致性 |
| [26](./26-adaptive-hash-index.md) | 自适应哈希索引设计 | 计划中 | 哈希索引、自适应算法、性能优化 |
| [27](./27-insert-buffer.md) | Insert Buffer 与二级索引优化 | 计划中 | 插入缓冲、批量写入、索引维护 |
| [28](./28-advanced-index.md) | 支持 JSON、全文索引、空间索引 | 计划中 | 特殊索引类型、搜索算法 |
| [29](./29-stored-procedures.md) | 存储过程、触发器、视图的内部机制 | 计划中 | 程序化 SQL、事件驱动、虚拟表 |
| [30](./30-partitioning.md) | 表分区与分布式表设计 | 计划中 | 分区策略、分布式架构、数据分片 |

### 总结与工程实践

| 篇章 | 标题 | 状态 | 核心内容 |
|------|------|------|----------|
| [31](./31-performance-optimization.md) | 高性能数据库实现的关键难点 | 计划中 | 性能瓶颈、优化技巧、最佳实践 |
| [32](./32-testing-benchmarking.md) | 构建测试用例、性能基准与压测工具 | 进行中 | 测试策略、基准测试、压力测试 |
| [33](./33-database-comparison.md) | 开源数据库对比与实现差异 | 计划中 | MySQL/TiDB/Postgres 对比分析 |
| [34](./34-project-summary.md) | XMySQL Server 实践总结与演进路线图 | 进行中 | 项目回顾、经验总结、未来规划 |

---

**总计**: 34 篇深度技术文章，涵盖数据库系统的方方面面

**预计学习时间**: 3-6 个月（根据个人基础和投入时间）

**难度等级**: 中高级（需要一定的系统编程和数据结构基础）

## 完成状态说明

- 已完成 - 文档已编写完成，代码已实现
- 进行中 - 文档编写中，代码部分实现
- 计划中 - 已规划，待开发实现

## 如何使用本系列

### 阅读建议

1. **按顺序阅读** - 前面的章节为后续内容奠定基础
2. **理论结合实践** - 每章都有对应的代码实现，建议边学边练
3. **深入思考** - 每章末尾的思考题有助于加深理解
4. **参与讨论** - 欢迎在 Issues 中提问和讨论

### 实践环境

**开发环境要求**:
- Go 1.19+
- MySQL 8.0+ (用于对比测试)
- Linux/macOS/Windows

**推荐工具**:
- IDE: GoLand / VS Code
- 数据库客户端: MySQL Workbench / DBeaver
- 性能分析: pprof / Grafana
- 版本控制: Git

**项目结构**:
```
xmysql-server-engine/
├── cmd/                 # 命令行工具和测试程序
├── server/             # 服务器核心代码
│   ├── net/           # 网络协议层
│   ├── protocol/      # MySQL 协议实现
│   ├── innodb/        # InnoDB 存储引擎
│   └── dispatcher/    # 查询分发器
├── wiki/              # 系列教程文档
└── docs/              # API 文档和设计文档
```

## 贡献指南

我们欢迎各种形式的贡献：

- **文档改进** - 修正错误、补充内容、优化表达
- **代码优化** - 性能优化、Bug 修复、功能增强
- **测试用例** - 添加测试用例、提高代码覆盖率
- **问题反馈** - 报告 Bug、提出改进建议

## 许可证

本项目采用 MIT 许可证，详见 [LICENSE](../LICENSE) 文件。

---

<div align="center">

**开始你的数据库实现之旅吧！**

[开始阅读第一篇：项目介绍和动机 →](./01-introduction.md)

</div> 