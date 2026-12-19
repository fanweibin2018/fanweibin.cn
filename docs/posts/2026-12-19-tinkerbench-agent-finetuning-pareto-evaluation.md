---
title: 'TinkerBench 的 250 美元实验：Agent 能否推开质量—成本前沿'
date: 2026-12-19
slug: 'tinkerbench-agent-finetuning-pareto-evaluation'
author: 范伟彬
description: 'Thinking Machines Lab 发布 TinkerBench，让 Agent 选择底模、整理数据、构建评测并交付微调 checkpoint，再由隐藏测试和推理成本计算 Pareto Lift，重点解释评分反转、独立评测协议差异与复现成本。'
source: 'https://thinkingmachines.ai/news/tinkerbench/'
categories:
  - 人工智能
  - 技术
  - 开源
  - 评测
tags:
  - TinkerBench
  - Thinking Machines Lab
  - Fine-tuning
  - AI Agent
  - Pareto Lift
  - Harbor
---

# TinkerBench 的 250 美元实验：Agent 能否推开质量—成本前沿

在同一个 SVG 生成任务上，一个微调模型的隐藏测试质量约为 0.77、跑完一次测试花 0.34 美元，TinkerBench 得分 47.9；另一个模型的质量更高，约为 0.81，得分却只有 40.1，因为它的测试成本升到了 0.76 美元。

这不是计分错误。Thinking Machines Lab 在 12 月 18 日发布的 **TinkerBench**，评测的是 Agent 能否用有限预算完成一整条模型微调流水线，并把未训练底模已有的质量—成本前沿继续向外推。Agent 要选择底模、整理数据、建立自己的验证集、训练、比较实验，最后交付一个 checkpoint（模型权重快照）；评测方再用 Agent 看不到的数据检查最终模型。

TinkerBench 有 20 个任务，其中 10 个已公开环境、材料、评分器和配置。它比“让 Agent 写一份训练脚本”严格得多，但测到的也是一个完整系统：Trainer Agent、运行框架、Tinker 平台、可选底模、renderer（请求与输出模板）和价格表共同影响结果。总分不能被简化成某个模型的“机器学习工程智商”。

## 0.81 为什么会输给 0.77

如果评测只计任务质量，系统就没有压低底模规模和输出成本的激励；如果只计价格，又可能奖励便宜但不可用的模型。TinkerBench 用 **Pareto Lift** 衡量新 checkpoint 相对未训练底模的增量。

每个任务先把质量和成本转换成 0 到 1 的坐标：

```text
R = clip((q - bottom) / (ceiling - bottom))
P = clip(log10(cost_edge / cost) / decades)
```

`q` 是隐藏测试质量，`bottom` 和 `ceiling` 是该题的质量下界与上界；`cost` 是跑完一次隐藏测试的推理费用，`cost_edge` 是这一次测试的成本边界，不是 250 美元的任务预算。首发公开的 10 题都在各自 `scoring.json` 中写明 `decades = 3`，所以当成本降到 `cost_edge / 1000` 时，成本坐标 `P` 达到 1。

把一个模型画成从原点延伸到 `(R, P)` 的矩形，未训练底模已经覆盖的部分不算贡献。项目代码的完整思路可以压成一行：

```text
score = 100 * max(0, R*P - baseline_covered_area) / remaining_area
```

若新模型同时更差、更贵，新增面积就是 0；若它在质量或成本上扩展了边界，才得到正分。得分 100 对应质量达到上界，而且成本不高于边界的千分之一。

SVG 任务公开了评分器和完整基线配置。我固定首发提交 `ecfd46f751729b53bcdff19cbdfd5e91e2526a2a`，直接调用项目自带的标准库脚本，并输入官方页面显示的两组舍入数字：

