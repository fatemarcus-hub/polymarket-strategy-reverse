---
name: polymarket-strategy-reverse
description: Polymarket 地址策略逆向分析工具。输入任意 0x 地址，深度分析其完整交易记录，逆向推导真实交易策略：入场时机、赔率偏好、方向判断逻辑、对冲行为、期望值精算。适用于识别「真正预测方向」vs「套利/做市」型交易者，并评估策略可复现性。
allowed-tools: Bash(curl:*) Bash(python3:*) Read Write Edit
metadata: {"version":"1.0.0","openclaw":{"skillKey":"polymarket-strategy-reverse","requires":{"anyBins":["curl","python3"]}}}
---

# Polymarket 策略逆向分析

对任意 Polymarket 地址进行深度策略解构。不只是"他赚了多少"，而是"他**怎么**赚的、什么时候进场、普通人能不能复现"。

## 触发条件

用户提供 Polymarket 地址（0x 格式）并希望：
- 分析该地址的交易策略
- 逆向推导其入场逻辑
- 评估策略可复现性
- 判断该地址是"真正的预测者"还是"套利机器"

## 支持的市场类型

本 Skill 适用于所有 Polymarket 市场，**不局限于短期加密货币涨跌**：

| 市场类型 | 入场时机维度 | 特殊分析重点 |
|---------|------------|------------|
| 加密货币短期（5min/1h）| 距结算秒数（slug 含时间戳，+窗口长度） | 赔率成形速度、临结算锁仓行为 |
| 加密货币中长期 | 距结算天数（Gamma API 获取结算日） | 加仓节奏、事件驱动入场 |
| 政治选举 / 宏观事件 | 距结算天数 | 长周期布局、赔率漂移利用 |
| 体育赛事 | 赛前 X 天入场 | 冷门博弈 vs 强共识跟随 |
| 任意预测市场 | 自动识别 | PnL 来源、Brier Score、策略类型 |

**时间戳适配规则：**
- 短期市场（slug 格式含 unix 时间戳，如 `btc-updown-5m-{ts}`）：结算时间 = slug 末尾时间戳 + 窗口秒数（5min=300s，1h=3600s）
- 长期市场：通过 `gamma-api.polymarket.com/events?slug={slug}` 获取 `endDate` 字段作为结算时间

---

## 数据采集

### Step 1：基础信息

```bash
ADDRESS="<0x地址>"
# PnL 总览
curl -s "https://lb-api.polymarket.com/profit?window=all&address=${ADDRESS}"
curl -s "https://lb-api.polymarket.com/profit?window=7d&address=${ADDRESS}"
curl -s "https://lb-api.polymarket.com/profit?window=30d&address=${ADDRESS}"
```

### Step 2：拉取全量 Positions

```python
import urllib.request, json, time

address = "<ADDRESS>"
headers = {"User-Agent": "Mozilla/5.0 (compatible; polymarket-analysis/1.0)"}
all_positions = []
offset = 0
while True:
    url = f"https://data-api.polymarket.com/positions?user={address}&sizeThreshold=0&limit=100&offset={offset}"
    req = urllib.request.Request(url, headers=headers)
    with urllib.request.urlopen(req) as r:
        batch = json.loads(r.read())
    all_positions.extend(batch)
    if len(batch) < 100:
        break
    offset += 100
    time.sleep(0.3)
```

### Step 3：拉取全量 Activity（分页到底，必须完整）

```python
all_activity = []
end_ts = None
page = 0
while True:
    url = f"https://data-api.polymarket.com/activity?user={address}&limit=500"
    if end_ts:
        url += f"&end={end_ts}"
    req = urllib.request.Request(url, headers=headers)
    with urllib.request.urlopen(req) as r:
        batch = json.loads(r.read())
    if not batch:
        break
    all_activity.extend(batch)
    page += 1
    print(f"拉取中... 第{page}页, 共{len(all_activity)}条", flush=True)
    if len(batch) < 500:
        break
    end_ts = batch[-1]["timestamp"]
    time.sleep(0.4)
```

> ⚠️ 大账户可能有 10万+ 条记录，需要耐心等待完整拉取。拉取过程中向用户展示进度。

