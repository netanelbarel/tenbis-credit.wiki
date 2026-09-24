# Troubleshooting

Start with `tenbis-credit status`. It shows the login, schedule, cards and the last runs.
The full history is in `log.jsonl` (see [Configuration](Configuration#where-files-live)).

## "10bis login expired. Run: tenbis-credit login"

Every run renews the session, so this normally only happens if no run succeeded for a
long time (the session lasts about 3 months), or if you logged out of all devices in
10bis. Run `tenbis-credit login` and enter the new code.

## "No card on this account allows moving budget to 10bis Credit"

Your employer controls whether budget can be moved to Credit. If the 10bis app doesn't
show a "load to credit" option under your card, this tool can't do it either.

## It didn't move anything last night

Check `tenbis-credit status` → recent runs:

| What the log says | Meaning |
|---|---|
| `nothing left to move` | You used the whole budget, or already moved it by hand |
| `monthly budget: moved on the last scheduled day of the month` | Expected: see [Budget Types](Budget-Types) |
| `weekly budget: moved on the last scheduled day of the week` | Expected, same |
| `Friday is not a scheduled day` | Expected, if Friday isn't in `days` |
| `10bis automatic credit is on for this card…` | 10bis moves it itself |
| No entry for that evening | The computer was off or asleep at the scheduled time, see below |

## The computer was asleep at 22:00

- **macOS:** launchd runs a missed job as soon as the Mac wakes. If it wakes after
  midnight, that day's budget has already reset.
- **Windows:** Task Scheduler skips a run it missed.
- **Linux:** cron skips a missed run.

An earlier `time` (e.g. `20:00`) gives a margin, if you don't usually order after that.

## "10bis rejected the request: טעינת קרדיט נכשלה"

10bis refused the transfer. This usually means 10bis changed the request format, or the
amount wasn't allowed. Run `tenbis-credit run --dry-run` to see the amount, try moving it
by hand in the app, and
[open an issue](https://github.com/netanelbarel/tenbis-credit/issues) with the error text.

## `pipx upgrade` says I'm already on the latest version

PyPI's index is cached for a few minutes after a release. Use:

```
pipx install --force "tenbis-credit==X.Y.Z" --pip-args="--no-cache-dir"
```

## Garbled `✓` or `₪` on Windows

Older Windows consoles can't show these characters. Since 0.2.0 the tool prints them as
UTF-8 and never crashes; in the classic console they may look garbled. Windows Terminal
shows them correctly.

## Notifications don't appear

- **macOS:** allow notifications for "Script Editor" in System Settings → Notifications.
- **Linux:** needs `notify-send` (package `libnotify-bin` on Debian/Ubuntu).
- Or turn them off with `"notify": false`. The log still records everything.

## Start over

```
tenbis-credit uninstall --yes
tenbis-credit setup
```
