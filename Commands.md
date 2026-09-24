# Commands

```
tenbis-credit <command> [options]
tenbis-credit --version
```

## `setup`

Guided first-time setup: login, card overview, schedule, and an optional first move.
See [Getting Started](Getting-Started).

| Option | |
|---|---|
| `--email EMAIL` | Skip the email prompt |

## `status`

Shows the version, account, schedule (and whether it's installed), how long the login is
valid, each card's budget type and available amount, and the last 5 runs. It changes
nothing.

## `run`

Moves what's due now. This is what the schedule runs every evening.

| Option | |
|---|---|
| `--dry-run` | Show what would be moved, move nothing |
| `--force` | Run even on a day that isn't in your schedule. It still never moves a weekly or monthly budget early |

Exit codes: `0` success or nothing to do, `1` error, `2` login expired.

## `login`

Log in again, for example to switch accounts, or if the computer was off for a few
months. Normally not needed, because every run renews the session.

| Option | |
|---|---|
| `--email EMAIL` | Account to log in to |
| `--code CODE` | Finish a login that was started without a terminal (see below) |

**Without an interactive terminal** (scripts, remote sessions), log in in two steps:

```
tenbis-credit login --email dana@example.com   # 10bis sends the code
tenbis-credit login --code 48213               # finish with it
```

## `schedule install` / `schedule remove`

Installs (or reinstalls, after changing `days` or `time`) or removes the scheduled run.
See [Configuration](Configuration#scheduler-details).

## `uninstall`

Removes the schedule, the saved login and all settings and history. Asks first, unless
you add `--yes`. Afterwards, remove the program with `pipx uninstall tenbis-credit`.
