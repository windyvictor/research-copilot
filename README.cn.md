# research-copilot

[English](README.md) | 中文 · [Research Skillbox 总导航](https://github.com/windyvictor/research-skillbox)

> 数学、优化和机器学习研究用的证明、实验与语言检查技能。它帮助研究者查出证明的缺口、实验的漏洞和稿件的语言问题。

## 能做什么

- **证明与推导。** 写清假设，逐步核对依据，查边界和反例。附有专题核对办法：KKT 与投影方程、单调性与 Lyapunov 函数、收敛速率、指标分块、互补约束、复变量、鲁棒重写。多数专题配有能手算的小例子。
- **算法与数值实验。** 实现与公式对照，防数据泄露，公平比较，消融，运行记录。附有优化算法、神经 ODE、聚类、投资组合回测和鲁棒半径的专门要求。
- **实证研究设计。** 问卷与量表、因果问题、质性材料。
- **语言检查。** 用脚本列出过长的句子、套话、名词化和用词不一致的线索，由人判断。

写论文、读论文、查新选题和写基金申请书，请用技能库里的其他技能。

## 用法举例

> 「检查这个 Lyapunov 证明，指出缺了哪些条件。」
> 「这个投影神经网络的平衡点和 KKT 点等价吗？」
> 「先标准化再划分数据，这样做有没有问题？」
> 「我只在三个例子上比过，能说这个算法更快吗？」
> 「投稿前把全文跑一遍语言检查。」

## 内容结构

```text
research-copilot/
├── SKILL.md                                # 任务分流、三条底线、完成标准
├── references/
│   ├── mathematical-proof.md               # 证明与推导
│   ├── experiments.md                      # 算法与数值实验
│   ├── empirical-research-design.md        # 量表、因果问题、质性材料
│   └── controlled-scientific-writing.md    # 语言检查的规则、豁免和脚本说明
├── scripts/
│   ├── check_controlled_writing.py         # 统一入口，平时只用这个
│   ├── check_ste_compliance.py             # 英文引擎
│   └── check_plain_language.py             # 中文引擎
├── assets/
│   ├── ste-unapproved-words.tsv            # 受控词表，243 条
│   └── academic-domain-terms.txt           # 学科术语豁免表，139 条
├── tests/                                  # 脚本的回归测试
└── evals/                                  # 触发与行为测试用例
```

## 语言检查脚本

只依赖 Python 3 标准库。

```bash
python3 scripts/check_controlled_writing.py 稿件.md              # 论文，默认档
python3 scripts/check_controlled_writing.py 操作规程.md --mode ste  # 操作规程、安全须知
python3 scripts/check_controlled_writing.py 中文稿.md --lang zh
python3 scripts/check_controlled_writing.py 稿件.md --no-dictionary  # 只查句子结构
python3 scripts/check_controlled_writing.py 稿件.md --json --strict  # 有 hard 级命中时退出码 1
```

论文不要用 `--mode ste`，它会把 `may`、`should`、`assume`、`bounds` 报成违规。脚本跳过代码、公式、引文和链接，只报线索。退出码 2 表示执行失败，不能当作通过。

运行测试：`python3 -B -m unittest discover -s tests -v`

## 参考资料

各附件在用到的地方给出链接。语言检查部分的来源：

| 来源 | 出处 | 用在哪里 |
|---|---|---|
| *ASD-STE100 Simplified Technical English*, Issue 9（2025-01-15） | ASD（欧洲航空航天与防务工业协会），© ASD 2025；官方下载：<https://www.asd-ste100.org> | 可机械判定的规则子集和未核准词，按学术写作的需要增加了豁免 |
| clear-explainer（早期名称 output-escalation） | 本仓库作者 | 阈值体系与检查脚本 |

## 安装

```bash
git clone https://github.com/windyvictor/research-copilot.git
ln -s "$PWD/research-copilot" ~/.agents/skills/research-copilot
```

其他宿主把仓库放入对应的 skills 目录即可。许可证为 MIT，第三方标准、论文和引文的权利归原作者。
