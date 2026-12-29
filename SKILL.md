---
name: weekly-performance-digest
description: "每周战绩速览：从 trader-memory-core 已平仓记录生成周报——胜率、期望值、盈亏因子、R 倍数、MAE/MFE，以及按来源/离场原因/论点类型/板块的胜负模式。纯本地计算。用户说「出个本周交易周报」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# weekly-performance-digest（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「帮我出这周的交易周报」「我的胜率多少，盈亏比呢」
- **不用**：没有记录时（先记入 trader-memory-core）
- **不用**：给下周推荐

## 怎么做

1. `python3 scripts/generate_weekly_digest.py --state-dir <论点库目录> --from-date ... --to-date ...`。
2. 输出周报：笔数、胜率、期望值、profit factor、平均 R、最好/最差一笔、模式洞察。
3. 最后一句：下周最该注意什么。

## 规则

- 数字全来自脚本；样本少（<10 笔）就注明「参考意义有限」。
- 只做描述性统计，不预测。
