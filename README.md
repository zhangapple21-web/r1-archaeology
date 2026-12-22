# r1-archaeology

这里保存 R1 历史材料、设计取舍和可重复的验证方法。先读[考古章程](R1-Archaeology-Charter-v1.md)。如果你接手的是一个未完项目，请从[当初为什么这样做](analysis/r1_continuity_20261222.md)开始。

## 第一次接手，先看这里

**如果当初帮忙的 AI 今天离开，下一位接手者能凭这些记录做对什么？** 下面按问题导航。历史源码、后来推测、离线实验和生产运行证据分开判断。

| 你要解决的问题 | 已经查到哪里 | 下一步从哪里接手 |
|---|---|---|
| [新能力出现，旧工作该醒吗？](https://github.com/zhangapple21-web/r1-archaeology/blob/ce8d70c4fce7afad7703cfbbce9fbb858c31ff04/analysis/ace_condition_reassessment_20261222.md) | 已找到持续条件的诊断与告警，还有独立的阻塞重开路径。三层判定只做了离线示例 | [Q1–Q5 续查](https://github.com/zhangapple21-web/r1-archaeology/blob/ce8d70c4fce7afad7703cfbbce9fbb858c31ff04/analysis/r1_trigger_followup_20261222.md#source-review)分开追原任务与复核任务，先找能改变旧决定的有效证据 |
| [记录能否真的传下去？](analysis/r1_context_and_field_20261222.md) | 摘要可能漏掉最后的纠正。[Windows 文件索引](analysis/r1_context_and_field_20261222.md#windows-index)命中新词也可能返回旧内容 | 先确认召回了正确版本，再用 1213889 对照保持目标与接受新目标两项表现 |
| [经验有没有让下一次做得更好？](analysis/r1_capability_transfer_20261222.md) | 结论相反的两份样本都能留下有效引用 | 用附带的规则、反例和新任务换人盲评 |
| [六个符号能否还原指令？](analysis/r1_symbols_20261222.md) | 已核对相邻 21 条的倒序时间，仍缺符号定义 | 从 1137000 的实例和占位格式找长短对照。不要重复按 Unicode 名称猜含义 |
| [网络桥是否转发请求？](analysis/r1_proxy_20261222.md) | 打印端口关系、保存启动命令和直连测试均有线索 | 追同一请求的代理入口与执行结果 |
| [谁在叙事、记录和裁决？](https://github.com/zhangapple21-web/r1-archaeology/blob/60e56ec4bb9e8880123bb0e1c356f2a69b658001/analysis/r1_persona_and_model_evidence_20261222.md) | [Windows 的 narratorState](analysis/r1_proxy_20261222.md#windows-gateway)用于连接识别。神策注册和预置接受模拟分属不同代码片段 | 找注册表读取者，查实际冲突决定和记录写入者 |

## 证据索引

- [触发机制原始检查点 E1–E25](https://github.com/zhangapple21-web/r1-archaeology/blob/ce8d70c4fce7afad7703cfbbce9fbb858c31ff04/analysis/r1_trigger_checkpoint_20261222.txt) · [触发专题 PR #7](https://github.com/zhangapple21-web/r1-archaeology/pull/7) · [角色专题 PR #8](https://github.com/zhangapple21-web/r1-archaeology/pull/8)。跨分支证据用固定提交引用，合并状态见各 PR。
- [虚拟沙盒与行为推演](analysis/virtual_sandbox_simulator_lineage.md) · [符号统计公开副本](analysis/tg_special_symbols_public_20261222.csv)
- [网络桥原件](src/05_LINKS/Network_Bridge.ps1) · [早期比较](analysis/network_bridge_comparison.md) · [安全策略原件](src/01_KERNEL_MOUNT/security_policy.js) · [门禁分析](analysis/security_policy_report.md)

### 写给下一位接手者

新增或修订记录时，按需交代以下内容。没有验证的部分写明未知。

- **起点与动机**　当时要解决什么问题，为什么选这条路，哪些约束后来变了。
- **证据与范围**　注明版本、文件、函数或消息编号，分清口述、设计、源码、调用、测试和实际运行。
- **走过的弯路**　记录尝试、结果、排除理由和适用范围。保留能推翻当前结论的条件。
- **接手动作**　给出最小可复查步骤、预期证据和停止条件。完成后更新原专题，注明本次判断改变了什么。
- **继承效果**　指出旧经验改变了哪一步，并附独立验证。只找到引用时如实记录。可直接使用[交接问题表](analysis/r1_continuity_20261222.md)。

历史源码按目录语义保留在 `src/`，复核、设计和实验记录放在 `analysis/`。新材料能补已有专题就原位更新。私人素材只留脱敏定位，不能取得的原件标明证据边界。

## 早期考古报告

- `analysis/win_broadcast_analysis.md`：Broadcast-Presence 路线深挖，`win_broadcast.ps1` 溯源与架构重建
- `analysis/full_src_scan_report.md`：全源码目录扫描报告（含缺失目录推测）
- `analysis/worker_auth_migration_scheme.md`：R1 三层门禁 → zrok Cloudflare Worker 鉴权迁移方案

## 备注

仓库默认以"可复盘"为第一原则：每个 `analysis/` 文档都应能指回 `src/` 中的具体文件与符号，便于后续追溯与社区公开记录同步。