---
name: financial-review
description: A daily credit card report from Moneytor - per card, the upcoming charge and the new transactions since yesterday. Use for the daily run, or when the user asks what's new on the cards or how much the next card charge is. Answers in Hebrew.
---

# Daily credit card report

Data comes from the **Moneytor** connector. Write in Hebrew. Amounts in ₪, two decimals as given.

## Read-only

Use only `list_products` and `search_transactions`. Never call `set_transaction_category`, `set_transaction_note`, or any `*_cashflow_rule` tool.

## Steps

1. `list_products` with `type: "debt"`. Keep only credit cards (name starts with "כרטיס"). Skip loans and mortgages.
2. `search_transactions` with `from` = yesterday, `to` = today, `limit` 200.
3. Group transactions by `accountNumber` (e.g. `••••1234`) and match it to the card with the same last 4 digits.

## Per card

- **חיוב קרוב:** the card's `balanceIls`. Add the charge date if transactions show a `valueDate` in the future (the most common future `valueDate` for that card).
- **תנועות חדשות:** each transaction: description, amount, date (`transactionDate`, else `date`). Expenses are negative in the data: show them as positive amounts. Mark refunds and credits with "זיכוי". Mark rows with `bookingDate: null` as "ממתין".
- No transactions for that card → write "אין".

## Format

```
💳 כרטיס מקס 1234
חיוב קרוב: ₪3,240.00 (3.1)
תנועות חדשות:
• סופר - ₪85.50 (17.12)
• חדר כושר - ₪199.00 (15.12)

💳 כרטיס מקס 5678
חיוב קרוב: ₪120.00
תנועות חדשות: אין
```

Nothing else: no summary, no advice, no closing line.
If no card has new transactions, still send the message with the upcoming charges.
