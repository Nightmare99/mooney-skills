# Mooney REST API

The [live Swagger UI](https://mooney.mnqbox.duckdns.org/api/docs) and [OpenAPI schema](https://mooney.mnqbox.duckdns.org/api/openapi.json) describe the deployed contract. For another deployment, read its `/api/openapi.json`.

## Connection and reads

Send `X-API-Key` on authenticated requests. The key belongs to one user's workspace. A **Read only** key supports reads. A **Read and write** key supports account changes and transaction writes. The user creates and revokes keys from the Mooney UI with their Keycloak session.

Keys expire after 30 days by default. A key created with **Never expires** stays valid until revoked. Keep either kind in the agent's environment or secret store.

In these shell examples, `MOONEY_API_KEY` is already available through the user's secret configuration. Keep shell tracing and verbose HTTP logging off. Use the workspace origin without a trailing slash or `/api` suffix. Send authenticated requests directly to the intended workspace origin.

```sh
: "${MOONEY_API_KEY:?Set MOONEY_API_KEY in your agent environment}"
origin="${MOONEY_BASE_URL:-https://mooney.mnqbox.duckdns.org}"

curl --fail-with-body --silent --show-error "$origin/api/config"

curl --fail-with-body --silent --show-error -H "X-API-Key: $MOONEY_API_KEY" \
  "$origin/api/accounts"

curl --fail-with-body --silent --show-error -H "X-API-Key: $MOONEY_API_KEY" \
  "$origin/api/expenses?status=needs_review&page=1&page_size=100"
```

| Request | Behavior |
| --- | --- |
| `GET /api/config` | Public. Returns `currency` and `timezone`. One currency applies to the whole ledger. |
| `GET /api/accounts` | Returns all accounts as `{id, name, type}`. |
| `POST /api/accounts` | Creates an account from `{name, type}`. Type is `bank` or `credit_card`. Name is 1–120 characters and unique within the workspace, ignoring case and surrounding whitespace. On a conflict or uncertain response, list accounts again and verify identity before proceeding. |
| `PATCH /api/accounts/{account_id}` | Renames an account from `{name}` when the user requests it. |
| `GET /api/categories` | Lists the workspace owner's saved custom categories as `{name, type}`. `spending` covers expenses and refunds. `income` covers income. |
| `GET /api/expenses` | Lists one status at a time. Defaults to `committed`. Set `status=needs_review` to read the review queue, including `raw`, `issues`, and `version`. |
| `GET /api/overview` | Reports committed spending, refunds, and income. Supports `period=month\|quarter\|year\|all`, `offset`, and `account_id`. For calendar periods, set `compare_to` to the first day of the comparison period or `none`. |

The transaction list returns `{items, total, page, page_size}`. Use `page` starting at 1 and `page_size` up to 100, and continue through the relevant rows. You can filter by `account_id`, `kind`, or merchant text with `q`. Sorting supports `spent_on`, `merchant`, `category`, `kind`, `amount`, and `created_at`, with `direction=asc` or `desc`. Apply date-window checks to the returned rows. A review row without a resolved account is only discoverable without an account filter.

## Transaction payloads

Use strings for decimal amounts to preserve precision. Committed amounts must be positive with at most two decimal places and 14 digits total. Use `kind` for direction. Dates use `YYYY-MM-DD`. For a committed transaction, provide a merchant or source up to 120 characters, category, and an existing account. `method` is optional and accepts `upi`, `bank_transfer`, `card`, or `other`. Use `card`, `other`, or null for a credit card. `note` is optional and limited to 500 characters when committed.

| Kind | Categories |
| --- | --- |
| `expense` or `refund` | `Housing`, `Food & drink`, `Transport`, `Shopping`, `Bills & utilities`, `Health`, `Travel`, `Entertainment`, `Other` |
| `income` | `Salary`, `Interest`, `Other income` |

Use built-in categories or reuse a saved name of the matching type from `GET /api/categories`. When the user requests a new category, set `category` to `Other` for an expense or refund or `Other income` for income, and set `custom_category` to the desired name on a single transaction or review commit. Mooney saves the name with the transaction and reuses case-insensitive matches. Names are limited to 48 characters and scoped to the owner. Bulk import accepts existing names in `category` and queues unknown names for review.

### Single known transaction

`POST /api/expenses` immediately commits one valid entry and returns the new row, including its ID. It expects the account UUID in `account_id`. When delivery is uncertain, check the ledger before sending it again. Use a one-row bulk request if you need idempotent retries or review.

```json
{
  "merchant": "Corner Cafe",
  "amount": "240.50",
  "spent_on": "2026-11-08",
  "kind": "expense",
  "category": "Food & drink",
  "account_id": "2345e381-90e2-40f1-bda0-562ccfdbe511",
  "method": "upi"
}
```

### Bulk import and review

`POST /api/expenses/bulk` takes `{"rows":[...],"review_all":false}`. Each row uses the **account name** in `account`, as returned by `GET /api/accounts`. The only row fields are `merchant`, `amount`, `spent_on`, `category`, `kind`, `account`, `method`, and `note`. Values may be strings, finite numbers, or null. Limit raw strings to 2,000 characters and keep each request within 2,000 rows and the 8 MiB API body limit.

With `review_all: false`, valid rows commit and rows with field validation issues go to **Needs review**. With `review_all: true`, all rows go to **Needs review**, including rows the API would otherwise accept. There is no per-row review flag. Use separate batches for confident and uncertain rows. A blank `kind` defaults to `expense`, so use a source marker and an explanatory note when the transaction type is genuinely unresolved. A malformed envelope or unsupported field can reject the entire request.

For example, this is a separate `review.json` batch.

```json
{
  "review_all": true,
  "rows": [{
    "merchant": "UPI CREDIT",
    "amount": "1250.00",
    "spent_on": "2026-11-09",
    "kind": "CR",
    "category": null,
    "account": "Everyday bank 1234",
    "note": "Statement page 2. Could be a refund or incoming transfer."
  }]
}
```

Generate a unique `Idempotency-Key` (for example, a UUID) per batch and retain it with that batch's JSON and response. Use the same key and unchanged payload on timeout or retry. A matching replay returns the saved result without inserting duplicates. A different payload with the same key returns `409`. Send corrected payloads after a rejected request as a separate batch with a new key, once you have established that the original request made no writes.

```sh
curl --fail-with-body --silent --show-error \
  -H "X-API-Key: $MOONEY_API_KEY" -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $batch_key" --data-binary @review.json \
  "$origin/api/expenses/bulk"
```

A successful bulk request returns `{"total":1,"committed":0,"needs_review":1}` for this example. Save and check these counts before submitting further batches. On `401`, obtain a current workspace key. On `403`, check the key's scope. For `422`, inspect field errors and fix the request format without guessing source values.

### Commit a reviewed row when requested

Use `POST /api/expenses/{expense_id}/commit` with the complete valid single-transaction payload, including the account UUID in `account_id`, plus the latest `version` from the review list. On a conflict, reload the row before applying changes. A statement import alone leaves uncertain rows pending for the user.
