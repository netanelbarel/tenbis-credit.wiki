# Configuration

`tenbis-credit setup` writes the settings for you. To change them later, edit
`config.json` and, if you changed `days` or `time`, run `tenbis-credit schedule install`
again.

## Where files live

| | macOS / Linux | Windows |
|---|---|---|
| Settings (`config.json`) and login session (`cookies.txt`) | `~/.config/tenbis-credit/` | `%APPDATA%\tenbis-credit\` |
| Run history (`log.jsonl`) and scheduler output | `~/.local/state/tenbis-credit/` | `%LOCALAPPDATA%\tenbis-credit\` |

`XDG_CONFIG_HOME` and `XDG_STATE_HOME` are respected on Linux and macOS. Set
`TENBIS_CREDIT_HOME` to put everything in one folder, which is handy for testing.

## Settings

```json
{
  "email": "dana@example.com",
  "mode": "auto",
  "days": ["sun", "mon", "tue", "wed", "thu"],
  "time": "22:00",
  "min_amount": 1.0,
  "max_amount_per_run": 1000.0,
  "notify": true,
  "endpoints": {}
}
```

| Key | Default | Meaning |
|---|---|---|
| `email` | set by `login` | The 10bis account. Used to log in again |
| `mode` | `auto` | `auto`: each card by its [budget type](Budget-Types). `monthly`: every card only on the month's last work day. `daily` from 0.1.x means `auto` |
| `days` | `sun`…`thu` | Days the schedule runs. Any of `sun mon tue wed thu fri sat` |
| `time` | `22:00` | Local time, 24-hour. Keep it before midnight |
| `min_amount` | `1` | Skip a card when less than this is available |
| `max_amount_per_run` | `1000` | Safety cap per card per run, in ₪ |
| `notify` | `true` | Desktop notifications |
| `endpoints` | `{}` | Override a 10bis URL if 10bis moves one. Only full `https://` URLs are used. Keys: `send_code`, `verify_code`, `report`, `refresh`, `load_credit` |

## Examples

**Run at 21:30:**

```json
"time": "21:30"
```
```
tenbis-credit schedule install
```

**Your company's work week is Monday to Friday:**

```json
"days": ["mon", "tue", "wed", "thu", "fri"]
```

**Turn off notifications:** `"notify": false`

## Scheduler details

| OS | Scheduler | What's installed |
|---|---|---|
| macOS | launchd | `~/Library/LaunchAgents/io.github.tenbis-credit.plist` |
| Linux | cron | A line in your crontab ending with `# tenbis-credit` |
| Windows | Task Scheduler | A task named `tenbis-credit` |

Each one runs `python -m tenbis_credit run` with the Python that tenbis-credit is installed
in. `tenbis-credit schedule remove` removes it.
