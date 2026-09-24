# Getting Started

After [installing](Installation), run the guided setup once:

```
tenbis-credit setup
```

## What setup does

**1. Log in.** Enter the email of your 10bis account. The saved one is shown in brackets;
press Enter to keep it. 10bis sends a one-time code by SMS or email, the same code as
when you log in on the website.

```
Your 10bis email: dana@example.com
Enter the code 10bis sent you by SMS: 48213
✓ Logged in as dana@example.com
```

**2. Show your cards.** For each card that allows moving budget to Credit, it shows the
budget type your company set, how much can be moved now, and when it will be moved:

```
  Card …1234 (daily budget 100 ₪): 35 ₪ available to move to Credit
    Will be moved every scheduled evening.
```

If you see *"No card on this account allows moving budget to 10bis Credit"*, your
employer hasn't enabled it. The tool can't do anything for that account.

**3. Choose when to run.** Press Enter to accept each default:

```
Mode: 'auto' or 'monthly' [auto]:
Work days [sun,mon,tue,wed,thu]:
Time (HH:MM, 24h) [22:00]:
✓ launchd job io.github.tenbis-credit: Sun/Mon/Tue/Wed/Thu at 22:00
```

- `auto` moves each card when its budget is about to reset. See [Budget Types](Budget-Types).
- Pick a time before midnight, when you're done ordering for the day.

**4. Optionally move now.** If a card is due today and has money left, setup offers to
move it immediately.

## Check that it's working

```
tenbis-credit status
```

This shows your account, the schedule, how long the login is valid, what each card has
available now, and the last few runs. To see what a run would do without moving anything:

```
tenbis-credit run --dry-run
```

You get a desktop notification after every move, and if something needs your attention.

## Next

- Change the time or days: [Configuration](Configuration)
- Something's off: [Troubleshooting](Troubleshooting)
