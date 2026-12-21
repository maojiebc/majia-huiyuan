# 连锁会员 12 核心指标标准口径对比卡

> **使用约定与模拟数据声明**
> 1. **先对口径再抄 SQL**：同一句“复购率多少”“会员占比多少”，财务、运营、店长脑子里的分母可能差一倍。先用下面的人话把选项定死，再跑 SQL。
> 2. **全部示例数字均为程序模拟**：卡片中的算例只用于演示分子分母怎么对齐，**严禁当作真实行业平均水平或经营基准引用**。
> 3. **会员身份三态清洗（全卡片通用前置规则）**：订单表里的 `member_id` 必须同时剔除 SQL `NULL`、纯空白字符串 `''` 以及忽略大小写后的字面量 `'null'`。未识别出会员身份的有效订单**仍计入门店总营收与总订单分母**，但绝不计入会员人数、会员消费或活动归因。
> 4. **统一快照日 `as_of_date`**：所有批处理统计统一传入关账快照日（如 `DATE '2026-06-30'`），不在同一份报表里混用 `CURRENT_DATE` 或实时动态时间。

---

## 01 · 有效注册会员数（把扫码、加好友、注册、首单拆开算）

- **一句人话**：统计期内**真正完成手机号/授权建档、且历史首次成为品牌会员**的去重真人数——扫了桌贴没授权、只加了企微好友没绑卡，都不能混进来凑数。
- **推荐业务选项**：
  - **严格区分四个动作**：① 扫码访问人数 → ② 加企微好友人数 → ③ **有效注册会员数**（首次建档成功）→ ④ **注册且首购人数**（建档且完成至少 1 笔实付有效单）。
  - **门店拉新激励避坑**：若给收银员发拉新奖，必须提前写清奖的是“有效注册”还是“注册且当场首单”，并剔除内部员工测试号与异常退单；跨店重复扫码只归属首次建档门店。
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-01' AS start_date, DATE '2026-06-30' AS as_of_date
)
SELECT
  m.register_store_id,
  COUNT(DISTINCT m.member_id) AS valid_new_members,
  COUNT(DISTINCT CASE WHEN f.first_order_date IS NOT NULL THEN m.member_id END) AS new_members_with_first_order
FROM dim_member m
CROSS JOIN params p
LEFT JOIN (
  SELECT member_id, MIN(biz_date) AS first_order_date
  FROM dwd_order
  WHERE order_status = 'COMPLETED'
    AND biz_date <= (SELECT as_of_date FROM params)
  GROUP BY member_id
) f ON m.member_id = f.member_id
WHERE m.register_date BETWEEN p.start_date AND p.as_of_date
  AND COALESCE(m.is_test_account, 0) = 0
  AND m.member_id IS NOT NULL
  AND LOWER(TRIM(m.member_id)) NOT IN ('', 'null')
GROUP BY m.register_store_id;
```

---

## 02 · 活跃消费会员数（真买单 vs 仅打开小程序）

- **一句人话**：在统计窗口（如当月或近 30 天）内，**至少有 1 笔已完成有效买单**的去重会员人数。
- **推荐业务选项**：
  - **经营主口径（消费活跃）**：以已完成且未全额退款的订单为准，老板看营收底盘只认这个数。
  - **互动辅口径（访问活跃）**：打开小程序、签到或群内发言但没买单的人，单独叫“访问/互动会员”，绝不混进消费活跃会员里冲大盘。
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-01' AS start_date, DATE '2026-06-30' AS as_of_date
)
SELECT
  COUNT(DISTINCT o.member_id) AS active_buying_members
FROM dwd_order o
CROSS JOIN params p
WHERE o.order_status = 'COMPLETED'
  AND o.biz_date BETWEEN p.start_date AND p.as_of_date
  AND o.member_id IS NOT NULL
  AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null');
```

---

## 03 · 复购率（跨天复购 vs 同日非跨天复购）

