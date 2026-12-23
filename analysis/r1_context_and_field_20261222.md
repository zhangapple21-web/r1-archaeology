# R1 上下文检索与 1213889 数值回放

2026-12-22 · [交接与能力验收](r1_continuity_20261222.md) · [符号时间线](r1_symbols_20261222.md)

**接手结论**　R1 归档里有按章节找回工作记录的代码，也有检索词条和本地语料的代码。Windows 备份里还找到文件正文索引和查询入口。1213889 演示另一件事，即怎样把偏离的数值状态拉向一份固定的初值。要接续一项长期工作，先核对取回的记录是否仍然有效，再研究如何维持方向。过时的目标不应因为被设成锚点就一直生效。

## 证据 A · 能取回哪些内容？

来源为 R1_Ω_FINAL 的 `core_data/slices` 零基下标，以及本次收到的交流文本。原始私人文件不入库。

| 位置 | 看到的实现或线索 | 还需要什么 |
|---|---|---|
| 631–655，context_manager.py | [FACT] 解析 Markdown 二级标题，按名称取出章节，追加工作，写回文件。摘要从每节开头取最多五行 | 2212–2216 展示示例调用。运行时使用摘要还是完整章节，需查请求构造方 |
| 788–790，knowledge_base.py | [FACT] 键和值做关键词匹配，返回来源和质量分，排序取前 50 | 查具体调用、命中内容和下游使用 |
| 3391–3406、3466–3485，local_search_engine.py | [FACT] 同名类有两段定义。前段构建关键词索引，两段可见搜索均遍历句子缓存 | 查实际加载版本和调用顺序。不能由“建过索引”推断查询使用了它 |
| 1192055 | [FACT · 转述] 交流文本第 2536、2795、3119 行提到六层路由、上下文整合、记忆检索、本地搜索调度和经验仓 | 缺这条消息的完整原件与对应调用链。三个设计名暂不能直接绑定给上述类 |
| ACE [MemoryIndex](https://github.com/zhangapple21-web/ace_core/blob/05b4de434e01c3c90e3fe0d186167ae3b66c6294/core/memory_index.py#L92-L199) | [FACT · 静态] 有写入和按类型、分类、标签、概念及标题或摘要关键词筛选的路径 | 保留来源 ID，查真实检索、注入和后续决策。尚未证明直接继承 |

**[FACT · 隔离复核]** 只取 631–655 的类体，显式传入临时文件，跳过全局实例和真实目录。用 6 行虚构工作记录，调用 `update_latest_work` 追加第 7 行纠正，再新建实例。完整章节能取回第 7 行，摘要只显示第 1–5 行。构造时间还会刷新显示的更新时间。接手者只读摘要，可能看着新的时间戳继续执行旧决定。建议把当前决定、最近纠正、撤销与原始证据分别保留。

**[FACT · 局部复核]** 另将 3401 的正则单独交给 Python 3.12 标准库 `re`，得 `bad escape \\p at position 1`。3484 使用了另一种字符范围。结论只适用于前一段表达式。没有执行整套旧搜索引擎。

**[HYPOTHESIS]** “179 个标签”来自使用者回忆。每窗全量加载、六符号索引标签和跨窗口自动复原均缺实证。实验建议用合成资料做交叉对照，分别提供短串、检索记录、两者或都不提供。用只有记录中才有的细节和一条后来撤销的决定计分，区分语气相似和取回有效事实。

<a id="windows-index"></a>

### Windows 备份补证 · 搜到新词，能否读到新决定？

**[FACT · 源码和调用]** [网关入口](https://github.com/xiaoyao520921-ui/R1/blob/0c412b4d1ccb23ecc1d53333214f4f4fa9de9f53/02_EXECUTOR/R1_Gateway.js#L5-L53)创建文件索引器，初次构建完成后订阅文件变化。[搜索处理函数](https://github.com/xiaoyao520921-ui/R1/blob/0c412b4d1ccb23ecc1d53333214f4f4fa9de9f53/02_EXECUTOR/R1_Gateway.js#L123-L152)调用 `indexer.search(q)`，也支持重建。[FileIO_Channel.js](https://github.com/xiaoyao520921-ui/R1/blob/0c412b4d1ccb23ecc1d53333214f4f4fa9de9f53/02_EXECUTOR/FileIO_Channel.js#L7-L62)按目录、扩展名及大小筛选文件，用 Lunr 索引正文，按文件路径定位并返回最多 160 个 JavaScript 字符串码元的摘要。这里有从请求处理函数到正文搜索的具体代码。没有看到将这份返回值自动注入模型的证据。

**[FACT · 隔离复验]** Node.js 24.24.0，使用上面固定提交的索引器原文件和[锁定版本](https://github.com/xiaoyao520921-ui/R1/blob/0c412b4d1ccb23ecc1d53333214f4f4fa9de9f53/package-lock.json#L677-L678)的 Lunr 2.3.9。以虚拟文件代替磁盘，模拟文件枚举和变更通知。没有启动网关、读取真实用户目录或连接外部模型。

| 步骤 | 查找 | 返回的摘要 |
|---|---|---|
| 初次构建，`probe.md` 内容为 `alpha keep` | `alpha` 命中，`bravo` 无命中 | `alpha keep` |
| 原路径内容改为 `bravo cancel`，触发一次 change 回调 | `bravo` 命中 | **`alpha keep`，仍为旧版** |
| 仅含新内容时再次调用 build | `bravo` 命中，`alpha` 无命中 | `bravo cancel` |

[变更监听](https://github.com/xiaoyao520921-ui/R1/blob/0c412b4d1ccb23ecc1d53333214f4f4fa9de9f53/02_EXECUTOR/FileIO_Channel.js#L40-L56)调用 `addDoc`，把同路径的新内容追加到数组。命中后 `docs.find` 取第一个同路径对象，拿到旧正文。这个结果限于上述合成输入。尚无当年用户遇到同一现象的运行记录。

**[INFERENCE · 继承判据]** 命中正确路径还不够。下一位接手者应核对命中版本、返回片段与最新有效决定能否对应。若旧决定已经撤销，先重取原件核对，再考虑唤醒。把今天的检索时间写成核验时间，会让旧决定看起来仍然有效。可用[三层重评的离线样例](https://github.com/zhangapple21-web/r1-archaeology/blob/ce8d70c4fce7afad7703cfbbce9fbb858c31ff04/analysis/ace_condition_reassessment_20261222.md)检查接续动作。

**关联线索**　同一网关还有 [`narratorState`](https://github.com/xiaoyao520921-ui/R1/blob/0c412b4d1ccb23ecc1d53333214f4f4fa9de9f53/02_EXECUTOR/R1_Gateway.js#L20-L49)，参与连接识别。其职责与“谁把历史写下来”分开核对，见[网关与叙事者](r1_proxy_20261222.md#windows-gateway)。

## 证据 B · 1213889 的两个参照方向

交流文本第 2482–2501 行标示消息来源。后半段第 3436–3560 行留有完整仿真转录，校验口径为 UTF-8、LF、保留末尾换行，SHA-256 为 `8e1d22111cbd2d9672794e54bf2e29c90ffaea737c595b7a4ea279afef1c6654`。未核对 TG 原始字节。1213892 与 1213893 按变体片段处理，不拼入基线。

- 全局参照 `mu_I` 是固定单位向量。投影只去掉当前方向的径向分量。没有五个世界的坐标定义或路由表。
- 每条轨迹的 `x_ckpt` 固定为随机初值。更新后若与初值的余弦低于 0.75，混合 40% 初值。没有查询历史事件、判断正确性或确认用户意图。
- `H` 度量对数幅度方差。噪声与漂移模拟扰动。数值接近度不能替代事实、权限、任务完成或安全判断。

### [FACT · 本次复算] 回缩保护了哪个目标？

用 Python 3.12.16 与 NumPy 2.3.5，单独执行第 3436 和 3441–3524 行数值部分，种子 42，5 条轨迹各 200 步。关闭回缩仅将 rho 改为 0。两组初值一致。原版添加计数后逐点与未插桩轨迹相同。

| 条件 | 更新后余弦低于 0.75 的步数 | 与初值平均余弦 | 与全局参照平均余弦 | 最大模长 |
|---|---:|---:|---:|---:|
| 原系数 0.4 | 1 / 1000 | 0.86163 | 0.26957 | 10.23169 |
| 对照 0 | 793 / 1000 | 0.65264 | 0.45844 | 29.97144 |

触发 110 次回缩，每次相似度都有改善，仍有一步只到 0.61341。若候选恰为初值的相反向量，混合后仍是反向。漂移项的 tanh 限幅也不能把最终状态的模长限定到 8。

下方轻量复算再以种子 0–19 各做同样的 5×200 步。启用与关闭回缩后分别有 8 和 16139 步低于阈值，两组与全局参照平均余弦约 0.29246、0.51177。相邻步相关，不能按独立模型任务统计成功率。

**[INFERENCE]** 在这组模拟中，保持起点和接近全局参照有取舍。下一步要分别测“保留仍有效的目标”和“用户改主意后采用新目标”。出现明确纠正时先废止旧参照。没有语义映射和真实任务对照前，只保留为实验。

**版本提醒**　交流稿第 3575–3714 行的控制器副本在第 3692 行有语法缺口，单独编译报 SyntaxError。不能由转录缺损断言原文件也有错。以下程序是本轮的离线等价写法，未接入 ACE，未运行附件中的 pytest。种子 42 两组逐步比较两种余弦和模长，最大绝对差小于 1e-9。长期轨迹对舍入敏感。

<details>
<summary>只依赖 NumPy 的复算代码，去掉绘图并用向量运算替代稠密矩阵</summary>

```python
import numpy as np

def replay(seed=42, rho=0.4):
    rng = np.random.RandomState(seed)
    n = 16
    mu = np.ones(n) / np.sqrt(n)
    def direction(v):
        size = np.linalg.norm(v)
        return v / size if size >= 1e-8 else np.zeros_like(v)
    rows = []
    for run in range(5):
        x = 2.0 * rng.randn(n)
        anchor = x.copy()
        target = direction(anchor)
        for t in range(200):
            i, j = rng.choice(n, 2, replace=False)
            z = x * (1 + .02 * (1 + .5 * np.exp(-t / 50)))
            z[i] += .05 * x[j]
            z[j] -= .05 * x[i]
            u = direction(x)
            grad = 2 * (u - mu)
            tangent = grad - u * (u @ grad)
            size = abs(x) + 1e-6
            q = np.log(size)
            spread = 2 * (q - q.mean()) / n * (1.0 / size) * np.sign(x)
            y = 2 * np.tanh(z * .5) - .15 * tangent - .08 * spread
            y += .02 * rng.randn(n)
            low = direction(y) @ target < .75
            x = (1 - rho) * y + rho * anchor if low else y
            rows.append([low, direction(x) @ target, direction(x) @ mu,
                         np.linalg.norm(x)])
    return np.array(rows)

for rho in (0.4, 0.0):
    data = replay(42, rho)
    assert data.shape == (1000, 4) and np.isfinite(data).all()
    print(rho, int(data[:, 0].sum()), (data[:, 1] < .75).sum(),
          data[:, 1:3].mean(axis=0), data[:, 3].max())

for rho in (0.4, 0.0):
    runs = np.vstack([replay(i, rho) for i in range(20)])
    assert np.isfinite(runs).all()
    print(rho, len(runs), (runs[:, 1] < .75).sum(), runs[:, 1:3].mean(axis=0))
```

</details>

## 下一项交接实验

授权范围内只用合成的“初始目标、后来纠正、过期材料”三份输入。先检查检索能带回纠正及出处，再检查过期证据仅触发复核。最后在无执行权的回放中比较有无回缩时的目标偏离和纠正采纳率。若召回失败，先处理检索。若回缩使已撤销的目标再次生效，拒绝采用该方案。三者之间的自动接线仍待证。
