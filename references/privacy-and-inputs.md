# Privacy and input handling

## Redaction first

Before analyzing uploaded documents, remind the user to mask sensitive data if it appears relevant. Do not repeat sensitive identifiers in the response.

Do not request or repeat:

- ID/passport/residence card numbers
- full policy numbers, account numbers, customer IDs
- bank/card/brokerage login credentials
- full home address, phone number, personal email if not needed
- QR codes, barcodes, signatures, stamps, medical record numbers
- full date of birth; age range is enough in most cases

Usually safe after masking:

- asset category, product nickname, market value, currency, cost basis if needed, liquidity, fees
- policy type, insured role, premium, coverage amount, payment period, coverage period, riders, cash/surrender value
- household roles such as spouse, child, parent; use roles or initials instead of names
- claim event facts, diagnosis category, hospitalization/expense facts, with patient and hospital identifiers masked

## Input processing

| Input type | What to extract | Handling rule |
|---|---|---|
| Excel/CSV | sheets, columns, amounts, currencies, dates, categories, product types, missing fields | Keep original currencies. Do not merge currencies unless a rate/date is supplied or explicitly requested. |
| Policy PDF | policy type, insured, coverage, premium, period, riders, exclusions, waiting period, cash/surrender value, claim terms | If pages are scanned or partial, mark confidence lower. |
| Investment screenshot | product/category, market value, currency, unrealized gain/loss, account, risk clues | Do not repeat account identifiers. |
| Policy screenshot | policy name/type, insured, coverage, premium, period, key clauses if visible | Use `疑似` when cropped or unclear. |
| Text notes | stated goals, time horizon, household responsibilities, risk tolerance | Separate user-stated facts from assistant inference. |

## Confidence labels

- 高: clear spreadsheet, complete PDF page, or user-stated fact with enough context.
- 中: clear screenshot or partial document but some key fields missing.
- 低: cropped, blurry, contradictory, or inferred from product names only.
- 无法判断: important facts are absent.
