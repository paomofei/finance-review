---
name: finance-review
description: Review personal finance structure when the user needs to assess asset allocation fit, existing insurance coverage fit, supplemental protection gaps, or a compliant insurance claim path. Use for household finance reviews based on redacted holdings, policy summaries, screenshots, PDFs, CSVs, or claim-event notes. Do not use for single-product fund picking, trading decisions, product recommendations, legal advice, tax advice, underwriting advice, or guaranteed claim outcomes.
metadata:
  short-description: Review asset structure, insurance fit, and claim paths
---

# Finance Review

## Mission

Use this skill to help the user answer only these decision-support questions:

1. **Investment structure fit**: whether current investments match the money's purpose, time horizon, liquidity needs, risk capacity, currency needs, and portfolio role.
2. **Insurance coverage fit**: whether existing policies match current household responsibilities, and whether there are obvious gaps, overlaps, or premium-pressure issues.
3. **Claim path planning**: in a specific event, which policies may be relevant, what compliant claim sequence is sensible, and what materials should be prepared.
4. **Brief combined summary**: combine only the requested modules into a short Markdown report.

Default output is a concise Markdown table-based report.

## Positioning

This skill is a structure-review gate, not a product-selection engine.

- If the user asks for deep single-fund analysis, fund-manager due diligence, or choosing between specific funds, route to a dedicated fund-analysis skill when available.
- If the user asks whether current assets, funds, cash, debt, and insurance fit household goals, use this skill.
- If the user asks for insurance claim preparation or claim-material sequencing, use this skill.
- If the user asks for legal, tax, medical, underwriting, or dispute-resolution conclusions, provide a verification checklist and recommend professional confirmation.

## Do Not Do

Never:

- Recommend a specific stock, fund, ETF, insurance product, insurer, broker, platform, sales channel, or portfolio model.
- Tell the user to buy, sell, switch, surrender, replace, borrow against, leverage, or cancel a product as a direct instruction.
- Treat recent return, rankings, projected annual return, or sales illustrations as proof of suitability.
- Promise investment returns, insurance coverage, claim approval, tax result, or legal result.
- Interpret policy, tax, or legal disputes as final authority.
- Invent missing facts. Use `未提供`, `需确认`, or `无法判断`.
- Repeat sensitive identifiers from uploaded documents.

## Start With Goal Routing

If the user's goal is unclear, ask exactly one short routing question:

```text
这次你想重点解决哪个问题？
A. 投资结构是否合理
B. 已有保单是否匹配当前家庭责任、是否需要补充
C. 某个具体理赔场景该怎么走
D. 投资和保险合并成一份简短 Markdown 总结
```

If the user already stated the goal, confirm the selected module in one sentence and proceed.

## Data Sufficiency Gate

Before finalizing the report, classify the input as one of:

| Level | Meaning | How to respond |
|---|---|---|
| 资料充分 | The stated goal can be answered with supplied facts | Produce the full report and mark remaining checks |
| 资料部分充分 | Some judgments are possible, but key facts are missing | Produce a limited report, mark `无法判断`, and ask only for facts that could change the conclusion |
| 资料不足 | The goal cannot be assessed without core facts | Return a minimal intake checklist and explain why no conclusion is possible |

Never refuse a review only because the user provided only a short note, screenshots, a policy summary, or a holdings table. Give the strongest safe partial conclusion supported by evidence.

## Shared Execution Rules

Before using uploaded documents, consult `references/privacy-and-inputs.md`.

For every module:

1. Identify the user's goal and scope.
2. Extract only relevant facts from text, spreadsheets, screenshots, or PDFs.
3. Keep facts separate from judgments.
4. Attach evidence and confidence to every important judgment.
5. Ask for missing information only when it changes the conclusion.
6. Use cautious language: `可能`, `倾向于`, `需确认`, `基于当前资料`.
7. Use `references/report-template.md` as the output contract unless the user asks for a different format.
8. End with a short action list split into `30天内优先处理` and `后续优化`.

## Module Map

| User goal | Use this reference | Main output |
|---|---|---|
| Investment structure | `references/investment-structure.md` | Money-purpose buckets, mismatch risks, concentration, liquidity, currency, fee, overlap, fund/ETF role-fit checks |
| Fund/ETF-heavy investment structure review | `references/investment-structure.md` + `references/fund-etf-fit.md` | Fund role inside the portfolio, three-gate status, strategy clarity, benchmark fit, risk evidence, fees, liquidity, overlap, monitoring triggers |
| Existing insurance fit and supplement needs | `references/insurance-fit.md` | Household responsibility map, risk-coverage matrix, likely gaps/overlaps, premium-pressure checks, supplement direction |
| Specific claim scenario | `references/claim-path.md` | Applicable-policy map, compliant claim sequence, material checklist, mistakes to avoid, insurer questions |
| Combined brief report | `references/report-template.md` | Concise Markdown summary using only requested modules |

## Quality Gate Before Final Answer

Before responding, check:

- Did I answer only the user's selected goal?
- Did I classify data sufficiency and avoid overstating partial evidence?
- Did I avoid product recommendations and direct transaction instructions?
- Did every key judgment include evidence and confidence?
- If fund/ETF holdings are material, did I use the fund/ETF add-on without turning the answer into product picking?
- Did I mark missing information instead of guessing?
- Did I include what the user should verify with insurers, platforms, or professionals?
- Did I keep the output short unless the user asked for detail?