- **一句人话**：买过一次的会员里，有多少人**又回来买了第二次**。统计前必须先拍板：**同一天上午买杯咖啡、下午又加个面包，算不算复购？**
- **推荐业务选项**：
  - **选项 A · 跨天复购率（连锁餐饮/零售强烈推荐默认）**：窗口内至少在 **2 个不同营业日** 有完成订单的会员数 ÷ 窗口内至少买过 1 次的会员数。能真实反映“顾客隔天愿不愿意再来”，不怕收银台一单拆两单刷指标。
  - **选项 B · 非跨天复购率（按订单笔数）**：窗口内去重有效订单数 `>= 2` 的会员数 ÷ 窗口内至少买过 1 次的会员数。适合看高频连带交易，但容易被同日拆单推高。
  - **模拟算例**：甲同日买 2 单，乙隔天各买 1 单，丙只买 1 单。跨天复购率 = `1/3 (33.3%)`，非跨天复购率 = `2/3 (66.7%)`。两条曲线不能互相对账！
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-01' AS start_date, DATE '2026-06-30' AS as_of_date
),
member_window AS (
  SELECT
    o.member_id,
    COUNT(DISTINCT o.biz_date) AS active_days,
    COUNT(DISTINCT o.order_id) AS order_cnt
  FROM dwd_order o
  CROSS JOIN params p
  WHERE o.order_status = 'COMPLETED'
    AND o.biz_date BETWEEN p.start_date AND p.as_of_date
    AND o.member_id IS NOT NULL
    AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
  GROUP BY o.member_id
)
SELECT
  COUNT(*) AS buying_members,
  COUNT(CASE WHEN active_days >= 2 THEN 1 END) * 1.0 / NULLIF(COUNT(*), 0) AS cross_day_repurchase_rate,
  COUNT(CASE WHEN order_cnt >= 2 THEN 1 END) * 1.0 / NULLIF(COUNT(*), 0) AS any_order_repurchase_rate
FROM member_window;
```

---

## 04 · 同期群留存率（未走完的月份必须留空 `NULL`）

- **一句人话**：把同一个月新进来的会员编成一个“毕业班”（如 4 月班 `M0`），看这批人到了第 1 个月后（`M1`）、第 2 个月后（`M2`）还有百分之多少在继续买单。
- **推荐业务选项**：
  - **按首购月建群 vs 按注册月建群**：看产品与门店真实留客力优先选“首购月同期群”；看注册后长期激活选“注册月同期群”。
  - **铁律（右删失置空）**：如果关账日是 `2026-06-15`，那么 5 月班的 `M1`（整个 6 月）才过了一半，**此时未走完观察期的留存率必须输出 `NULL`（留白）**，绝不能直接输出低数字谎报“次月留存暴跌”。
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-30' AS as_of_date
),
cohorts AS (
  SELECT
    member_id,
    DATE_TRUNC('month', register_date) AS cohort_month
  FROM dim_member
  WHERE member_id IS NOT NULL
    AND LOWER(TRIM(member_id)) NOT IN ('', 'null')
    AND register_date <= (SELECT as_of_date FROM params)
),
order_months AS (
  SELECT DISTINCT
    member_id,
    DATE_TRUNC('month', biz_date) AS order_month
  FROM dwd_order
  WHERE order_status = 'COMPLETED'
    AND biz_date <= (SELECT as_of_date FROM params)
)
SELECT
  c.cohort_month,
  o.order_month,
  COUNT(DISTINCT c.member_id) AS cohort_size,
  COUNT(DISTINCT o.member_id) AS retained_members,
  COUNT(DISTINCT o.member_id) * 1.0 / NULLIF(COUNT(DISTINCT c.member_id), 0) AS retention_rate
FROM cohorts c
LEFT JOIN order_months o
  ON c.member_id = o.member_id
 AND o.order_month >= c.cohort_month
GROUP BY c.cohort_month, o.order_month;
```

---

## 05 · 沉睡会员与流失会员定义（拐点定标而非拍脑袋天数）

- **一句人话**：按顾客距离上一次买单隔了多少天，把人分成“还在常来（活跃）→ 有点冷淡（温冷）→ 快忘了你（沉睡）→ 彻底走掉（流失）”，用来决定什么时候该轻轻提醒、什么时候才掏大券。
- **推荐业务选项**：
  - **阈值怎么定**：不要拍脑袋抄别人家的“30 天沉睡、90 天流失”。拉出自家过去半年老客两单之间的间隔天数分布：比如 70% 的复购发生在 14 天内、85% 在 30 天内、超过 60 天几乎不再回来，那就把拐点定在 `14 / 30 / 60` 天（模拟示例）。
  - **配置外置**：把天数阈值存进独立参数表或配置文件，别写死在几十段报表 SQL 里。
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT
    DATE '2026-06-30' AS as_of_date,
    14 AS active_max_days,
    30 AS dormant_max_days,
    60 AS churn_days
),
last_buy AS (
  SELECT
    m.member_id,
    m.register_date,
    MAX(o.biz_date) AS last_order_date
  FROM dim_member m
  LEFT JOIN dwd_order o
    ON m.member_id = o.member_id
   AND o.order_status = 'COMPLETED'
   AND o.biz_date <= (SELECT as_of_date FROM params)
  WHERE m.member_id IS NOT NULL
    AND LOWER(TRIM(m.member_id)) NOT IN ('', 'null')
  GROUP BY m.member_id, m.register_date
)
SELECT
  l.member_id,
  CASE
    WHEN l.last_order_date IS NULL THEN 'REGISTERED_NO_ORDER'
    WHEN DATEDIFF(p.as_of_date, l.last_order_date) <= p.active_max_days THEN 'ACTIVE'
    WHEN DATEDIFF(p.as_of_date, l.last_order_date) <= p.dormant_max_days THEN 'COOLING'
    WHEN DATEDIFF(p.as_of_date, l.last_order_date) <= p.churn_days THEN 'DORMANT'
    ELSE 'CHURNED'
  END AS lifecycle_stage
