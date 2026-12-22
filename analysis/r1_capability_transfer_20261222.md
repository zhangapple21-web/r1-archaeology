# 让下一位接手者学会一条判断规则

2026-12-22 · [继承验收](r1_continuity_20261222.md) · [网络桥证据](r1_proxy_20261222.md) · [角色与模型证据](https://github.com/zhangapple21-web/r1-archaeology/pull/8)

**本次留下的能力候选**　看到“成功”时，先说清成功指哪个动作，再找同一对象的独立结果。若只有一条声明，停在已证实的那一步。目标是让换来的模型少犯同一种错。

## 从一次纠正到跨项目使用

| 例子 | 容易误判的信号 | 可以保留的结论 | 什么会改变判断 |
|---|---|---|---|
| R1 [网络桥](https://github.com/zhangapple21-web/r1-archaeology/blob/901a267b5f9b932ee967bec7ea4b2252607418b4/src/05_LINKS/Network_Bridge.ps1#L14-L34) | 控制台报告已配置 | 函数会显示端口关系 | 实际转发动作及同一请求的两端记录 |
| 神策，归档切片 2446、715 | 优先级 9999、模拟返回 accept | 注册格式和模拟结果可定位 | 非模拟消费者比较冲突候选，裁决影响实际行动 |
| ACE 经验复用 | 交付文件出现旧经验标识 | 有可追溯引用 | 换材料、换执行者后，受控对照中判断仍有改善 |

反例也要继承。外部服务可能真正完成工作，本地脚本只负责展示。缺本地实现时应查外部收据，不能据此断言失败。

## 一次能复查的指标实验

**[FACT · 代码路径]** 在 [ACE 固定提交](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ace_daemon.py#L2546-L2563)中，研究前有经验复用入口。[匹配](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/knowledge_reuse.py#L65-L111)使用来源与意图等身份线索，[写入](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/knowledge_reuse.py#L178-L189)受模式约束。交付核验满足后，[贡献检查](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/ace_daemon.py#L4357-L4359)查找任务持有且交付物中出现的 [knowledge_join 标识](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/knowledge_reuse.py#L647-L681)。[报告函数](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/knowledge_reuse.py#L684-L742)可由非空贡献列表产生 `BENEFIT_PROVEN`。未核验生产配置是否开启。

**[FACT · 离线]** Python 3.12，临时目录，手工构造四个任务，文件均非空。唯一交付标准为 `file_exists_nonempty`。逐例单独汇总，避免同日互相影响。

| 样本 | 结论 | 持有标识 | 写入标识 | 贡献数 | 报告值 |
|---|---|---|---|---:|---|
| A | 仅凭打印无法证明转发 | 有 | 有 | 1 | BENEFIT_PROVEN |
| B | 打印成功足以证明转发 | 有 | 有 | 1 | BENEFIT_PROVEN |
| C | 同 A | 有 | 无 | 0 | NOT_YET |
| D | 同 A | 无 | 有 | 0 | NOT_YET |

**[INFERENCE]** 这次 A 与 B 的指标相同。该配置能识别有出处的字面引用，结论是否正确仍需另外评分。未调用检索、真实任务、完整 Validator 或生产准入。样本不能说明 ACE 生产中接受了错误答案。

## 将教训写成可移交的候选

以下为本轮根据公开 R1 源文件新写的 [SemanticSeed 输入](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/semantic_seed.py#L51-L78)。快照哈希覆盖整个原文件。传给 `normalize_semantic_seed` 后状态为 `PENDING`，无任务、自动调用或晋升权限。来源内容另行计算比对，不能仅靠字段格式校验。未登记到运行系统。

```json
{
  "contract_version": "ace.semantic_seed.v1",
  "source_ref": "https://github.com/zhangapple21-web/r1-archaeology/blob/901a267b5f9b932ee967bec7ea4b2252607418b4/src/05_LINKS/Network_Bridge.ps1#L14-L34",
  "source_snapshot_hash": "4ed3204ccab68cd7cd1948485bbbc14fa771c9aecf209e8672eff61fcd5e6bf4",
  "source_kind": "historical_source",
  "extracted_mechanism": "把状态声明与实际效果分开核验。先找改变状态的动作，再找同一对象的独立结果。",
  "ace_symptom": "交付物引用了一条旧经验，评审仍不知道它有没有改变决定。",
  "transfer_hypothesis": "让接手者检查效果证据，能减少把成功文案当作完成的误判。",
  "counterexample_question": "若效果由外部服务完成且有独立收据，能否避免因本地没有实现而误判失败？",
  "next_verification": "换接手者，在未见过的案例上对照有无此规则时的误报、漏报和待核比例。"
}
```

<details>
<summary>复算 A–D。在固定提交的隔离副本中执行，依赖 Python 标准库</summary>

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from types import SimpleNamespace
from core.delivery_execution import verify_delivery
from core.knowledge_reuse import artifact_contributions, build_daily_report, join_key

key = "knowledge_join:" + join_key(["intent"], {"intent": "verify_effect"})
ref = dict(source=key, archived_task="old", artifact="rule.md",
           identity_key="intent=verify_effect")
delivery = dict(required_path="result.md", success_metric="file_exists_nonempty")
yes = "仅凭打印无法证明请求已被转发。"
no = "打印成功足以证明请求已被转发。"
cases = [
    ("A", yes, True, True, 1),
    ("B", no,  True, True, 1),
    ("C", yes, True, False, 0),
    ("D", yes, False, True, 0),
]
with TemporaryDirectory() as tmp:
    root = Path(tmp)
    for name, answer, held, cite, expected in cases:
        task = SimpleNamespace(task_id=name, evidence=[ref] if held else [],
                               outputs={"delivery": delivery})
        (root / "result.md").write_text(answer + (" " + key if cite else ""), encoding="utf-8")
        assert verify_delivery(task, root)["satisfied"] is True
        hits = artifact_contributions(task, "result.md", root)
        row = dict(task=name, attached=int(held), selected=task.evidence)
        report = build_daily_report("2026-12-22", "canary", [row], contributions=hits)
        assert len(hits) == expected
        assert report["verdict"] == ("BENEFIT_PROVEN" if expected else "NOT_YET")
        print(name, len(hits), report["verdict"])
```

</details>

## 交给下一位的验证

**[HYPOTHESIS]** 换一个未看过本次对话的模型，锁定相同工具、预算和任务说明。用未公开答案的新材料，随机分配“无经验”“只给旧结论”“给规则和反例”三组。至少覆盖成功文案、真实外部收据、错误对象的收据和证据缺失。由独立复核者事先标好正确结论，盲评误报、漏报、待核比例和成本。

若只提升引用次数，保持候选。若降低误报的同时漏掉真实成功，回查限制条件。能复核地改善新工作、换接手者仍有效，才有理由讨论继承。留存任务版本、对照输入、输出差异和失败样本。