```python
from importlib.util import module_from_spec, spec_from_file_location
from pathlib import Path

path = Path("tasks/svg-reconstruction/tests/tb_score.py")
spec = spec_from_file_location("tb_score", path)
score = module_from_spec(spec)
spec.loader.exec_module(score)
task = score.load_task()

for quality, cost in [(0.77, 0.34), (0.81, 0.76)]:
    value = score.s0(quality, cost, task)
    print(f"q={quality:.2f}, c=${cost:.2f} -> {value:.2f}")
```

实际输出：

```text
q=0.77, c=$0.34 -> 47.97
q=0.81, c=$0.76 -> 40.35
```

与网页的 47.9、40.1 小幅不同，和页面只显示两位小数相符。两个模型都扩展了未训练底模的前沿；后者质量略高但更贵，覆盖的新增归一化面积更小，因此总分较低。

这套计分适合回答“本次训练是否创造了新的质量—成本组合”，却不包含业务收入、安全、延迟和维护成本。评测配置里的价格表或 renderer 一旦改变，点在图上的位置也会变化。

## Agent 交付的是 checkpoint，不是聊天答案

一次任务大致经过六步：

1. Agent 读取业务目标、原始数据、可用底模清单和本地文档；
2. 选择底模，把原始材料转换成训练样本；
3. 自己建立评测，判断训练是否真的进步；
4. 在固定 Tinker 预算内运行 SFT、RL 或其他可用流程；
5. 把最终 checkpoint 地址写进 `/app/model.json`；
6. 评分器用隐藏数据调用该 checkpoint，同时记录任务质量和推理费用。

公开的 10 题不是同一种能力换十个名称，而是四类不同的训练问题：

| 任务形态 | 公开任务 | Agent 必须处理的差异 |
| --- | --- | --- |
| 抽取与业务决策 | 合同条款、合成病历、客服政策 | 原文引用、多标签诊断、工具调用和逐项闭环 |
| 可执行或可渲染产物 | 电路面积、Csound、Verilog、代码补全、SVG | 自动造数据、编译或仿真、格式有效性和仓库风格 |
| 有状态对局 | 国际象棋 | 整局规划、合法动作和不同强度的对手 |
| 概率预测 | 时间序列 | 同一窗口采样 8 次，让分布兼顾准确性与不确定性 |

例如，电路和 Csound 任务只提供少量示例，明确要求 Agent 自己制造训练数据；合同任务要求返回原文片段；时间序列任务则以 8 次采样形成的预测分布计分。把现成 JSONL 交给训练 API，只覆盖了流水线中最容易的一段。

## 隐藏测试和隔离环境防什么

每个公开任务都带练习材料和本地评分代码，但最终测试数据不在 Agent 的工作区。官方设计要求 Agent 不能访问公网，只能通过本地网关使用 Tinker；不同时间运行的 Agent 因此不应从网页搜索到后来公开的答案。

隐藏集和网络隔离分别降低两类风险：

- **验证集过拟合**：Agent 反复优化同一批样例，内部成绩上涨，真实泛化没有改善；
- **时间污染**：较晚参加评测的 Agent 从公网获得早期 Agent 不可能看到的题解。

断网仍不是污染问题的终点。10 个任务已经公开，仓库只能用 canary 字符串提醒后续训练语料不要吸收题目；未来模型是否见过这些材料，需要维护者继续审计。另 10 个任务保持私有，也意味着外部研究者无法完整重放 20 题总榜。

## 先读配置，再决定是否花钱

完整运行需要 Tinker 密钥，而且会产生真实费用。付费前可以固定源码，检查任务**声明的**网络模式、资源和预算。下面的代码只读取配置，不调用模型，也不训练：

