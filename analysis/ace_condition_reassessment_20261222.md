# 条件还在，今天值得再做吗？

2026-12-22 · **设计提案，限离线评审** · [证据与 Q1–Q5](r1_trigger_followup_20261222.md) · [E23 原始检查点](r1_trigger_checkpoint_20261222.txt)

**决定**　保留 `CONDITION_STILL_TRUE` 的诊断含义。另做三层判断，只输出建议及依据。先用只读回放验证。没有给 ACE 增加服务、调度器或写入权限。

## 当时为什么提出这件事

项目发起人希望早年做不到的事，等能力成熟时还能被找回来。代价是，若每次“问题还在”都重做一遍，旧问题会挤掉新工作。反过来，按旧任务 ID 永久去重，又可能错过一次真实的突破。

**[FACT]** [2026-10-16 快照](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/08_GOVERNANCE/structural_integrity/incident_reachability_snapshot.json#L1-L46)中，任务 `RQ-20260928-002` 已归档，`pending_scan=7847` 仍超过 500。另一项 `RQ-20261009-007` 的扫描状态为 `never`。快照能证明当时的记录，不能证明今天需要重做。E23 的 7891 是另一份材料里的值，两数不能直接推导趋势。

**[INFERENCE]** 假如昨天的障碍是没有可用的索引器，今天多出一条“积压仍高”的报告，先继续观察。如果新索引器刚通过同类材料的离线试验，才有了具体的重评理由。索引器是举例，旧任务的真实受阻原因仍需查原件。

## 三层判断

| 层次 | 判据 | 没有通过时 |
|---|---|---|
| 1. 环境活性 | 从授权来源核对同一对象、同一轮事件、规则版本、源数据修订号和观察顺序。分别问“问题还在吗”“原来的障碍改变了吗” | 不可读、缺字段、对不上对象或新旧冲突，记为未知。负面结果也必须通过时效核验才能认定恢复 |
| 2. 分级有效期 | 对现况和能力证明各自核时。必须同时新鲜，且能力变化与原阻塞原因直接有关 | 过期只请求重新取证。新鲜但无实质改变，继续等待。确认恢复只结束本轮观察，保留旧记录 |
| 3. 唤醒隔离 | 复核当前意愿、权限、代价、占用情况、任务状态和同轮重复建议。按原有准入机制复核候选 | 撤销、权限不清、超预算、已有接手者或重复事件均不新派单。隔离阶段只留记录 |

**接入位置**　建议在诊断输出旁做只读比较，保留原告警和已有去重。输入还要覆盖明确恢复、来源失效和能力变更事件。只订阅“仍为真”会漏掉恢复和撤销。模型改名、版本号改变、重复心跳、同一消息被再次收藏均不足以证明有新能力。

### 三个时间不要混用

- `last_observed_at` 表示又观察到这件事。[同签名分支](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L834-L850)会[刷新记录时间](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/observation_to_task.py#L564-L576)。读旧缓存不能延期。
- `verified_at` 是来源快照最后被有效核验的时间。保存 UTC、来源修订与核验依据。缺时区且无法还原、时钟倒退、时间在未来均请求复核。同一来源按可靠顺序排除迟到事件。
- `next_check_at` 只控制复查频率。反复无变化可按同档间隔逐次翻倍至上限。有新的、相关的能力回执可提前核验。告警、撤销和明确恢复不等冷却结束。

**[HYPOTHESIS] 回放参数**　快变资源可用性 5 分钟、一般积压状态 30 分钟、稳定的离线能力测评 24 小时。年龄达到 TTL 即失效。不同档分别判定，任一必要证明到期就补查相应来源。实际值须按采样周期、误唤醒成本和错失机会校准。权限撤销、版本替换即时生效。长期蓝图、原始证据和失败经验不随 TTL 删除。

现有 [watch 的三天阈值](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ops/incident_reachability_watch.py#L145-L168)用于缺失观察的提示。沿用它过滤仍然存在的故障，会让持续刷新时间的故障丢失告警。

### 允许提出的建议

| 当前状态 | 处理 |
|---|---|
| 已撤销、关联不清、rejected、graveyard | HOLD，保留理由 |
| pending、active、review、approved 或已有同轮处理者 | TRACK，沿用原处理关系 |
| blocked，确实等待外部新证据 | 仅在障碍改变、证据新鲜且获准后提议 REOPEN_CANDIDATE。内部依赖解锁、租约回收各走原路径 |
| archived | 保持原件封存。符合条件时提议 SUCCESSOR_CANDIDATE，显式指回原任务。未经验证不能假设系统已有幂等后继实现 |

**隔离与去重**　建议键采用用户或工作区、原对象 ID、事件轮次、阻塞原因和有效变化的语义版本。同一证据的重采时间、轮询序号、模型展示名不进入键。连续高于阈值属于同一轮，明确恢复后再发生按新一轮处理。不同用户不互相去重。

评审记录至少保留旧任务、事件与证据引用、核验时间、规则版本、过期项、前后变化、准入理由、建议键、决定和下次核验条件。生产评审另需验证跨进程原子去重、崩溃后重放、执行前再查授权与任务状态、与现有仲裁互斥。未知或写入失败时不派单。保留原告警，撤回试验时直接停用旁路。

## 可重复的小实验

**[FACT · 本次离线]** Python 3.12 下，以下 20 个合成单例断言通过。复制代码即可复算，无文件、网络、真实任务或模型依赖。它只核对设计表内的分支。布尔输入由人工标注，未实现真实采集、权限判定或并发去重。这里的决定名都是提案用语。

<details>
<summary>展开查看单次判定和反例</summary>

```python
# 仅演示单次判定。age 单位为分钟，只代表同档证据中最旧一份的年龄，
# 混合档位应逐份校验。输入用离线标注，绝不执行任务。
def assess(*, state, live, age, tier, delta, allowed, linked, ordered,
           blocked_for=None, busy=False, seen=False):
    if allowed is not True or linked is not True or state in {"rejected", "graveyard"}:
        return "HOLD"
    if ordered is not True or type(live) is not bool:
        return "UNKNOWN"
    ttl = {"fast": 5, "normal": 30, "slow": 1440}.get(tier)
    if ttl is None or type(age) not in (int, float) or not 0 <= age < ttl:
        return "RECHECK"
    if not live:
        return "RESOLVED"
    if busy or state in {"pending", "active", "review", "approved"}:
        return "TRACK"
    if state not in {"blocked", "archived"}:
        return "HOLD"
    if delta is not True:
        return "WAIT"
    if seen:
        return "DUPLICATE"
    if state == "blocked":
        return "REOPEN_CANDIDATE" if blocked_for == "external_evidence" else "HOLD"
    return "SUCCESSOR_CANDIDATE"

# A 为合成的已归档样本。delta 只在独立复测表明相关障碍已改变时为真。
A = dict(state="archived", live=True, age=2, tier="normal", delta=False,
         allowed=True, linked=True, ordered=True)
B = dict(A, delta=True)
cases = [
    (A, "WAIT"),
    (dict(A, live=None), "UNKNOWN"),
    (dict(A, live=False, ordered=False), "UNKNOWN"),
    (dict(A, live=False), "RESOLVED"),
    (dict(A, live=False, age=30), "RECHECK"),
    (dict(B, age=-1), "RECHECK"),
    (dict(B, tier="fast", age=5), "RECHECK"),
    (dict(B, tier="normal", age=30), "RECHECK"),
    (dict(B, tier="slow", age=1440), "RECHECK"),
    (dict(B, tier="slow", age=1439), "SUCCESSOR_CANDIDATE"),
    (dict(B, allowed=False), "HOLD"),
    (dict(B, linked=False), "HOLD"),
    (dict(B, state="graveyard"), "HOLD"),
    (dict(B, state="rejected"), "HOLD"),
    (dict(B, state="active"), "TRACK"),
    (dict(B, busy=True), "TRACK"),
    (dict(B, state="blocked", blocked_for="dependency"), "HOLD"),
    (dict(B, state="blocked", blocked_for="external_evidence"), "REOPEN_CANDIDATE"),
    (B, "SUCCESSOR_CANDIDATE"),
    (dict(B, seen=True), "DUPLICATE"),
]
for i, (sample, expected) in enumerate(cases, 1):
    assert assess(**sample) == expected, i
print(len(cases), "checks passed")
```

</details>

## 下一位接手者从这里开始

1. 先取上述两项任务在同一观察窗口内的脱敏源记录、阻塞或结案理由、观察 ID 和独立复核时间。缺失项标未知，禁止用“现在重看了一遍”补时间。
2. 同一材料分两组回放。基线为现有观察、去重、仲裁结果。另一组只增加建议。分别放入“问题持续但无新能力”“有新能力但证明已过期”“旧问题仍在且新办法已验证”“任务已撤销”和“明确恢复后复发”。
3. 由独立复核者预先标出应当重评的对象。比较误唤醒、漏掉的有效机会、复查成本、等待时间和告警丢失。不能用少派单一项评价。重复或越权建议、告警被吞、回放顺序改变结果却无法解释时停止晋升。
4. 若原有仲裁已经覆盖同一对象且结果等价，保留对照材料并收敛重复方案。只有真实收益可复查、并发与撤销试验通过，才另提实现评审。候选、准入、入队、认领、完成和后续复用逐项留证。