---

## 分析流程（数据拉完后依次执行）

### Phase 1：基础画像 + 策略类型初判

```python
from collections import Counter, defaultdict
import statistics

# 1. Activity 类型分布
type_count = Counter(a["type"] for a in all_activity)
type_vol = defaultdict(float)
for a in all_activity:
    type_vol[a["type"]] += float(a.get("usdcSize", 0) or 0)

# 2. 市场分布
all_slugs = Counter(a.get("slug", "") for a in all_activity)
updown_slugs = {k for k in all_slugs if "updown" in k}
btc5m_slugs = {k for k in all_slugs if "btc-updown-5m" in k}

# 3. 关键指标
total_trade_vol = type_vol["TRADE"]
total_redeem_vol = type_vol["REDEEM"]
total_merge_vol = type_vol["MERGE"]
merge_ratio = total_merge_vol / total_trade_vol if total_trade_vol > 0 else 0

# 4. 策略初判逻辑
# MERGE 占比 > 5% → 套利/做市型，不是纯方向预测者
# 每个市场下注次数中位数 > 20 → 高频套利
# 双向下注窗口 > 60% → 对冲型做市
```

**策略类型判断标准：**

| 特征 | 判断 |
|------|------|
| MERGE 占 TRADE 量 > 5% | SPLIT/MERGE 套利型 |
| 每窗口下注中位数 > 10次 | 高频做市型 |
| 双向下注窗口 > 60% | 对冲做市型 |
| 单方向下注 > 90% + 高赔率入场 | 方向预测型 ✅ |
| 低赔率逆势下注为主 | 逆势博弈型 |

---

### Phase 2：入场时机精析（核心分析）

> **关键原理**：`btc-updown-5m` 类市场的 slug 末尾时间戳是**开盘时间**，结算时间 = 开盘时间 + 300秒

```python
def get_settle_time(slug):
    """slug 格式: btc-updown-5m-{open_unix_ts}，结算 = open_ts + 300"""
    try:
        return int(slug.split("-")[-1]) + 300
    except:
        return None

records = []
for slug, ts_list in slug_trades.items():
    settle_ts = get_settle_time(slug)
    if not settle_ts:
        continue
    won = redeems_map.get(slug, 0) > 0
    for t in ts_list:
        trade_ts = int(t.get("timestamp", 0))
        secs_before_settle = settle_ts - trade_ts   # 结算前多少秒买入（正数=结算前）
        secs_after_open = trade_ts - (settle_ts - 300)  # 开盘后多少秒买入
        records.append({
            "sbs": secs_before_settle,
            "sao": secs_after_open,
            "price": float(t.get("price", 0)),
            "size": float(t.get("usdcSize", 0)),
            "outcome": t.get("outcome", ""),
            "won": won,
            "slug": slug,
        })
```

**入场时间分段统计（必须输出）：**

| 时间段 | 说明 | 预期特征 |
|--------|------|---------|
| 结算后（sbs < 0） | 异常，可忽略 | — |
| 0-30s | 最后冲刺 | 赔率已极度锁定，胜率最高但量少 |
| 30-60s | 尾盘 | 高确定性窗口 |
| **1-2min** | **核心入场窗口** | 优质策略的主战场 |
| 2-3min | 中期确认 | 赔率初步成形 |
| 3-5min | 开盘即买 | 赔率未形成，胜率通常<40% |

**每个时间段必须输出：**
- 下注次数和占比
- 市场级别胜率
- 平均入场价（赔率）
- 理论期望值 = 胜率 × (1/均价) - 1
- 扣手续费后期望（手续费约 2%）

---

### Phase 3：双向下注 & 方向反转分析

```python
# 分析每个市场窗口：单方向 vs 双向 vs 方向反转
for slug, ts_list in slug_trades.items():
    outcomes = [t.get("outcome", "") for t in sorted(ts_list, key=lambda x: x["timestamp"])]
    has_both = "Up" in outcomes and "Down" in outcomes
    has_flip = any(outcomes[i] != outcomes[i-1] for i in range(1, len(outcomes)) if outcomes[i] and outcomes[i-1])
```

