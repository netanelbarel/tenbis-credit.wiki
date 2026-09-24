# Security and Privacy

## What's stored, and where

Everything stays in your own user profile. There's no server, account or analytics.

| File | Contains | Protection |
|---|---|---|
| `cookies.txt` | Your 10bis session (the same cookies your browser keeps) | Readable only by you (mode 600) |
| `config.json` | Your email and settings | Readable only by you |
| `log.jsonl` | Time, card's last 4 digits, amounts moved, errors | Your profile |

Locations are listed under [Configuration](Configuration#where-files-live). Your 10bis
password isn't involved at all: login uses the one-time code 10bis sends you.

## What's sent, and to whom

Only to 10bis (`www.10bis.co.il` and `api.10bis.co.il`), and only these requests:

1. Start and finish the one-time-code login
2. Renew the session
3. Read your cards and budget
4. Move an amount to 10bis Credit

Nothing is sent anywhere else. The code is small and has no dependencies, so you can read
all of it in [`src/tenbis_credit/`](https://github.com/netanelbarel/tenbis-credit/tree/main/src/tenbis_credit).

## Worth knowing

- **Anyone who can read your user folder can use your 10bis session**, the same as with a
  browser that's logged in to 10bis. Keep your computer's login protected.
- The tool only moves money **from your budget card to your own 10bis Credit**. It can't
  pay, order, or send money to anyone else.
- `max_amount_per_run` caps each move (1000 ₪ by default).
- `tenbis-credit uninstall` deletes the session and all local data.

## How releases are protected

- The package on PyPI is published only by this repository's release workflow, through
  PyPI Trusted Publishing. No PyPI token exists that could leak.
- A release needs a version tag that only the maintainer can create, and all tests passing
  on macOS, Windows and Linux. The maintainer then approves the publish step manually.
- PyPI keeps a signed record (attestation) of which workflow built each file.
- The `main` branch and release tags can't be force-pushed or deleted. Outside changes
  come in only through reviewed pull requests.
- Every GitHub Action the workflows use is pinned to an exact commit.

## Reporting a security problem

Please don't open a public issue. Use GitHub's private
[security advisory](https://github.com/netanelbarel/tenbis-credit/security/advisories/new)
form instead.