FROM last_buy l
CROSS JOIN params p;
```

---

## 06 · RFM 分层选型（高低二分 8 类 vs 五分制 9 类）

- **一句人话**：用三个最朴素的标尺给买过单的会员贴标签——**R（最近多久没来）、F（来得勤不勤）、M（花得多不多）**，防止给天天来的铁粉瞎发大额召回券，也防止把高消费老客冷落走。
- **推荐业务选项（两套体系绝不可混对）**：
  - **方案 A · 高低二分 8 类（推荐初创起步、人手少、要立刻派活的团队）**：把 R、F、M 各自跟平均线/中位数比高低（`2 × 2 × 2 = 8` 类，如重要价值、重要挽留、一般发展等），店长和运营一眼看懂每类人配什么券。
  - **方案 B · 1~5 分五分制 9 类（推荐会员基数大、需要抓中间摇摆客群的中大型连锁）**：按分位数打 1~5 分后映射出包含“中等潜力/一般维持”的 9 类人群，分层更细腻，但绝不能拿 8 类的标签名字去硬套 9 类的报表人数。
- **标准通用 SQL 片段（高低二分 8 类快速起步版）**：

```sql
WITH params AS (
  SELECT DATE '2026-06-30' AS as_of_date
),
rfm_raw AS (
  SELECT
    o.member_id,
    DATEDIFF((SELECT as_of_date FROM params), MAX(o.biz_date)) AS r_days,
    COUNT(DISTINCT o.order_id) AS f_orders,
    SUM(o.pay_amount) AS m_amount
  FROM dwd_order o
  WHERE o.order_status = 'COMPLETED'
    AND o.biz_date <= (SELECT as_of_date FROM params)
    AND o.member_id IS NOT NULL
    AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
  GROUP BY o.member_id
),
med AS (
  SELECT
    AVG(r_days) AS avg_r,
    AVG(f_orders) AS avg_f,
    AVG(m_amount) AS avg_m
  FROM rfm_raw
)
SELECT
  r.member_id,
  r.r_days,
  r.f_orders,
  r.m_amount,
  CASE
    WHEN r.r_days <= m.avg_r AND r.f_orders >= m.avg_f AND r.m_amount >= m.avg_m THEN '重要价值会员'
    WHEN r.r_days >  m.avg_r AND r.f_orders >= m.avg_f AND r.m_amount >= m.avg_m THEN '重要挽留会员'
    WHEN r.r_days <= m.avg_r AND r.f_orders <  m.avg_f AND r.m_amount >= m.avg_m THEN '重要发展会员'
    WHEN r.r_days >  m.avg_r AND r.f_orders <  m.avg_f AND r.m_amount >= m.avg_m THEN '重要保持关注'
    WHEN r.r_days <= m.avg_r AND r.f_orders >= m.avg_f AND r.m_amount <  m.avg_m THEN '一般价值会员'
    WHEN r.r_days <= m.avg_r AND r.f_orders <  m.avg_f AND r.m_amount <  m.avg_m THEN '一般发展新客'
    WHEN r.r_days >  m.avg_r AND r.f_orders >= m.avg_f AND r.m_amount <  m.avg_m THEN '一般挽留熟客'
    ELSE '低频沉睡客群'
  END AS rfm_8_segment