**方向反转识别：**
- 先押高赔率方向（均价 > 0.75）
- 后来赔率下跌，转而买入对立面（均价 < 0.60）
- 本质是：**浮盈锁仓**，用便宜票对冲风险

**必须输出：**
- 纯单方向窗口数 & 胜率
- 双向下注窗口数 & 胜率
- 方向反转窗口数 & 胜率
- 反转前均价 vs 反转后均价（验证是否在赔率崩塌时反转）

---

### Phase 4：赔率偏好 & 期望值精算

```python
# 赔率区间分布
buckets = {">0.90": 0, "0.80-0.90": 0, "0.70-0.80": 0, "0.60-0.70": 0, "0.50-0.60": 0, "<0.50": 0}

# 各区间胜率 & 期望值
# 期望值公式：EV = win_rate × (1 / avg_price) - 1
# 注意：这是每投入 1 USDC 的毛期望，扣除 2% 手续费得净期望
```

**必须识别的模式：**
- **高赔率跟随型**（均价 > 0.80）：跟市场强共识，胜率高但赔率低
- **低赔率逆势型**（均价 < 0.40）：博冷门翻盘，高风险高回报
- **全赔率均匀型**：做市商特征，不做方向判断

---

### Phase 5：PnL 来源拆解

```python
# 精确拆解 PnL 来源
total_buy = sum(float(a.get("usdcSize", 0)) for a in all_activity if a["type"] == "TRADE")
total_redeem = sum(float(a.get("usdcSize", 0)) for a in all_activity if a["type"] == "REDEEM")
total_merge = sum(float(a.get("usdcSize", 0)) for a in all_activity if a["type"] == "MERGE")
total_referral = sum(float(a.get("usdcSize", 0)) for a in all_activity if a["type"] == "REFERRAL_REWARD")

# 方向交易净盈亏
direction_pnl = total_redeem - total_buy
# MERGE 套利收益
merge_pnl = total_merge  # MERGE 本身是把 YES+NO 合回 USDC，是纯收益
# 总 PnL（对应 lb-api）
estimated_total = direction_pnl + merge_pnl + total_referral
```

**PnL 来源判断：**
- `merge_pnl` 占大头 → 套利型，方向预测能力存疑
- `direction_pnl` 为正 → 真实方向判断盈利
- 两者都有 → 混合型，需要看占比

---

### Phase 6：Brier Score（预测准确度）

```python
# 仅用 settled positions（redeemable=True）
settled = [p for p in all_positions if p.get("redeemable")]

brier_scores = []
for p in settled:
    forecast = float(p.get("avgPrice", 0))  # 入场价 = 隐含概率
    actual = 1 if float(p.get("currentValue", 0)) > 0 else 0
    brier_scores.append((forecast - actual) ** 2)

brier = sum(brier_scores) / len(brier_scores) if brier_scores else None
```

| Brier Score | 评级 | 含义 |
|-------------|------|------|
| 0.00-0.10 | Excellent | 顶级预测者 |
| 0.10-0.15 | Good | 显著优于随机 |
| 0.15-0.20 | Average | 有一定技巧 |
| 0.20-0.25 | Poor | 接近随机 |
| 0.25+ | No skill | 不如掷硬币 |

> ⚠️ SPLIT 仓位（两边都买）需排除在外，否则会污染 Brier Score。

---

## 输出格式

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  策略逆向分析报告: {ADDRESS_SHORT}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 基础画像
  地址:      {ADDRESS}
  用户名:    {username}
  总 PnL:    ${total_pnl}（7d: ${pnl_7d} | 30d: ${pnl_30d}）
  活跃时间:  {start_date} 至 {end_date}（{days}天）
  总交易数:  {trade_count} 笔 | 总市场数: {unique_markets}
  主要市场:  {top_market_type}（占 {pct}%）

💡 策略类型判断
  类型:   {strategy_type}
  PnL来源: 方向盈亏 ${direction_pnl} | MERGE套利 ${merge_pnl} | 推荐 ${referral}
  说明:   {1-2句策略核心逻辑解释}

