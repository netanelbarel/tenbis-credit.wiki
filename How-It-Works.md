# How It Works

10bis has no public API. tenbis-credit calls the same private endpoints the 10bis website
uses. They were found by reading the site's own JavaScript and are listed in
[`api.py`](https://github.com/netanelbarel/tenbis-credit/blob/main/src/tenbis_credit/api.py).
If 10bis changes one, it can be overridden in the [configuration](Configuration) without a
new release.

## A scheduled run

```mermaid
flowchart TD
    A[OS scheduler starts<br/>python -m tenbis_credit run] --> B{Scheduled day?}
    B -- no --> Z[Log skip, exit]
    B -- yes --> C[Renew session<br/>POST api.10bis.co.il/api/v1/Authentication/RefreshToken]
    C --> D[Read cards<br/>GET www.10bis.co.il/NextApi/UserTransactionsReport]
    D --> E{For each card that allows<br/>moving to Credit}
    E --> F{Due today?<br/>daily / last day of week / last day of month}
    F -- no --> G[Log skip]
    F -- yes --> H{availableAmount ≥ min_amount?}
    H -- no --> G
    H -- yes --> I[Move min of availableAmount, max_amount_per_run<br/>PATCH api.10bis.co.il/api/v3/Payments/LoadTenbisCredit]
    I --> J[Re-read cards, log, notify]
```

## The endpoints

| Step | Request |
|---|---|
| Send login code | `POST www.10bis.co.il/NextApi/GetUserAuthenticationDataAndSendAuthenticationCodeToUser` with the email |
| Finish login | `POST www.10bis.co.il/NextApi/GetUserV2` with the code and the token from the previous step. Sets the session cookies |
| Renew session | `POST api.10bis.co.il/api/v1/Authentication/RefreshToken`. Extends the cookies, as the website does |
| Cards and budget | `GET www.10bis.co.il/NextApi/UserTransactionsReport?dateBias=0` |
| Move to Credit | `PATCH api.10bis.co.il/api/v3/Payments/LoadTenbisCredit` with `{"amount": "35", "encryptedMoneycardIdToCharge": "<card id>"}` |

Details that matter:

- **The amount is sent as a string** (`"35"`, not `35`), like the website does. A number is
  rejected with `INVALID_REQUEST`.
- `api.10bis.co.il` requests carry the headers `x-app-type: web` and `language: he`, which
  the website adds to every call.
- The budget comes from `moneycards[].tenbisCreditConversion.availableAmount` of the
  non-Credit card, and its type from `moneycards[].limitation` (daily, weekly, monthly).
- 10bis's own auto-credit shows up in `tenbisCreditConversion.tenbisCreditSettings`.

## Code layout

| Module | Role |
|---|---|
| `api.py` | HTTP client, endpoints, card parsing |
| `runner.py` | One run: schedule checks, per-card due logic, moving, logging |
| `config.py` | Settings, file locations, validation |
| `scheduler.py` | launchd / cron / Task Scheduler install and removal |
| `notify.py` | Desktop notifications |
| `cli.py` | Commands and the setup wizard |

Only the Python standard library is used. Tests: `python -m unittest discover -s tests`,
with `PYTHONPATH=src`.
