# today-weekly-performance-digest

```yaml
skill: weekly-performance-digest
repo: https://github.com/AlibabaDamo888/today-weekly-performance-digest
for: Today (todayai.cn) local skill
category: finance
what: "每周战绩速览：从 trader-memory-core 已平仓记录生成周报——胜率、期望值、盈亏因子、R 倍数、MAE/MFE，以及按来源/离场原因/论点类型/板块的胜负模式。纯本地计算。"
use_when:
  - "「帮我出这周的交易周报」「我的胜率多少，盈亏比呢」"
not_for:
  - "没有记录时（先记入 trader-memory-core）"
  - "给下周推荐"
triggers:
  - "出个本周交易周报"
  - "我的胜率多少"
  - "盈亏比怎么样"
  - "这周交易汇总"
skill_path: ~/.today/skills/user/weekly-performance-digest/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-weekly-performance-digest.git ~/.today/skills/user/weekly-performance-digest
commands:
  - "读 references/upstream-skill.md 的完整流程（tradermonty/claude-trading-skills）"
input: "论点库里已平仓记录 + 日期范围"
output: "周报（Markdown）"
runtime: "Python 3（scripts/generate_weekly_digest.py，标准库 + PyYAML）"
upstream: https://github.com/tradermonty/claude-trading-skills
upstream_stars: "11,340"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（2026-12-28：11,340 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-weekly-performance-digest.git ~/.today/skills/user/weekly-performance-digest
```

说「出这周的交易周报」。

## 实测（2026-12-28，Today Linux 沙箱）

`generate_weekly_digest.py --help` 实测可用；纯本地。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/generate_weekly_digest.py
scripts/references/weekly-digest-metrics.md
```

## 致谢

- 上游：[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

## 许可证

MIT，见 `LICENSE`。