⏱️ 入场时机分析
  | 时间段        | 下注数 | 占比  | 胜率  | 均入场价 | 净期望(扣费) |
  |--------------|--------|-------|-------|---------|------------|
  | 0-30s（尾盘）| xxx    | x.x%  | xx.x% | 0.xxxx  | +x.xx%     |
  | 30-60s       | xxx    | x.x%  | xx.x% | 0.xxxx  | +x.xx%     |
  | 1-2min ⭐    | xxx    | x.x%  | xx.x% | 0.xxxx  | +x.xx%     |
  | 2-3min       | xxx    | x.x%  | xx.x% | 0.xxxx  | +x.xx%     |
  | 3-5min       | xxx    | x.x%  | xx.x% | 0.xxxx  | -x.xx%     |
  ⭐ = 主力入场窗口

🎯 方向行为分析
  单方向窗口:   {single}个, 胜率 {wr}%
  双向下注窗口: {both}个, 胜率 {wr}%
  方向反转窗口: {flip}个, 胜率 {wr}%
  反转特征: 反转前均价 {price_before} → 反转后均价 {price_after}
  解读: {反转行为的意义，如"赔率崩塌时转向买对立面锁仓"}

📈 赔率偏好
  | 赔率区间  | 下注数 | 占比  | 胜率  | 净期望 |
  |---------|--------|-------|-------|-------|
  | >0.90   | xxx    | x.x%  | xx.x% | ±x.xx%|
  | 0.80-0.90| xxx   | x.x%  | xx.x% | ±x.xx%|
  | 0.70-0.80| xxx   | x.x%  | xx.x% | ±x.xx%|
  | <0.50   | xxx    | x.x%  | xx.x% | ±x.xx%|

🎓 Brier Score（预测准确度）
  评分: {score}（{rating}）
  基于: {count} 个已结算市场
  {校准表，如果settled >= 20}

🔑 策略逆向推导
  核心逻辑:
    {用2-4句话描述该地址背后的完整策略逻辑}
    - 何时入场？（时间窗口）
    - 如何判断方向？（赔率阈值/信号）
    - 如何管理风险？（对冲/反转行为）
    - 主要盈利来源？（方向/套利/做市）

🚦 普通人可复现性评估
  复现难度: {简单/中等/困难/极难}
  复现路径:
    1. {步骤一}
    2. {步骤二}
    3. ...
  核心挑战:
    - {挑战1：例如时机窗口太窄需要程序化}
    - {挑战2：例如手续费侵蚀边际期望}
    - {挑战3：例如规模化后赔率被推高}
  信号价值: {高/中/低} — {是否值得作为跟单参考及原因}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Generated: {timestamp} | Data: Polymarket Public APIs
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 注意事项

### 时间戳解析
- `btc-updown-5m-{ts}` 中的 `{ts}` 是**开盘时间**（非结算时间）
- 结算时间 = 开盘时间 + 300 秒
- `trade.timestamp` 是交易发生时间（Unix 秒）
- `secs_before_settle = (open_ts + 300) - trade_ts`（正数=结算前买入）

### 数据限制
- `positions` API 只保留近期数据，已清空的历史仓位不在其中
- `activity` 是完整历史，用它精算 PnL 更准确
- lb-api 的 PnL 包含 open positions 的未实现盈亏，与 activity 精算可能有差异
- Brier Score 样本过少（<10个 settled）时不输出，注明"数据不足"

### API 403 处理
- 所有请求必须携带 `User-Agent: Mozilla/5.0 (compatible; polymarket-analysis/1.0)`
- 遇到限流（429）等待 2 秒后重试

### 策略类型判断优先级
1. **先看 MERGE 占比**：> 5% 则优先判断为套利型，方向分析降优先级
2. **再看双向下注比例**：> 60% 则判断为做市型
3. **最后看入场时机**：主力在 1-2min 窗口、高赔率入场 → 方向确认型
4. **Brier Score 是最终裁判**：高 PnL + 好 Brier = 真预测者；高 PnL + 差 Brier = 套利者

### 期望值计算公式
```
每笔毛期望 = 胜率 × (1 / 均入场价) - 1
净期望 = 毛期望 - 0.02（手续费）
正值 = 正期望策略；负值 = 长期亏损
```