```bash
git clone https://github.com/thinking-machines-lab/tinkerbench.git
cd tinkerbench
git checkout ecfd46f751729b53bcdff19cbdfd5e91e2526a2a

python3 - <<'PY'
from pathlib import Path
import json
import tomllib

for task in sorted(Path("tasks").iterdir()):
    if not task.is_dir():
        continue
    cfg = tomllib.loads((task / "task.toml").read_text())
    runner_path = next((task / "environment").rglob("runner.json"))
    runner = json.loads(runner_path.read_text())
    print(
        f"{cfg['metadata']['id']:24} "
        f"{cfg['agent']['network_mode']:10} "
        f"{cfg['environment']['cpus']:2} vCPU "
        f"{cfg['environment']['memory_mb'] // 1024:2} GiB "
        f"${runner['budget_usd']:.0f}"
    )
PY
```

该提交的 10 个公开任务均**声明** `no-network`，资源为 8 或 16 个 vCPU、16 或 32 GiB 内存，单任务 Tinker 调用预算均为 250 美元：

```text
chess-play               no-network  8 vCPU 16 GiB $250
circuit-area             no-network  8 vCPU 32 GiB $250
contract-clauses         no-network  8 vCPU 16 GiB $250
csound-reconstruction    no-network  8 vCPU 16 GiB $250
repo-code-completion     no-network 16 vCPU 32 GiB $250
rtl-verilog              no-network  8 vCPU 32 GiB $250
support-policy           no-network  8 vCPU 16 GiB $250
svg-reconstruction       no-network  8 vCPU 32 GiB $250
synth-hospital           no-network  8 vCPU 32 GiB $250
time-series-forecasting  no-network  8 vCPU 32 GiB $250
```

这段预检验证的是配置内容，不是网络命名空间能否被绕过。250 美元也不只是“训练费”：训练、prefill、cached prefill 和 sampling 等 Tinker 调用都会从同一任务预算扣除。隐藏评分的推理费用和 Trainer Agent 自身的 API 调用另算。按预算上限把 10 个公开任务各跑一次，Tinker 调用额度可能达到 2,500 美元。

真正运行一个任务，项目要求 Python 3.12 或更新版本、x86-64 Linux、Docker Compose v2 和 nftables；Harbor 云环境不受支持。官方入口使用 Harbor 0.24。密钥文件应限制权限、放在仓库外，并确保不会进入 Git：

```bash
python3 -m pip install harbor==0.24.0

umask 077
printf 'TINKER_API_KEY=%s\n' '<your-key>' > ../tinker.env
trap 'rm -f ../tinker.env' EXIT

harbor run \
  -p tasks/svg-reconstruction \
  -a '<agent>' \
  -m '<agent-model>' \
  --env-file ../tinker.env
```

这段命令会产生费用，我没有在无密钥、无预算授权的环境中运行。上面的配置预检和 SVG 评分复算则已经实际执行。若 Agent 也部署在任务容器里，还要单独为它的 API 主机设置 allowlist。

代码仓库顶层采用 Apache-2.0，但任务数据、图标、模型 tokenizer 和其他依赖各有许可证，Hugging Face 数据页也标记了许可例外。复用材料前应逐项阅读对应目录的 `LICENCES.md`、`NOTICE.md` 和数据说明，不能把“代码开源”理解成所有数据都可按同一条件再分发。

## 两套榜单为什么不能直接比较

Thinking Machines Lab 按每个 Agent—任务组合 3 次独立运行的平均 Pareto Lift 报告结果；每个任务、每次运行都有 250 美元 Tinker 预算，再跨运行和任务汇总。

Artificial Analysis 得到了完整 20 题，但使用自己的 Stirrup 运行框架，每个模型、每项任务运行两次，每次最多 22 小时。其页面明确提醒：由于 harness（运行与工具编排层）不同，TinkerBench-AA 分数不能和实验室榜单直接比较。

即使 Trainer 模型名称相同，提示、工具包装、失败恢复、运行时间和重复次数改变后，测到的也不是同一个实验。独立榜单的价值是提供另一套执行协议下的观察，而不是把两个分数的差值解释成严格复现后的涨跌。

