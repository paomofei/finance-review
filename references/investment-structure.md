# Investment structure module

## Purpose

Assess whether current investments fit the job assigned to each pool of money. Do not judge a product as good or bad in isolation, and do not use recent performance as the main standard.

## Minimum required facts

Ask only for missing facts that affect the conclusion:

- holding or product nickname, product type, amount/market value, currency
- user's intended purpose for the money
- expected time to use the money
- liquidity or lock-up rules if known
- fees/costs if known
- risk tolerance: maximum tolerable drawdown or likely behavior during market decline

If holdings include mutual funds, ETFs, index funds, bond funds, money-market funds, QDII, FOF, target-date funds, fund managers, or fund reports, also consult `fund-etf-fit.md`.

## Core principle

First assign each holding to a money-purpose bucket, then evaluate product fit.

| Bucket | Use case | Fit standard | Red flags |
|---|---|---|---|
| 活钱 | daily spending, emergency reserve, known spending within 12 months | low volatility, easy access, clear currency | locked products, equity/thematic exposure, unclear redemption |
| 近期目标钱 | fixed 0-1 year goal | capital stability and liquidity matter more than return | large drawdown risk, redemption delay, wrong currency |
| 中期目标钱 | 1-3 year goal | moderate volatility only if goal is flexible | high equity weight, sector/theme concentration, long lock-up |
| 长期投资钱 | 3-5+ year growth money | diversified growth exposure, controlled cost, rebalancing discipline | short-term trading, no target role, excessive concentration |
| 投机/尝试仓 | single stock, sector/theme, crypto, leverage, complex products | small and loss-tolerant, no impact on core goals | funded by emergency/goal money, user cannot explain downside |
| 待确认 | purpose unclear | do not judge suitability yet | no target date or use case |

## Main assessment dimensions

Use this table as the main evaluation standard.

| Dimension | What to assess | Judgment labels |
|---|---|---|
| Purpose fit | Whether each holding has a clear job and bucket | 匹配 / 部分错配 / 明显错配 / 待确认 |
| Time horizon | Product volatility/lock-up vs expected use date | 匹配 / 偏长或偏波动 / 高风险错配 / 待确认 |
| Asset mix | Cash, deposits, bonds, funds, ETFs, stocks, property, alternatives, insurance-linked investments | 平衡 / 偏激进 / 偏保守 / 失衡 / 待确认 |
| Concentration | Single product, issuer, manager, stock, sector, country, currency, employer stock, property | 可控 / 偏集中 / 高集中 / 底层不明 |
| Liquidity | Redemption time, lock-up, surrender cost, marketability, price impact | 充足 / 偏紧 / 不足 / 待确认 |
| Currency match | Income, liabilities, future spending, asset currency, underlying exposure | 匹配 / 部分错配 / 明显错配 / 待确认 |
| Cost | Management fee, sales load, platform/wrap fee, redemption fee, embedded insurance cost | 清晰可接受 / 偏高需比较 / 层层叠加或不透明 / 未提供 |
| Overlap | Similar funds, same index, same sector, same top holdings, same manager/style | 有效分散 / 表面分散 / 高度重叠 / 无法判断 |
| Complexity | Whether user understands underlying assets, return source, worst case, exit rules | 可理解 / 需拆解 / 高复杂 / 资料不足 |
| Behavior discipline | Whether allocation is rule-based or driven by recent performance/emotion | 有规则 / 模糊 / 情绪化 / 无法判断 |

## Structure-first judgment rules

- Short-term or emergency money in high-volatility or locked products is a high-impact mismatch.
- Long-term money held only in low-return cash-like assets may be conservative mismatch, but judge against user goals and risk tolerance.
- Multiple products are not automatically diversified; check underlying exposure before calling a portfolio diversified.
- Different currencies should be listed separately unless the user provides an exchange-rate date or asks for conversion.
- For fund-heavy portfolios, use `fund-etf-fit.md` as an add-on. Keep the final conclusion about portfolio fit, not fund picking.

## Output structure

Use this table for investment reviews:

| Dimension | Judgment | Evidence | Impact | Confidence | Next check |
|---|---|---|---|---|---|

For fund-heavy portfolios, add the summary table from `fund-etf-fit.md`.

## Language guardrails

Say `可能不匹配`, `需要确认`, `可选优化方向`. Do not say `必须买`, `必须卖`, or recommend a named replacement product. If the user asks which fund to choose, answer with criteria, trade-offs, and needed evidence.