FROM rfm_raw r
CROSS JOIN med m;
```

---

## 07 · 优惠券核销率与费效（核销关联销售额成本比）

- **一句人话**：发出去的券到底用掉了百分之几？每让利 1 块钱折扣，带回来的那几笔用券订单一共实收了多少钱？
- **推荐业务选项**：
  - **先锁批次和观察日**：拿“刚发出去 1 天的券”和“上个月已过期的券”比核销率必错；必须看同一发券批次在有效期内（且不晚于关账日 `as_of_date`）的真实核销。
  - **按券张数 vs 按领券人数**：一次性发 3 张券包时，“用掉至少 1 张的人数占比”高于“总券张数核销率”，汇报时必须标清是按张还是按人。
  - **一单多券防重算**：若一笔 50 元订单叠加用了 2 张券，算“核销关联订单实收额”时这 50 元只能算一次，否则总关联营收会超过门店真实总营收！
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-30' AS as_of_date
),
valid_coupon_order AS (
  SELECT
    c.template_id,
    c.coupon_id,
    c.order_id,
    c.discount_amount,
    o.pay_amount,
    ROW_NUMBER() OVER (
      PARTITION BY c.order_id
      ORDER BY c.discount_amount DESC, c.coupon_id ASC
    ) AS order_rn
  FROM dwd_coupon_event c
  JOIN dwd_order o
    ON c.order_id = o.order_id
   AND o.order_status = 'COMPLETED'
  CROSS JOIN params p
  WHERE c.redeem_date IS NOT NULL
    AND c.redeem_date BETWEEN c.issue_date AND COALESCE(c.expire_date, DATE '9999-12-31')
    AND c.redeem_date <= p.as_of_date
)
SELECT
  i.template_id,
  COUNT(DISTINCT i.coupon_id) AS issued_coupons,
  COUNT(DISTINCT v.coupon_id) AS redeemed_coupons,
  COUNT(DISTINCT v.coupon_id) * 1.0 / NULLIF(COUNT(DISTINCT i.coupon_id), 0) AS coupon_redemption_rate,
  SUM(COALESCE(v.discount_amount, 0)) AS total_discount_cost,
  SUM(CASE WHEN v.order_rn = 1 THEN v.pay_amount ELSE 0 END) AS attributed_order_sales,
  SUM(CASE WHEN v.order_rn = 1 THEN v.pay_amount ELSE 0 END)
    / NULLIF(SUM(COALESCE(v.discount_amount, 0)), 0) AS sales_to_cost_ratio
FROM dwd_coupon_event i
LEFT JOIN valid_coupon_order v ON i.coupon_id = v.coupon_id
WHERE i.issue_date <= (SELECT as_of_date FROM params)
GROUP BY i.template_id;
```

---

## 08 · 储值沉淀余额 vs 储值消费实耗占比

- **一句人话**：顾客充进卡里的 200 元只是“暂存在你这儿的预收款”，**只有顾客真正买单刷掉的那部分储值本金才算储值消费**；卡里还没花完的钱叫沉淀余额，绝不能当成门店已经赚到手的营收！
- **推荐业务选项**：
  - **四本账必须拆清**：① 本金充值 vs 赠送金（分列记账）；② **储值消费实耗占比** = 当期买单实际划扣的储值本金 ÷ 当期同口径消费总金额（混合支付订单只取储值划扣那一块，缺支付拆分明细表时宁可标“数据缺口”也别拿整单实付冒充）；③ **期末沉淀余额恒等式**：`期初余额 + 本期充值 + 消费退单返还 − 本期消费实耗 − 原路退卡 ± 调账 = 期末余额`；④ **加盟跨店充消清算**：A 店充值、B 店消费时，必须单列应结给 B 店的结算款与实际到账款。
- **标准通用 SQL 片段（支付分摊表算实耗占比）**：

```sql
WITH params AS (
  SELECT DATE '2026-06-01' AS start_date, DATE '2026-06-30' AS as_of_date
)
SELECT
  p.store_id,
  SUM(CASE WHEN p.pay_channel = 'STORED_VALUE_PRINCIPAL' THEN p.split_amount ELSE 0 END) AS stored_value_principal_used,
  SUM(p.split_amount) AS total_paid_sales,
  SUM(CASE WHEN p.pay_channel = 'STORED_VALUE_PRINCIPAL' THEN p.split_amount ELSE 0 END)
    / NULLIF(SUM(p.split_amount), 0) AS stored_value_consumption_share
FROM dwd_order_payment_split p
JOIN dwd_order o
  ON p.order_id = o.order_id
 AND o.order_status = 'COMPLETED'
CROSS JOIN params x
WHERE o.biz_date BETWEEN x.start_date AND x.as_of_date
GROUP BY p.store_id;
```