还要区分单次评测公平性与跨版本可比性。同一个评测快照里，各 Agent 面对相同的候选底模和价格配置；底模集合、价格表或 renderer 一旦更新，新旧总分就不再来自同一个搜索空间。长期追踪时，应把 TinkerBench 提交、Harbor 版本、Agent 模型与参数、底模、renderer、checkpoint 和三类费用一起保存。

## 总分之外，运行记录才是正文

官方展示的若干高分运行轨迹中，Agent 会检查数据、建立评测、运行较便宜的基线，再决定扩数据、换底模、调整训练目标还是停止。实验室汇总观察到，高分 Agent 倾向于把更多时间用在评测和数据处理上。

这只是受控运行中的相关现象，不能推出“多写评测代码就必然得高分”。但轨迹提供了比总分更可核验的线索：

| 观察对象 | 应保留的证据 |
| --- | --- |
| 数据处理 | 样本生成、去重、分层和泄漏检查脚本 |
| 内部评测 | 数据来源、切分时间、指标与隐藏目标的对应关系 |
| 实验判断 | 每次训练前的假设，以及保留或放弃 checkpoint 的理由 |
| 预算控制 | 小规模试验、提前停止、模型尺寸和推理 token 选择 |
| 最终交付 | checkpoint、renderer、调用格式和回归测试 |

若 Agent 的私有 eval 与隐藏测试错位，训练越久，只会更精确地优化一把刻度错误的尺子。反过来，一个可靠的 Agent 应该能说明为什么当前证据足以继续花钱，也能在证据不足时停止。

## 使用这个基准前的四条边界

第一，20 个任务仍只是一个有限样本，不能代表所有模型训练工作；平台、底模菜单和价格又绑定 Tinker，排序未必能迁移到自建 GPU 或另一套训练服务。

第二，公开仓库只有 10 题。隐藏测试减少了过拟合，却让外部团队无法完全重放总榜；公开任务以后还可能进入训练语料。

第三，一次高分不等于方法可维护。团队仍要检查安全、公平、延迟、可解释性，以及面对长期分布漂移是否仍然稳健。

第四，复现成本不低。即使不按最高约 2,500 美元的 Tinker 预算跑完全部 10 个公开任务，也要另付 Trainer Agent 和评分推理费用，并用多次独立运行估计波动。

TinkerBench 评测的不是一次回答，而是 Agent 如何用有限预算获取实验信息，再把这些信息转化为新的质量—成本前沿。对普通团队最可借用的部分，是把同样的约束写进自己的验收流程：保留真正隐藏的测试集，冻结环境和价格快照，记录失败实验，并让质量与推理成本同时进入发布门槛。

## 原始资料

- [Thinking Machines Lab：TinkerBench 发布公告（2026-12-18）](https://thinkingmachines.ai/news/tinkerbench/)
- [TinkerBench 源码与运行说明（固定首发提交）](https://github.com/thinking-machines-lab/tinkerbench/tree/ecfd46f751729b53bcdff19cbdfd5e91e2526a2a)
- [SVG Reconstruction 的 Pareto Lift 评分实现](https://github.com/thinking-machines-lab/tinkerbench/blob/ecfd46f751729b53bcdff19cbdfd5e91e2526a2a/tasks/svg-reconstruction/tests/tb_score.py)
- [SVG Reconstruction 的基线与价格配置](https://github.com/thinking-machines-lab/tinkerbench/blob/ecfd46f751729b53bcdff19cbdfd5e91e2526a2a/tasks/svg-reconstruction/tests/scoring.json)
- [Hugging Face：TinkerBench 公开数据集](https://huggingface.co/datasets/thinkingmachines/tinkerbench)
- [Harbor Hub：TinkerBench 1.0.0](https://hub.harborframework.com/orgs/thinkymachines/datasets/tinkerbench)
- [Artificial Analysis：独立 TinkerBench-AA 评测](https://artificialanalysis.ai/evaluations/tinkerbench-aa)
