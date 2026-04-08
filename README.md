# polymarket-strategy-reverse

**Polymarket 地址策略逆向分析 Skill**

> 不只是"他赚了多少"，而是"他**怎么**赚的、什么时候进场、普通人能不能复现"

## 功能

对任意 Polymarket 地址进行深度策略解构，输出：

- 📊 **基础画像** — PnL、活跃时间、市场分布
- 💡 **策略类型判断** — 方向预测 / SPLIT套利 / 高频做市 / 逆势博弈
- ⏱️ **入场时机精析** — 精确到秒，覆盖 5 个时间段，含期望值计算
- 🎯 **方向行为分析** — 单向/双向/反转对冲识别
- 📈 **赔率偏好分布** — 各区间胜率 & 净期望
- 💰 **PnL 来源拆解** — 方向盈亏 vs MERGE套利分开核算
- 🎓 **Brier Score** — 预测准确度评分（区分"赚钱的人"和"预测准的人"）
- 🚦 **可复现性评估** — 策略路径 + 核心挑战 + 信号价值判断

## 安装

**OpenClaw：**
```bash
cp -R skills/polymarket-strategy-reverse ~/.openclaw/workspace/<your-agent>/.agents/skills/
```

**Claude Code：**
```bash
cp -R skills/polymarket-strategy-reverse ~/.claude/skills/
```

## 使用

安装后，直接告诉你的 AI：

```
分析这个 Polymarket 地址的交易策略：0xaa2cf90111d0d5b7fa48e13d0273f8be0868c3b0
```

AI 会自动拉取全量数据（大账户需要几分钟）并输出完整策略分析报告。

## 核心技术点

- **全量 Activity 分页**：自动翻页到底，支持 10万+ 条记录账户
- **时间戳修正**：`btc-updown-5m` slug 末尾是开盘时间，结算时间需 +300s
- **方向反转识别**：识别"高赔率入场 → 赔率崩塌 → 反转买对面锁仓"的对冲行为
- **期望值精算**：每个时间段独立计算，扣除 2% 手续费后的真实 edge
- **套利识别**：通过 MERGE 操作量判断是否为 SPLIT/MERGE 套利型账户

## 数据来源

全部使用 Polymarket 公开 API，无需任何 API Key：

| API | 用途 |
|-----|------|
| `lb-api.polymarket.com` | PnL、排行榜 |
| `data-api.polymarket.com` | 持仓、交易记录 |

## 兼容性

- ✅ OpenClaw
- ✅ Claude Code  
- ✅ 任何支持 Bash 和 Python3 的 AI Agent

## 作者

基于真实 Polymarket 地址分析实践，由链上数据逆向工程方法论沉淀而成。

> 分析的越多，模式越清晰。

## License

MIT
