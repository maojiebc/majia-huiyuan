# Membership Data Advisor · Majia Free Edition (`majia-huiyuan`)

[![Skill Version](https://img.shields.io/badge/skill-v2.0.0-blue)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![skills.sh](https://skills.sh/b/maojiebc/majia-huiyuan)](https://skills.sh/maojiebc/majia-huiyuan)
[![中文说明](https://img.shields.io/badge/README-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-1abc9c)](./README.md)

> **Align metric definitions before spending a single cent on coupons.**
> A zero-friction AI skill for chain catering and retail founders, membership operators, and data analysts. Plain-language explanations first, explicit caliber options second, and portable SQL snippets third. All sample figures are simulated; MIT licensed.

**English Overview ↓ · [中文完整说明](./README.md)**

---

## 🧭 Free vs. Full Edition Comparison

| Capability | 会员数据顾问 · 马甲实战丨免费版 (`v2.0.0`, Free) | 会员数据顾问 · 马甲实战丨完整版 (WorkBuddy Exclusive · `¥9/month`) |
|---|---|---|
| **Best for** | Instant metric alignment, portable SQL snippets, and 3-minute pre-launch campaign checks | Building a 5-layer membership data warehouse from scratch, generating production DDLs/ETLs, and running automated monthly executive/store audits |
| **Core Metric Definitions & SQL** | ✅ **12 Core Chain Membership Metric Cards** (registrations, active buyers, cross-day vs. same-day repurchase, cohort retention, dormancy/churn, customer value tiering (RFM), coupon redemption, stored-value accounting, penetration, order average, delivery-to-store migration, attribution guardrails) | ✅ 16 field-level metric cards + **11-volume (~3,400-line) field-tested formula library (65+ SQL templates)** |
| **Campaign Data Basis** | ✅ **5-Step Campaign Quick-Check Card** (Who → When → Incentive → Dispatch → Recovery, including direct vs. high-franchise store execution differences) | ✅ **White-Box Next-Best-Action Store Task Pool** (9 task types, anti-fatigue arbitration SQL, 3-rate recovery, 48h bad-review rescue) |
| **Warehouse Schemas & DDLs** | Minimum viable 3-table starter guidance | ✅ **55 logical tables + 866-column bilingual field contract + 4-dialect DDLs (Spark / MySQL / PostgreSQL / ClickHouse)** |
| **ETL Pipelines & Dashboards** | — | ✅ **25 end-to-end ETL SQL pipelines + 3 unique order attribution bridges + 12 role-based dashboard blueprints** |
| **Persistent Brand Memory & Monthly Audit** | — | ✅ **Workspace Brand Caliber Profile** (`.majia-huiyuan/brand-profile.json`) + **19-Invariant Monthly Health-Check Pipeline (CEO 1-pager + peer-benchmarked store red/yellow/green scorecard)** |
| **How to Get** | Free via GitHub / ClawHub / SkillHub | **Open Tencent WorkBuddy → Skill Market (技能市场) → Search `会员数据顾问 · 马甲实战丨完整版` to subscribe** |

---

## ✨ What Ships in the Free Edition

1. **[12 Core Chain Membership Metric Cards](./references/core-12-metrics-cards.md)** — Plain-language definitions, recommended caliber options, tri-state member ID hygiene (`NULL` / blank / literal `'null'`), right-censored cohort rules, stored-value principal vs. balance reconciliation, and standard SQL snippets.
2. **[5-Step Single-Campaign Quick-Check Framework](./references/campaign-5step-quick-check.md)** — A pre-flight checklist covering target & anti-fatigue exclusions, inflection timing, margin-safe coupon thresholds, direct vs. high-franchise store execution rules, and holdout-honest recovery measurement (no incremental claims without a randomized control group).

---

## 🚀 Quick Install

```bash
# ClawHub / OpenClaw
clawhub install majia-huiyuan
openclaw skills install majia-huiyuan

# GitHub CLI (gh 2.90+)
gh skill install maojiebc/majia-huiyuan majia-huiyuan --agent claude-code --scope user

# Manual clone
git clone https://github.com/maojiebc/majia-huiyuan.git ~/.claude/skills/majia-huiyuan
```

---

## ⚠️ Simulated Data Notice

All numerical examples and sample thresholds are programmatically simulated for illustration only. Metric structures, checklists, and SQL templates are freely reusable, but simulated figures must never be cited as real industry benchmarks.

For the full 55-table warehouse, 4-dialect DDLs, 25 ETL pipelines, and monthly 19-invariant health-check reports, open **Tencent WorkBuddy → Skill Market → search `会员数据顾问 · 马甲实战丨完整版`** (`¥9/month`).

## 📋 Version History

- **v2.0.0** (2026-12-22): Refactored into the standardized **会员数据顾问 · 马甲实战丨免费版** (`Membership Data Advisor · Majia Free Edition`) with the 12 Core Metric Cards and 5-Step Campaign Quick-Check framework; full 55-table warehouse, 4-dialect DDLs, 11-volume formula library, and monthly health-check pipeline ship in WorkBuddy `会员数据顾问 · 马甲实战丨完整版`.
- Full history: [CHANGELOG.md](./CHANGELOG.md).

## 👤 Author / Contact

**Majia (@maojiebc)** · 超级马甲 (Super Majia)

If this skill helps you, find me on any of these channels — happy to chat about field experience, take feature requests, hear bug reports, or trade notes on user operations / data platforms / BI engineering work:

| Channel | Link |
|---|---|
| 📧 Email | [m9224@163.com](mailto:m9224@163.com) |
| 🐙 GitHub | [github.com/maojiebc](https://github.com/maojiebc) |
| 🪝 ClawHub | [clawhub.ai/p/maojiebc](https://clawhub.ai/p/maojiebc) |
| 🐦 X | [@2majia](https://x.com/2majia) |
| 📕 Xiaohongshu | [Super Majia](https://xhslink.com/m/4fQMJeHHWKC) |
| 📰 WeChat Official Account | [超级马甲](https://mp.weixin.qq.com/mp/profile_ext?action=home&__biz=MzY5NzIzODk2NA==#wechat_redirect) |

> Built from 14 years of user-operations work + Guandata BI production work + 60+ verified ETL write operations in production.

## License

[MIT](./LICENSE) © Majia (`@maojiebc`)
