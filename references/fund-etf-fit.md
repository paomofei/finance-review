# Fund and ETF fit add-on

## Purpose

Use this add-on only after the investment structure module identifies fund, ETF, QDII, bond fund, money-market fund, FOF, target-date fund, industry/theme fund, newly launched fund, or fund-manager-specific holdings. The goal is not to pick the best fund. The goal is to decide whether each fund plays the right role inside the user's investment structure.

## Boundary

Do not turn the answer into fund recommendation, fund ranking, buy/sell instruction, or same-manager product selection. Avoid definitive labels such as `好基金`, `差基金`, `该买`, `该卖`, `优先选这只`. Prefer `角色匹配`, `证据不足`, `需观察`, `可能重叠`, `可能超出风险承受`.

If the user's real task is deep single-fund analysis, fund-manager due diligence, or choosing between specific funds, stop this add-on after listing structure-relevant issues and route to a dedicated fund-analysis workflow when available.

## Three-gate review, adapted from fund-analysis practice

Use the three gates as quality-control questions, not as a trading signal.

| Gate | Core question | Evidence to look for | Structure-fit interpretation |
|---|---|---|---|
| 懂不懂 | Does the user understand what the fund owns, how it invests, and what benchmark it should be compared with? | fund type, mandate, benchmark, index methodology, manager style, sector/region exposure | If unclear, classify as `高复杂/资料不足`; do not judge fit strongly |
| 好不好 | Is there evidence that the strategy, manager, or index exposure has been executed consistently? | long-term relative performance, drawdown, volatility, tracking error, manager tenure, style consistency, fund reports | Use as support for `稳定/漂移风险/资料不足`, not as prediction |
| 贵不贵 | Are valuation, costs, and current exposure reasonable for the fund's role and the user's horizon? | fee stack, index/sector valuation if available, premium/discount, trading spread, high-fee layers, extreme sector valuation | Use to flag `成本偏高`, `入场时点风险`, or `需要观察`, but do not time the market |

If any gate lacks evidence, mark confidence as low or medium. Do not fill gaps by guessing.

## Fund type routing

| Fund type | Extra checks | Main red flags |
|---|---|---|
| Passive ETF / index fund | benchmark clarity, expense ratio, tracking error, AUM, trading volume, bid-ask spread, premium/discount | high fee for simple exposure, poor liquidity, large tracking error, duplicate index exposure |
| Active equity / mixed fund | manager tenure, stated style, holdings vs stated style, benchmark-relative return, drawdown, turnover, capacity | manager change, style drift, excessive turnover, performance explained only by one market style |
| Industry/theme fund | whether user is buying industry beta or manager alpha, sector cycle/valuation, sector purity, manager-industry fit, concentration | bought because recent sector rose, industry valuation extreme, manager lacks sector depth, position too large for satellite role |
| QDII / overseas fund | underlying market exposure, currency risk, local tax/account fit, higher fee layers, redemption delay | user ignores FX risk, goal currency mismatch, unclear overseas benchmark, delayed liquidity |
| Bond / money-market fund | credit quality, duration, yield source, liquidity, redemption rules, interest-rate sensitivity | chasing high yield without credit risk awareness, long duration used for short-term money |
| FOF / target-date / pension fund | asset allocation glidepath, underlying overlap, double-layer fees, rebalancing rules | opaque underlying holdings, expensive layers, mismatch with user's target date |
| Newly launched fund | contract/mandate, benchmark, manager history, company capability, first quarterly report timing | no holdings/history yet but strong conclusion given, manager ability cannot transfer, marketing replaces evidence |

## Evidence dimensions

Use these dimensions only when data is supplied by the user or can be reliably read from documents.

