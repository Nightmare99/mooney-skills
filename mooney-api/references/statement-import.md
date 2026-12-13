# Statement import guide

## Extract and reconcile

- Use the PDF attachment reader or a local text extraction tool. For a text PDF, `pdftotext -layout statement.pdf statement.txt` preserves columns more reliably than plain text extraction. If `pdftotext` is unavailable and `uv` is installed, use the `pypdf` example below. For scans, use local OCR or page images and verify amounts, columns, and dates against the rendered pages. Ask for an accessible export if a PDF cannot be read. Keep the original documents and working text local unless the user authorizes another destination.
- Identify the institution, product type, masked identifier, statement period, and currency before assigning rows to an account. For existing accounts, match type and identifiers as well as the name. Reuse the name returned by Mooney exactly in bulk rows. If two accounts could match, leave the account unresolved and queue the transaction or ask which account to use. Use a friendly name such as `Example Bank Savings 1234` for a recognized new account.
- Extract actual transaction rows across all pages. Join wrapped descriptions to their rows, and discard statement headers, carried balances, totals, and other summaries. Check the counts and debit and credit totals against the statement where available. Use balances to catch extraction mistakes, especially if the PDF flattens debit and credit columns.
- Prefer the posted date when available. Use the transaction date if the statement supplies only that date. Infer a missing year only when the statement period makes the date unambiguous, including periods that cross New Year. Queue unresolved dates.
- Use the booked amount in the workspace currency. When a card statement gives both an original foreign-currency amount and a settled workspace-currency amount, use the settled amount. When the amount in the workspace currency is unknown, leave `amount` null and put the original currency and amount in a short review note. Avoid guessing exchange rates or treating the original amount as the workspace amount.

```sh
uv run --with pypdf python - statement.pdf <<'PY'
import sys
from pypdf import PdfReader

for number, page in enumerate(PdfReader(sys.argv[1]).pages, start=1):
    print(f"--- Page {number} ---")
    print(page.extract_text(extraction_mode="layout"))
PY
```

## Classify transactions

- A bank debit or credit-card purchase is an `expense` when it represents spending. Fees and interest charged are expenses too. A reversal of a purchase is a `refund`. Salary, interest earned, and other earnings are `income`. An incoming credit whose purpose is unclear needs review. Read the statement's debit and credit legend, since sign conventions vary.
- Reconcile transfers between the user's own accounts and credit-card repayments across statements. Skip confirmed movements of the user's own money so card purchases count once and repayments add neither expense nor income. When a row might be a purchase, refund, or transfer and source evidence is inconclusive, queue it with the reason.
- Use the merchant or source as a concise description. Match the category to the evidence. Check the owner's saved categories for suitable names, and use `Other` or `Other income` only when the transaction kind is clear and the catch-all category is appropriate. For review rows, retain enough context for the UI user to decide, such as the page number and a sanitized description. Use the payment method only when known.

## Check for overlap and retries

- Compare against committed and pending rows and against other supplied statements. Prefer a non-sensitive transaction reference when available. Otherwise compare account, date, amount, kind, and normalized merchant, and check how many matching entries occur in each source. An identical-looking same-day charge can be legitimate. Skip confirmed duplicate rows and queue unresolved matches with a potential-duplicate note.
- Keep a private record of source coverage, batches, idempotency keys, and receipts until the import is verified. An idempotency key covers one batch submission, so separately check overlapping PDFs, new keys, and previously imported periods against the ledger.
- Finish with the account names and counts recorded, queued, or skipped. Direct the user to **Transactions** for committed rows and **Needs review** for unresolved rows, including when a technically valid row was deliberately queued.
