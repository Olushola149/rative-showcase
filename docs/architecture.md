# Architecture

## Guiding principle

The ledger is the only source of truth. Nothing else stores a balance.

A member's deposit balance is not a column on `Member`. It is the sum of that member's `LedgerEntry` rows for the deposit account. Savings, shares, and loan balances work the same way. This means:

- There is exactly one place a balance can come from.
- Any balance can be recomputed and audited from raw entries.
- A correction is a new entry, never an edit — so history is never rewritten.

## Layers

```
HTTP request
    │
    ▼
core/views.py, core/finance_views.py     ← request handling, auth, forms
    │
    ▼
core/finance.py, core/coop_finance.py    ← pure calculation, no ORM writes
    │
    ▼
core/models.py                           ← persistence, invariants
    │
    ▼
PostgreSQL / SQLite
```

The calculation layer is intentionally free of request objects and side effects. It receives plain values and returns plain values, which is why the financial statements can be tested without a database round-trip.

## Models

| Model | Role |
|---|---|
| `Member` | A cooperative member. Type, contact, join date, active flag. |
| `LedgerEntry` | The immutable record of money movement. Type, account, amount, reference, author, optional loan link, optional reversal note. |
| `Loan` | Principal, interest, total repayable, installment amount, frequency, status, approver. |
| `RepaymentScheduleItem` | One installment: number, due date, amount due, amount paid. |
| `Repayment` | A payment against a loan, with reference and receiver. |
| `FixedAsset` | Cost, useful life, depreciation rate, disposal details. |
| `MinutesIncome` | Income recorded from meeting minutes, reversible. |
| `ExpenseEntry` | Categorised expense, reversible. |
| `RegistrationFee` | One-off member fee, reversible. |
| `Period` | Accounting period that can be closed and reopened. |

## Invariants

1. **Ledger entries are append-only.** Admin disables add/change/delete. Corrections are reversal entries with a mandatory note.
2. **A reversal cancels exactly one target.** The reversal points at the entry it reverses; the pair nets to zero.
3. **Money is `Decimal`.** No floats anywhere in the money path.
4. **Loan approval is explicit.** Creating a loan produces `PENDING`; approval sets `approved_by`/`approved_at` and generates the schedule.
5. **One active loan per member** (configurable in `config/finance.py`).
6. **Borrowing is capped** at a multiple of the member's deposit balance (configurable).

## Loan schedule generation

On approval, the schedule is generated from the loan's frequency:

- **Weekly** — 52 installments, 7 days apart.
- **Monthly** — 12 installments on the same calendar date each month, clamped to the last day of shorter months (e.g. the 31st becomes the 28th/29th/30th).

Interest is flat: 5% of principal, added once. The total repayable is split across installments, with the remainder assigned so the installments sum exactly to the total.

## Access control

- All application pages require login.
- Finance pages (income statement, balance sheet, assets, expenses, periods) are staff-only, enforced in a single decorator rather than per-view.
- Ledger entries record the acting user, so every financial action is attributable.

## Testing strategy

Tests are split by domain (`test_loans.py`, `test_finance_views.py`, `test_coop_finance.py`, `test_account_views.py`, `test_dashboard.py`, `test_accounts.py`, `test_views.py`). They run against a throwaway SQLite database: the `make test` target blanks the `DB_*` variables so settings fall back to local SQLite, making it impossible for the suite to reach the shared Supabase instance.

The emphasis is on invariants rather than snapshots: balances equal the sum of entries, reversals net to zero, schedules sum to the total repayable, and statements balance.

## Deployment

- `render.yaml` defines the web service, build command, and environment variables.
- `Procfile` provides the same for platforms that use it.
- `whitenoise` serves static files; `gunicorn` runs two workers.
- A scheduled GitHub Actions workflow runs `select 1` daily so the free-tier Supabase project is not paused for inactivity.
