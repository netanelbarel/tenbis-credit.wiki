# tenbis-credit

**tenbis-credit** moves your unused 10bis meal budget into **10bis Credit** automatically,
so the leftover carries over instead of expiring at midnight. It does exactly what the
"טען לקרדיט" (load to credit) button in 10bis does, on a schedule, on your own computer.

```
pipx install tenbis-credit
tenbis-credit setup
```

> **Unofficial.** Not made by or affiliated with 10bis. It uses the same private endpoints
> the 10bis website uses, which 10bis can change at any time. Use it only with your own
> account.

## Start here

| If you want to… | Read |
|---|---|
| Install it | [Installation](Installation) |
| Set it up step by step | [Getting Started](Getting-Started) |
| Know when your budget is moved | [Budget Types](Budget-Types) |
| Change the time, days or limits | [Configuration](Configuration) |
| See every command | [Commands](Commands) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Know what's stored and sent | [Security and Privacy](Security-and-Privacy) |
| Understand the internals | [How It Works](How-It-Works) |
| Read it in Hebrew | [מדריך בעברית](מדריך-בעברית) |
| Release a new version (maintainers) | [Releasing](Releasing) |

## Requirements at a glance

- **Your employer allows moving budget to 10bis Credit.** If the 10bis app shows a
  "load to credit" option under your card, you're good.
- **Python 3.9 or newer** on macOS, Windows or Linux.
- **A computer that's on, or wakes, in the evening.** Budgets reset at midnight, so a day
  the computer sleeps through isn't moved.

## Links

- Source and issues: https://github.com/netanelbarel/tenbis-credit
- Package: https://pypi.org/project/tenbis-credit/