---

## 09 · 会员渗透率（会员销售额占比 vs 会员订单笔数占比）

- **一句人话**：门店今天收进来的 100 块钱（或 100 笔单子）里，有多少是**亮出会员身份买单**贡献的？
- **推荐业务选项**：
  - **两个占比一起看，诊断不同毛病**：
    - **会员订单笔数占比**（会员有效单数 ÷ 门店全部有效单数）：直接照出**收银台有没有开口引导扫码/小程序点单覆盖够不够**。
    - **会员销售额占比**（会员有效单实付额 ÷ 门店全部有效单实付额）：看高客单价大单是不是集中在老会员手里。
  - **分母铁律**：未识别出会员身份（`NULL`/空串/`'null'`）的散客有效订单必须留在分母总盘里，不能先筛掉散客再算占比！
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-01' AS start_date, DATE '2026-06-30' AS as_of_date
)
SELECT
  o.store_id,
  COUNT(DISTINCT CASE
    WHEN o.member_id IS NOT NULL AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
    THEN o.order_id END) * 1.0 / NULLIF(COUNT(DISTINCT o.order_id), 0) AS member_order_penetration,
  SUM(CASE
    WHEN o.member_id IS NOT NULL AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
    THEN o.pay_amount ELSE 0 END) / NULLIF(SUM(o.pay_amount), 0) AS member_sales_penetration
FROM dwd_order o
CROSS JOIN params p
WHERE o.order_status = 'COMPLETED'
  AND o.biz_date BETWEEN p.start_date AND p.as_of_date
GROUP BY o.store_id;
```

---

## 10 · 会员客单价对比（会员 AC vs 非会员散客 AC）

- **一句人话**：会员平均买一单花多少钱，散客平均买一单花多少钱？用来检验会员权益、满减门槛和储值是不是真让会员每单多点了一样东西。
- **推荐业务选项**：
  - **头号大坑（一单多行未去重）**：如果底表是“订单商品明细表”（一单买 3 杯奶茶占 3 行），分母写成 `COUNT(order_id)` 会把客单价硬生生除小 3 倍！**分母永远必须写 `COUNT(DISTINCT order_id)`**。
  - **含税/去税与实付统一**：会员与散客必须同时用“顾客实付净额”或同时用“去税营收”，不在同一张对比表里一边算原价一边算实付。
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-01' AS start_date, DATE '2026-06-30' AS as_of_date
),
order_level AS (
  SELECT
    o.order_id,
    CASE
      WHEN o.member_id IS NOT NULL AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
      THEN 'MEMBER'
      ELSE 'NON_MEMBER'
    END AS customer_group,
    SUM(o.pay_amount) AS order_pay_amount
  FROM dwd_order o
  CROSS JOIN params p
  WHERE o.order_status = 'COMPLETED'
    AND o.biz_date BETWEEN p.start_date AND p.as_of_date
  GROUP BY
    o.order_id,
    CASE
      WHEN o.member_id IS NOT NULL AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
      THEN 'MEMBER'
      ELSE 'NON_MEMBER'
    END
)
SELECT
  customer_group,
  COUNT(DISTINCT order_id) AS order_cnt,
  ROUND(SUM(order_pay_amount) / NULLIF(COUNT(DISTINCT order_id), 0), 2) AS avg_order_value
FROM order_level
GROUP BY customer_group;
```

---

## 11 · 外卖转堂食渠道迁移率（两段不重叠时间窗）

- **一句人话**：以前只点高抽佣外卖的老熟客，经过包裹卡、小程序到店专享券引导后，有多少人在最近一个月**亲自走进门店堂食或自提了**？
- **推荐业务选项**：
  - **时间窗绝不重叠**：固定以快照日 `T` 切两段——前序基线期 `[T-89, T-30]`（前 60 天）与近期观察期 `[T-29, T]`（近 30 天）。
  - **分子分母**：分母 = 前 60 天只有外卖有效单（堂食单 = 0）的有效会员数；分子 = 这批人里在近 30 天至少产生 1 笔到店（堂食/小程序到店自取）有效单的人数。
- **标准通用 SQL 片段**：

