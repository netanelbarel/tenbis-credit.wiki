# Budget Types

Every company sets up 10bis budgets differently. tenbis-credit reads the limits your
company set on each card and moves the leftover **just before that budget resets**, never
earlier.

## When each card is moved (mode `auto`, the default)

| Your card's budget | When it's moved |
|---|---|
| Daily limit (e.g. 100 ₪ a day) | Every scheduled evening |
| Weekly limit, no daily limit | On the last work day of the week (Thursday by default) |
| Monthly budget only | On the last work day of the month |
| Can't tell | Treated as monthly, the safest choice |

Why this matters: if a monthly budget were moved every evening, the first evening would
move the whole month to Credit and leave nothing for meals. So a weekly or monthly budget
is never moved early, and not even `tenbis-credit run --force` does that.

"Work days" are the days in your schedule (Sunday to Thursday by default). Weeks run
Sunday to Saturday.

## How much is moved

Exactly what 10bis says can be moved from that card right now (`availableAmount` in the
10bis data), up to the `max_amount_per_run` safety cap (1000 ₪ by default). This can be
less than your remaining balance: some companies cap how much may go to Credit each day.

## Several cards

Each card is handled on its own. For example, a daily card is moved tonight while a
monthly card on the same account waits for the end of the month.

## Mode `monthly`

Set `"mode": "monthly"` in the [configuration](Configuration) to move **every** card only on
the last work day of the month, even daily budgets. Most people with a daily budget don't
want this, because each day's unused budget is lost at midnight.

## 10bis's own automatic credit

Some companies let employees turn on 10bis's built-in automatic transfer to Credit.

- If your company offers it, `setup` and `status` show a tip. Turning it on in the 10bis
  app is the official way and doesn't need your computer to be on.
- If it's already on for a card, tenbis-credit leaves that card alone.

## What the tool shows

`tenbis-credit status` prints what it detected for each card:

```
  Card …1234 (daily budget 100 ₪): 35 ₪ available to move to Credit
    Will be moved every scheduled evening.
  Card …5678 (monthly budget 1500 ₪): 900 ₪ available to move to Credit
    Will be moved on the last scheduled day of each month.
```

If the detected type doesn't match what you see in the 10bis app, please
[open an issue](https://github.com/netanelbarel/tenbis-credit/issues) with your
`status` output. Hide the card digits if you prefer.
