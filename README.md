# 会员数据顾问 · 马甲实战丨免费版（majia-huiyuan）

[![Skill Version](https://img.shields.io/badge/skill-v2.0.0-blue)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![skills.sh](https://skills.sh/b/maojiebc/majia-huiyuan)](https://skills.sh/maojiebc/majia-huiyuan)
[![English README](https://img.shields.io/badge/README-English-1abc9c)](./README.en.md)

> **先把账算成一个口径，再谈发券和增长。**
> 专为连锁餐饮与零售老板、会员运营、数据分析师打造的**零门槛会员口径对齐与单次活动防亏自检助手（AI 技能）**。先说大白话，再给口径选项与可直接落地的通用 SQL——所有算例数字均为程序模拟生成，MIT 协议开源免费。

---

## 🧭 双版本选型对照（免费标准化快查 vs WorkBuddy 包月完整数仓）

| 对比项 | 会员数据顾问 · 马甲实战丨免费版（本仓库 `v2.0.0`） | 会员数据顾问 · 马甲实战丨完整版（WorkBuddy 专享 · `¥9/月`） |
|---|---|---|
| **适合谁用** | 需要立刻统一团队指标算法、拿现成通用 SQL、在发券前做 3 分钟防亏快检的老板、运营与分析师 | 需要从零搭建企业级五层会员数仓、直接拿建表语句与加工脚本、每月固定跑会员体检出老板与店长月报的团队 |
| **核心指标口径与 SQL** | ✅ **12 个最高频核心指标对比卡**（注册/活跃/跨天复购/留存/沉睡流失/RFM（按最近多久没来、来得勤不勤、花得多不多分层）/券核销/储值实耗/渗透率/客单价/外卖转堂食/归因红线） | ✅ 16 张字段级质检口径卡 + **11 册约 3400 行实战公式库（65+ 段生产级 SQL）** |
| **营销动作数据依据** | ✅ **单次活动五步标准化自检卡**（圈谁→何时→力度→派给谁→怎么看回收，含直营与高加盟差异提醒） | ✅ **白盒导购任务池全套模型**（九类任务×防打扰与优先级仲裁 SQL×三率回收口径×48h 差评挽回） |
| **数仓图纸与建表语句** | 提供最小核心 3 张起步表建议 | ✅ **55 张逻辑表 + 866 列中英字段契约 + 四大数据库建表语句（Spark / MySQL / PostgreSQL / ClickHouse）** |
| **加工脚本与角色看板** | — | ✅ **25 条完整数据加工逻辑 SQL + 三条唯一归因桥 + 12 张老板/店长/加盟商角色看板设计** |
| **跨月专属记忆与自动月报** | — | ✅ **品牌专属口径工作区档案**（自动记住业态、加盟比、分层拐点与数据库方言）+ **月度 19 项不变量巡检与老板/店长双视角红黄绿月报流水线** |
| **获取与调用方式** | GitHub / ClawHub / SkillHub 免费安装 | **打开腾讯 WorkBuddy → 技能市场 → 搜索 `会员数据顾问 · 马甲实战丨完整版` 订阅调用** |

---

## ✨ 免费版开箱即用的两件硬家伙

### 1. 连锁会员 12 个最高频指标标准口径卡（[查看全文](./references/core-12-metrics-cards.md)）
不再为“财务算出来复购 22%、运营算出来 48%”吵架。每张卡片都按 **「一句大白话 → 推荐口径选项与高频踩坑 → 标准通用 SQL」** 编写：
- **底盘与增长**：有效注册会员数（扫码、加好友、注册、首单拆开算）· 活跃买单会员数 · 会员销售额与订单笔数双渗透率 · 会员与散客客单价对比（防拼单一单多行除小）
- **留存与分层**：跨天复购率 vs 同日非跨天复购率 · 同期群留存率（没过完的月份必须留空，不报假暴跌）· 沉睡与流失拐点定标 · RFM（按最近多久没来、来得勤不勤、花得多不多给会员分层：高低二分 8 类 vs 五分制 9 类选型）
- **钱袋子与真假回报**：优惠券核销率与核销关联订单金额成本比 · 储值沉淀余额恒等式 vs 消费实际划扣本金占比（充值不是门店营业额！）· 外卖熟客转堂食迁移率 · **无随机免打扰对照组严禁自称“增量投产比”红线**

### 2. 单次会员营销动作「五步防亏快诊卡」（[查看全文](./references/campaign-5step-quick-check.md)）
发券、召回、促二单上线前，按 **「① 圈谁 → ② 何时 → ③ 力度 → ④ 派给谁 → ⑤ 怎么看回收」** 逐格过检：
- 自带三张高频实战样板卡：**新客首单后促二单**、**30~60 天沉睡老客唤醒**、**高抽佣纯外卖熟客引流到店**；
- 专门针对 **高加盟占比（如 80%~98% 加盟、多区域分公司）连锁** 拆清总部、区域督导与加盟门店的券成本承担和考核边界，避免拿纯直营一刀切罚款模板硬套加盟店。

---

## 🚀 30 秒安装与上手提问

装进任何支持 `SKILL.md` 的 AI 助手（WorkBuddy / Claude Code / OpenClaw / Codex / Cursor）：

```bash
# ClawHub / OpenClaw 一键安装
clawhub install majia-huiyuan
openclaw skills install majia-huiyuan

# GitHub CLI（gh 2.90+）
gh skill install maojiebc/majia-huiyuan majia-huiyuan --agent claude-code --scope user

# 手动克隆到本地技能目录
git clone https://github.com/maojiebc/majia-huiyuan.git ~/.claude/skills/majia-huiyuan
git clone https://github.com/maojiebc/majia-huiyuan.git ~/.codex/skills/majia-huiyuan
```

装好后直接用大白话问它：
- *“我们两张表算出来的复购率差了一倍，帮我列出口径差异并给一段标准跨天复购 SQL。”*
- *“准备给 30 天没来的老客发满减券，我们是 90% 加盟的快餐店、客单价 25 元，帮我按五步快诊卡审一下方案。”*
- *“老板把当月储值充值全算进门店营业额了，帮我写清储值沉淀余额和实际消费占比的对账规则。”*

---

## 🔗 兄弟技能协同分工

| 技能项目 | 分工边界 |
|---|---|
| **majia-huiyuan（本仓库）** | 管**数据口径、SQL 公式与活动圈人算账依据**（圈谁、何时、多大券力度、怎么算真实回收）。 |
| **[majia-siyu](https://github.com/maojiebc/majia-siyu-team)** | 管**私域沟通话术与企微落地动作**（朋友圈文案、群发消息、欢迎语、门店拉新话术与整盘私域问诊）。同一场活动的两半：先在这边定人群和账本，再去那边生成文案。 |
| **[majia-guanyuan](https://github.com/maojiebc/majia-guanyuan)** | 管**观远 BI 平台实操排障**（数据集治理、卡片发布、移动端布局与报错排查）。 |

---

## ⚠️ 数据与使用说明

- **全部算例均为模拟演示**：本仓库包含的所有示例数值与参考阈值均由程序模拟或脱敏抽象生成，与任何真实企业无关；只可复用口径逻辑与 SQL 结构，切勿将示例数字当作真实行业基准。
- **需要整套 55 表数仓与月度体检流水线？** 请打开 **腾讯 WorkBuddy → 技能市场 → 搜索 `会员数据顾问 · 马甲实战丨完整版`**（按月订阅 `¥9/月`），即可调用完整五层数仓契约、四方言建表 DDL、25 条加工链逻辑 SQL、11 册公式库与跨月品牌口径记忆。

## 📋 版本记录

- **v2.0.0**（2026-12-22）全新重构为标准化零门槛《会员数据顾问 · 马甲实战丨免费版》：精选打磨连锁 12 核心指标标准口径对比卡与单次营销动作五步快诊卡（含高加盟连锁执行差异提醒）；完整 55 表五层数仓、四方言 DDL、11 册公式库与月度 19 项健康度双视角月报流水线升级至 WorkBuddy《会员数据顾问 · 马甲实战丨完整版》。
- 历史版本详见 [CHANGELOG.md](./CHANGELOG.md)。

## 👤 作者 / 联系

**马甲（@maojiebc）** · 超级马甲

如果这份 skill 帮到你，欢迎在以下任意渠道找我交流踩坑实录、提需求、报 bug，也欢迎勾兑用户运营 / 数据中台 / BI 工程的实战经验：

| 渠道 | 链接 |
|---|---|
| 📧 Email | [m9224@163.com](mailto:m9224@163.com) |
| 🐙 GitHub | [github.com/maojiebc](https://github.com/maojiebc) |
| 🪝 ClawHub | [clawhub.ai/p/maojiebc](https://clawhub.ai/p/maojiebc) |
| 🐦 X | [@2majia](https://x.com/2majia) |
| 📕 小红书 | [超级马甲](https://xhslink.com/m/4fQMJeHHWKC) |
| 📰 微信公众号 | [超级马甲](https://mp.weixin.qq.com/mp/profile_ext?action=home&__biz=MzY5NzIzODk2NA==#wechat_redirect) |

> 这份 skill 是 14 年用户运营 + 观远 BI 实战 + 60+ 张 ETL 写入实证沉淀出来的，问题/合作随时聊。

## License

[MIT](./LICENSE) © 超级马甲 (`@maojiebc`)
