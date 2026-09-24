# Installation

tenbis-credit is a Python command-line app with no dependencies. The recommended way to
install it is **pipx**, which gives it its own isolated environment and puts the
`tenbis-credit` command on your PATH.

## 1. Install pipx (once)

| OS | Command |
|---|---|
| macOS | `brew install pipx && pipx ensurepath` |
| Windows | `py -m pip install --user pipx` then `py -m pipx ensurepath` |
| Ubuntu / Debian | `sudo apt install pipx && pipx ensurepath` |
| Other Linux | `python3 -m pip install --user pipx && python3 -m pipx ensurepath` |

Open a new terminal afterwards so the PATH change takes effect.

## 2. Install tenbis-credit

```
pipx install tenbis-credit
tenbis-credit --version
```

Then continue with [Getting Started](Getting-Started).

### Other ways to install

- **Without pipx:** `pip install --user tenbis-credit` works too, but pipx keeps it separate
  from your other Python packages.
- **Latest code from GitHub:** `pipx install git+https://github.com/netanelbarel/tenbis-credit`

## Upgrading

```
pipx upgrade tenbis-credit
```

Right after a release, PyPI's index can be cached for a few minutes, and `pipx upgrade`
may say you're already up to date. To get a specific version immediately:

```
pipx install --force "tenbis-credit==0.2.0" --pip-args="--no-cache-dir"
```

Your login, settings and schedule are kept across upgrades. The schedule calls the Python
inside the pipx environment, so it picks up the new version automatically.

## Uninstalling

```
tenbis-credit uninstall        # removes the schedule, saved login and settings
pipx uninstall tenbis-credit   # removes the program
```
