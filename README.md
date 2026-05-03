# Finance Review Skill

`finance-review` is a Codex-compatible skill for lightweight personal finance structure reviews. It helps evaluate whether assets, funds, insurance coverage, and claim-path preparation fit a user's stated household goals and available evidence.

This skill is designed for **decision support and structure review only**. It does not provide investment advice, product recommendations, legal advice, tax advice, underwriting advice, or guaranteed claim outcomes.

## What It Does

- Reviews whether current investments match money purpose, time horizon, liquidity needs, risk capacity, currency needs, cost, concentration, and portfolio role.
- Reviews whether existing insurance coverage matches household responsibilities, possible gaps, overlaps, and premium-pressure issues.
- Organizes compliant insurance claim-path steps, material checklists, insurer questions, and common mistakes to avoid.
- Produces a concise Markdown report with evidence, confidence labels, missing information, and next actions.

## When To Use

Use this skill when the user asks questions such as:

```text
$finance-review 帮我看一下当前投资结构是否合理
```

```text
$finance-review 帮我看已有保单是否匹配家庭责任，是否有明显缺口
```

```text
$finance-review 家人住院了，帮我梳理可能的理赔路径和材料清单
```

```text
$finance-review 帮我把投资结构和保险结构合并成一份简短 Markdown 总结
```

## What It Does Not Do

This skill must not:

- Recommend a specific stock, fund, ETF, insurance product, insurer, broker, platform, sales channel, or portfolio model.
- Tell the user to buy, sell, switch, surrender, replace, borrow against, leverage, or cancel a product as a direct instruction.
- Treat recent return, rankings, projected annual return, or sales illustrations as proof of suitability.
- Promise investment returns, insurance coverage, claim approval, tax result, legal result, or underwriting result.
- Invent missing facts or repeat sensitive identifiers from uploaded documents.

## Privacy Rules

Before using this skill with real materials, redact sensitive information. Do not upload or disclose:

- ID/passport/residence-card numbers
- Full policy numbers, account numbers, customer IDs
- Bank/card/brokerage login credentials
- Full home address, phone number, personal email unless strictly necessary
- QR codes, barcodes, signatures, stamps, medical record numbers
- Full date of birth; an age range is usually enough

Safe inputs after masking usually include asset category, product nickname, market value, currency, policy type, insured role, premium, coverage amount, coverage period, household roles, and claim-event facts.

## Output Contract

The skill should produce a stable Markdown report:

```markdown
# 本次财务结构简评

## 0. 结论边界
## 1. 本次目标和范围
## 2. 已知事实
## 3. 主要判断
## 4. 下一步行动
## 5. 不建议贸然做的事
## 6. 待补资料
```

Every important judgment should include:

- Evidence
- Impact level: high / medium / low
- Confidence: high / medium / low / unable to judge
- Missing information that could change the conclusion
- Next check or action

## Data Sufficiency Gate

The skill classifies inputs as:

| Level | Meaning | Response |
|---|---|---|
| 资料充分 | The user's stated goal can be answered with supplied facts | Produce the full report and mark remaining checks |
| 资料部分充分 | Some judgments are possible, but key facts are missing | Produce a limited report and mark `无法判断` clearly |
| 资料不足 | The goal cannot be assessed without core facts | Return a minimal intake checklist and explain why no conclusion is possible |

Partial materials are allowed. The skill should not reject a request only because the user provided only screenshots, a short text note, a policy summary, or a holdings table.

## Skill Structure

```text
finance-review/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── claim-path.md
    ├── fund-etf-fit.md
    ├── insurance-fit.md
    ├── investment-structure.md
    ├── privacy-and-inputs.md
    └── report-template.md
```

## Installation

Install from GitHub:

```bash
npx skills add https://github.com/paomofei/finance-review --skill finance-review -y -g
```

Or clone manually:

```bash
git clone https://github.com/paomofei/finance-review.git
mkdir -p ~/.agents/skills/finance-review
cp -R finance-review/* ~/.agents/skills/finance-review/
```

Restart Codex after installation, then invoke:

```text
$finance-review
```

## Safety Notice

This repository intentionally contains only skill instructions, templates, and generic review criteria. It must not contain personal finance records, real policy documents, account screenshots, secrets, passwords, API keys, or private user data.

## License

MIT License.