| Dimension | What to evaluate | Useful evidence | Output label |
|---|---|---|---|
| Portfolio role | core, satellite/theme, cash-like, bond/stability, income, target-date, speculation | user goal, holding weight, product type | role clear / role unclear / role mismatch |
| Strategy clarity | what it invests in and how it seeks return | contract, factsheet, annual/semiannual/quarterly report | clear / vague / inconsistent |
| Benchmark fit | whether the right benchmark/category is used | stated benchmark, index rules, peer category | appropriate / questionable / missing |
| Underlying exposure | asset class, region, sector, market cap, credit quality, duration, currency, top holdings | holdings report, top 10 holdings, allocation tables | diversified / narrow / concentrated / unknown |
| Performance evidence | long-term return, benchmark-relative return, drawdown, volatility | 3-5 year history, full-cycle data, benchmark comparison | supportive / mixed / weak / insufficient |
| Risk-adjusted evidence | Sharpe, Calmar, information ratio, downside risk if provided | risk tables, third-party data, user-provided metrics | efficient / average / weak / not available |
| Manager/process | manager tenure, style drift, turnover, investment commentary, manager change | fund report, manager history, turnover | stable / drift risk / manager risk / unknown |
| Cost stack | management, custody, sales load, redemption, platform, acquired fund fees, insurance-account fees | prospectus, fee table, platform screenshot | clear / costly / layered / unknown |
| Size and liquidity | AUM, ETF volume, spread, premium/discount, redemption rules, closure risk | factsheet, exchange data, platform rules | liquid / watch / constrained / unknown |
| Portfolio overlap | same benchmark, same sector, same top holdings, same manager/style | top holdings, categories, manager list | effective / surface diversification / high overlap / unknown |
| Monitoring trigger | what would require re-check | manager change, benchmark change, style drift, scale shock, fee change, repeated underperformance | defined / missing |

## Specific checks borrowed from fund due-diligence practice

### Same-manager multi-fund comparison

If several holdings share the same fund manager, first check whether they are effectively clone funds. Compare top holdings, mandate, benchmark, fees, and manager tenure. If top holdings or exposure are highly similar, prefer the conclusion `高度重叠，需确认是否保留多个同类角色`, not `choose this one`.

### Industry or theme fund

Treat most industry/theme funds as satellite or speculation unless the user explicitly makes them a long-term core allocation with high risk capacity. Check: sector concentration, industry cycle/valuation evidence, manager's industry fit, sector purity, and whether the holding size can survive a 30-50% drawdown without damaging core goals.

### ETF and index fund

For simple beta exposure, cost, tracking efficiency, liquidity, and duplication matter more than manager story. Red flags: high expense ratio for a plain index, low trading volume, wide spread, large tracking error, or many ETFs tracking essentially the same exposure.

### Fund report or annual review

When the user uploads a fund report, use it to verify `说的和做的是否一致`: manager commentary vs actual holdings, warehouse changes, turnover, scale change, fee changes, and benchmark-relative performance. Avoid overreacting to one quarter unless the report shows a structural change.

### Newly launched fund

If history is short, emphasize information gaps. Use contract, benchmark, manager history, and company capability. Do not use short build-up-period net value as proof of manager skill. Mark confidence low until the first quarterly/semiannual report is available.

## Output table

Add this table only when funds/ETFs are material to the portfolio or the user specifically asks for fund review.

| Fund/holding | Role in portfolio | Three-gate status | Key evidence | Main risk | Structure-fit judgment | Confidence | Next check |
|---|---|---|---|---|---|---|---|

Three-gate status should be concise, e.g. `懂:清楚 / 好:证据混合 / 贵:费用偏高`.

Keep the table portfolio-oriented. If more than five funds are supplied, group highly similar holdings first, then review only the largest, highest-risk, or most unclear positions unless the user asks for a full inventory.

## Decision language

Use:

- `可继续观察的条件是...`
- `需要补充确认的证据是...`
- `如果该基金承担长期核心角色，当前证据不足之处是...`
- `如果只是卫星仓位，主要风险是仓位是否过大...`

Avoid:

- `应该买入/卖出/换成某基金`
- `一定跑赢/一定不行`
- `三关全过所以可以买`
- `因为近期排名靠前所以适合`