```sql
WITH params AS (
  SELECT DATE '2026-06-30' AS as_of_date
),
channel_agg AS (
  SELECT
    o.member_id,
    COUNT(DISTINCT CASE
      WHEN o.biz_date BETWEEN DATE_SUB(p.as_of_date, 89) AND DATE_SUB(p.as_of_date, 30)
       AND o.biz_channel = 'DELIVERY' THEN o.order_id END) AS prior_60d_delivery,
    COUNT(DISTINCT CASE
      WHEN o.biz_date BETWEEN DATE_SUB(p.as_of_date, 89) AND DATE_SUB(p.as_of_date, 30)
       AND o.biz_channel = 'DINE_IN'  THEN o.order_id END) AS prior_60d_dinein,
    COUNT(DISTINCT CASE
      WHEN o.biz_date BETWEEN DATE_SUB(p.as_of_date, 29) AND p.as_of_date
       AND o.biz_channel = 'DINE_IN'  THEN o.order_id END) AS recent_30d_dinein
  FROM dwd_order o
  CROSS JOIN params p
  WHERE o.order_status = 'COMPLETED'
    AND o.biz_date BETWEEN DATE_SUB(p.as_of_date, 89) AND p.as_of_date
    AND o.member_id IS NOT NULL
    AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
  GROUP BY o.member_id
)
SELECT
  COUNT(CASE WHEN prior_60d_delivery > 0 AND prior_60d_dinein = 0 THEN 1 END) AS prior_pure_delivery_members,
  COUNT(CASE WHEN prior_60d_delivery > 0 AND prior_60d_dinein = 0 AND recent_30d_dinein > 0 THEN 1 END) AS migrated_to_store_members,
  COUNT(CASE WHEN prior_60d_delivery > 0 AND prior_60d_dinein = 0 AND recent_30d_dinein > 0 THEN 1 END) * 1.0
    / NULLIF(COUNT(CASE WHEN prior_60d_delivery > 0 AND prior_60d_dinein = 0 THEN 1 END), 0) AS delivery_to_store_migration_rate
FROM channel_agg;
```

---

## 12 · 营销归因与“无对照组禁称增量 ROI”红线

- **一句人话**：给老客发了一条企微消息，3 天后他来买了一碗面——这只证明“发消息和来买单在时间上挨着”，**不代表你不发消息他就一定不来吃这碗面**！
- **两条不可退让的铁律**：
  1. **订单唯一归因（防多头抢功）**：同一顾客一周收了 3 条推送后买了 1 单，这笔订单只能归给下单前规定窗口（如 0~7 天）内**最近的那 1 次有效发送**（`ROW_NUMBER() = 1`），绝不允许三条消息各记一遍业绩。
  2. **无对照组只报“关联销售额”，增量 ROI 留 `NULL`**：除非你在同一批目标人群里随机留出 `5%~10%` 不发消息、不发券的**免打扰对照组（holdout）**，并用 `（实验组人均净实收 − 对照组人均净实收）× 实验组人数` 算出了真实多赚的钱，否则汇报口径一律叫**“触达后 7 日关联销售额 / 收入费用比”**，严禁对老板宣称“本次活动净增营收 X 万、增量投产比 1:15”！
- **标准通用 SQL 片段（7 日最近一次触达订单唯一归因桥）**：

```sql
WITH params AS (
  SELECT DATE '2026-06-30' AS as_of_date
),
matched AS (
  SELECT
    o.order_id,
    o.member_id,
    o.biz_date AS order_date,
    o.pay_amount,
    t.touch_id,
    t.campaign_id,
    t.touch_time,
    ROW_NUMBER() OVER (
      PARTITION BY o.order_id
      ORDER BY t.touch_time DESC, t.touch_id DESC
    ) AS rn
  FROM dwd_order o
  JOIN dwd_member_touch t
    ON o.member_id = t.member_id
  CROSS JOIN params p
  WHERE o.order_status = 'COMPLETED'
    AND t.send_status = 'SENT'
    AND o.biz_date <= p.as_of_date
    AND t.biz_date <= p.as_of_date
    AND o.order_time >= t.touch_time
    AND o.order_time <  t.touch_time + INTERVAL '8' DAY
    AND o.member_id IS NOT NULL
    AND LOWER(TRIM(o.member_id)) NOT IN ('', 'null')
)
SELECT
  campaign_id,
  COUNT(DISTINCT order_id) AS touch_associated_orders,
  SUM(pay_amount) AS touch_associated_sales,
  CAST(NULL AS DECIMAL(18, 2)) AS incremental_sales_without_holdout,
  CAST(NULL AS DECIMAL(18, 4)) AS incremental_roi_without_holdout
FROM matched
WHERE rn = 1
GROUP BY campaign_id;
```
