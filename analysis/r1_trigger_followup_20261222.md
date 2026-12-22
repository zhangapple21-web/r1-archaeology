# R1 触发机制考古 · ACE 后续核验登记

2026-12-22 · 研究记录 · 保留初查，追加[固定版本复核](#source-review) · 不派发生产任务

**核心问题**　当外部条件改变，系统能否找回过去未完成或已终止的对象，重新判断是否值得继续，并留下后续执行证据？

[原始检查点 E1–E25](r1_trigger_checkpoint_20261222.txt)保留了当次调查的范围、工具失败、证据编号与原结论。本文是独立导读和研究登记，不回写原件。原件来自研究者提供的文本，正文标识为《R1 触发机制考古检查点》。未随附原始 ZIP、完整日志或生产数据库。原文件采用 UTF-8、CRLF，共 24,775 字节。

- SHA-256 `c40b8f9023e812a6ccc1d1f60b618b61609c586d168fb7a0f2dd0aa8671796f0`
- [考古章程](../R1-Archaeology-Charter-v1.md) · [虚拟沙盒血缘笔记](virtual_sandbox_simulator_lineage.md)
- ACE 对照基线为 [ace_core@05b4de4](https://github.com/zhangapple21-web/ace_core/tree/05b4de434e01c3c90e3fe0d186167ae3b66c6294)。固定提交供复查，不能代表某台机器正在运行的版本。

## 如何读这份证据

| 标记 | 含义与本案示例 |
| --- | --- |
| FACT | 限定到直接看到的材料。E4 记录配置将环境变化列为输入。E19–E25 记载的是导出审计和当次取证边界。 |
| INFERENCE | 由若干事实推得。R1 的局部机制可以分别解释周期运行和单次重试，尚不足以推出跨时间的历史重评。 |
| HYPOTHESIS | 待证或可推翻。可能还有独立的条件跟踪或升级处理组件负责从事件找到旧任务。 |
| MYTH | 当前无证据支持的完整叙事。例如仅凭组件名称就宣称所有历史蓝图都会自动复活。 |

按对象分别记录 **源码存在、调用链接入、测试通过、真实运行收据**。接口声明不证明调用，测试文件不证明测试通过，测试通过也不证明生产运行。未知不作失败计。本次归档不执行程序，不新增测试结论。

## 原检查点导读

- **E1–E10** 涵盖周期循环、内存队列、配置与日志、候选落盘及缺失的消费者。重复的增量数字不能直接用作实际增长率。
- **E11–E18** 涵盖 USB 文件队列、Feed 与 Collector 局部重试、Reason DAG 计划、图内依赖排序和中央调度器。当前操作重试与跨期恢复分别记录。
- **E19–E25** 涵盖 TaskPool 的 claim、lease、fencing、孤儿恢复、Observation 到任务的来源指针及依赖恢复线索。E22 的 2,095 条任务快照只代表该次样本。E23 的 22 条条件仍真记录不等于 22 次漏派单。
- **原结论保留**　现有材料不足以证明从环境变化到历史对象重评、回队并再次执行的完整链路。

## 三种机制分别验收

| 机制 | 起因 | 追踪对象与证据 | 容易混淆之处 |
| --- | --- | --- | --- |
| 孤儿恢复 | 执行者失联或租约过期 | 原任务、失效租约、所有权回收、新认领 | 恢复执行权不说明重新判断了任务价值 |
| 依赖解锁 | 内部前置任务达到允许状态 | 阻塞类型、依赖 ID、依赖状态与解锁原因 | 空依赖列表无法证明外部条件已满足 |
| 环境重评 | 外部事实或可用能力变化 | 变化前后证据、旧对象、重评理由、继续等待或接续执行的结果 | 观察刷新、问题消退后复发均不能单独证明旧设想被重评 |

## 初查登记的五项问题

全部为研究问题，不预判缺陷，不要求实现。链接为查阅起点。若某条路径不存在，记录搜寻的版本与范围。

| 编号 | 问题 | 下一步与判据 |
| --- | --- | --- |
| Q1 | 谁产生并消费 `CONDITION_STILL_TRUE`？ | 从 E23 和[观察转换器](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L834-L852)入手，辨别审计标签与实际运行事件。追到消费者及具体动作，允许只刷新观察。 |
| Q2 | DiscoveryMode 是否找回并重评历史任务？ | 由 E21 的观察沿[守护循环](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ace_daemon.py#L2535-L2550)反查历史查询键和条件比较。区分新建、去重、重评。 |
| Q3 | `related_event_id` 是否实际写入、查询并被消费？ | 从 E22 和[任务结构](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/task.py)追踪同一个事件 ID 的写入、持久化、反查、消费者。若走其他关联键，另列证据。 |
| Q4 | TaskPool 能否重开旧任务，或幂等创建后继任务？ | 对照[重开入口](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/task.py#L1151-L1200)和[复发测试](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/test_observation_condition_lifecycle.py#L298-L340)。分别核对 blocked 与 archived、人工与自动调用、前后 ID 和重复事件是否重复派单。 |
| Q5 | 环境变化后 daemon 是否主动扫描历史对象并启动重评？ | 查找变化事件或轮询差分、历史对象查询、条件判定及调用方。排除仅有租约回收、依赖解锁或周期创建新任务的情形。 |

## 初查建议的追踪顺序

先做 Q1 与 Q4。选 E23 的一个旧任务，从同一观察窗口同时核对原任务、事件记录与后继任务。记录条件持续时是否仅刷新，恢复后复发是否创建新一轮，以及条件持续但解决能力改变时是否发生重评。最后一种情况最能区分能力解锁与普通复发。

若决定继续，收集同一条历史对象链的环境变化证据、旧对象 ID、重评依据、reopen 或 successor 关系、入队记录、再次 claim 与执行回执。若决定继续等待或维持终态，单独保存原因，不算执行成功或系统失败。缺哪个环节就停在该证据等级。

后续补证按日期另记，引用原编号和固定版本。只有经验证并单独决定继承的结构，才进入 ACE 实现评审。

<a id="source-review"></a>

## 2026-12-22 续查 · ACE 05b4de4

**先读结论**　旧任务已归档，原问题依然存在，告警可以被观察和复核。另有专门针对阻塞任务的重开逻辑。两条线要用同一个旧对象和后续执行回执才能连起来。见[三层重评提案与离线反例](ace_condition_reassessment_20261222.md)。

以下为固定提交的源码与随库快照复核。未运行守护进程、历史测试或真实任务。保留 E1–E25 原件。

### Q1 · 已定位诊断方和一个消费方

- **[FACT]** [诊断器](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ops/diagnose_semantic_incidents.py#L146-L175)检查实际条件后赋值 `CONDITION_STILL_TRUE`，终态另存为 `task_terminal`。[观察脚本](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ops/incident_reachability_watch.py#L145-L199)在有 observer 时可记录高优先级 `structural_gap`。描述文字写着终态，诊断分支本身只检查条件，必须另查任务状态。
- **[FACT]** [文件头](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ops/incident_reachability_watch.py#L17-L20)记下早期没有匹配规则的情况。本版[转换器](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L415-L432)已有 `structural_gap_review`。对同一持续问题，[已关闭的承载任务](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L1129-L1144)可以消费重复观察，跳过新建。查[签名条件](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L867-L894)，不能把这条规则用于所有离散事故。
- **待核**　原问题任务和缺口复核任务可能有不同 ID。先从观察的 `system_state.task_id` 找原件，再以 `obs_id` 查新任务的 [source_obs_id 或准入证据](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L1167-L1215)，或追到承载旧观察的 `carrying_task_id`。新增复核任务不证明原任务被重开。

### Q2 · 重新发现候选与查询历史的两种用途

**[FACT]** [daemon](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ace_daemon.py#L577-L594)在这个版本接入特定领域的证据修订提供者。[discover_daily](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/model_work_discovery.py#L85-L119)允许同日证据版本变化后重新发现。[DiscoveryMode](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/discovery.py#L75-L84)查近期观察与任务指纹，[跳过重复并记录新候选](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/discovery.py#L146-L176)。[record_admission](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/model_work_discovery.py#L163-L196)也会按观察 ID 找旧任务，恢复报告统计。没有在上述分支看到按旧任务阻塞原因重算解决可能性。

### Q3 · 记忆字段有读写，任务回队关系待核

**[FACT]** [MemoryIndex](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/memory_index.py#L93-L143)可写入 `related_event_id`，[检索适配器](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/hindsight_memory_adapter.py#L219-L226)可据此加分，[迁移入口](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/memory_kernel.py#L575-L590)可用它作为 claim_key。三处是独立代码点。仍需一条非空 ID 从实际生产方到检索再到行动的记录，不能把 E22 任务样本中的空值外推到记忆层。

### Q4 · 重开仅适用于 blocked，另查有无后继

**[FACT]** [状态转换表](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/task.py#L73-L81)不允许 archived 直接转 pending。[reopen_task](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/task.py#L1151-L1192)要求非空理由和 blocked 状态，新增证据为可选项。[仲裁器](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/autonomous_adjudication.py#L837-L863)有重开调用。[复发测试](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/test_observation_condition_lifecycle.py#L298-L337)表达恢复后再发应使用不同任务 ID 的预期。未据此认定测试通过，也未证明持续未解决时自动产生幂等后继。

### Q5 · 已定位三个入口，尚缺同一条实际调用轨迹

1. [watch_tick](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ops/watch_tick.py#L96-L103)列了独立检查脚本。它与 daemon 主循环分开取证。
2. [主循环](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ace_daemon.py#L2518-L2544)协调候选发现、观察转换和依赖解锁。
3. [仲裁周期](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/autonomous_adjudication.py#L958-L1016)能按阻塞原因含“外部新证据”筛选 blocked 任务。存在入口不说明 daemon 定时调用，更不能外推到 archived。

**接手点**　用 [10 月 16 日的两条随库样本](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/08_GOVERNANCE/structural_integrity/incident_reachability_snapshot.json#L1-L46)追查缺口复核的去向。看到源状态失效、同一任务的后续裁决或明确的后继关系，才更新相应结论。新方案的合成断言不能充当这些历史记录。
