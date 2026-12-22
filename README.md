# r1-archaeology

R1 考古固化仓库：把 R1 时代的关键源码碎片按原始目录语义保存，同时把每次考古产出（对比报告、策略分析等）沉淀到 `analysis/`。

## 第一次接手，先看这里

每次更新都回答一个问题：**读完这份记录，下一个人能少走哪一步弯路？** 在相关专题就地补充，保留旧判断被修正的理由。新证据出现时再重查已排除的路线。

| 你要解决的问题 | 已查到哪里，容易误判什么 | 下一步与判断标准 |
|---|---|---|
| [六个符号能否还原指令](analysis/r1_symbols_20261222.md) | CSV 只有单串。收藏者未预先约定含义。逐字查 Unicode 名称无法恢复原指令 | 先查消息 1137558 前后各十条及回复关系。找到明确长短对照才记录映射，只有相邻收藏就保持未知 |
| [网络桥是否转发请求](analysis/r1_proxy_20261222.md) | Setup-Penetration 只打印端口关系。成功文案不能证明流量通过 | 找实际转发调用和同一次请求的两端记录。缺少回执时只标源码能力 |
| [新模型能否唤醒旧项目](analysis/r1_continuity_20261222.md) | 孤儿恢复、依赖解锁都无法单独证明环境重评。先读下方 #7 检查点 | 从一个旧对象 ID 追到条件变化、重评决定、后继任务及执行回执。缺哪一环就从哪一环继续 |

### 写给下一位接手者

新增或修订记录时，按需交代以下内容。没有验证的部分写明未知。

- **起点与动机**　当时要解决什么问题，为什么选这条路，哪些约束后来变了。
- **证据与范围**　注明版本、文件、函数或消息编号，分清口述、设计、源码、调用、测试和实际运行。
- **走过的弯路**　记录尝试、结果、排除理由和适用范围。保留能推翻当前结论的条件。
- **接手动作**　给出最小可复查步骤、预期证据和停止条件。完成后更新原专题，注明本次判断改变了什么。

## 目录结构

```text
r1-archaeology/
├── src/                    # R1 源码（按原始语义组织）
│   ├── 01_KERNEL_MOUNT/
│   ├── 05_LINKS/
│   └── ...
├── analysis/               # 考古分析成果
│   ├── security_policy_report.md
│   ├── network_bridge_comparison.md
│   └── ...
└── README.md
```

## 当前已固化内容

- `src/05_LINKS/Network_Bridge.ps1`：R1 网络桥（打印端口对齐信息，按条件调用广播脚本）
- `src/01_KERNEL_MOUNT/security_policy.js`：R1 安全策略门禁（黑名单优先 → 宇宙对齐 → 可选白名单保护态）
- `analysis/security_policy_report.md`：对 `security_policy.js` 的考古分析报告
- `analysis/network_bridge_comparison.md`：R1 Bridge vs 当前矿场 zrok 公网桥对比报告

## 第2周（本周）新增

- `analysis/win_broadcast_analysis.md`：Broadcast-Presence 路线深挖，`win_broadcast.ps1` 溯源与架构重建
- `analysis/full_src_scan_report.md`：全源码目录扫描报告（含缺失目录推测）
- `analysis/worker_auth_migration_scheme.md`：R1 三层门禁 → zrok Cloudflare Worker 鉴权迁移方案

## R1 → R2 → ACE 研究索引（2026-12-22）

- [网络接入与代理](analysis/r1_proxy_20261222.md) · [符号与提示词压缩](analysis/r1_symbols_20261222.md)
- [创造者经验与 ACE 继承验收](analysis/r1_continuity_20261222.md) · [触发机制 E1–E25](https://github.com/zhangapple21-web/r1-archaeology/pull/7) · [角色与模型联通](https://github.com/zhangapple21-web/r1-archaeology/pull/8)

## 备注

仓库默认以"可复盘"为第一原则：每个 `analysis/` 文档都应能指回 `src/` 中的具体文件与符号，便于后续追溯与社区公开记录同步。