```
 ██████╗██████╗  ██████╗ ███╗   ██╗████████╗ █████╗ ██████╗ 
██╔════╝██╔══██╗██╔═══██╗████╗  ██║╚══██╔══╝██╔══██╗██╔══██╗
██║     ██████╔╝██║   ██║██╔██╗ ██║   ██║   ███████║██████╔╝
██║     ██╔══██╗██║   ██║██║╚██╗██║   ██║   ██╔══██║██╔══██╗
╚██████╗██║  ██║╚██████╔╝██║ ╚████║   ██║   ██║  ██║██████╔╝
 ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝   ╚═╝   ╚═╝  ╚═╝╚═════╝
```

[![arb](https://img.shields.io/badge/arb-package-05d9e8?style=flat-square)](https://github.com/MenkeTechnologies/arb)
![type](https://img.shields.io/badge/self--sourcing-dashboard-9b5de5?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-ff2a6d?style=flat-square)

### `EVERY CRON JOB IN YOUR CRONTAB, POLLED LIVE`

> *"The schedule you forgot you wrote, back on screen and refreshing itself."*

A self-sourcing `arb` dashboard for the current user's scheduled cron jobs. It runs `crontab -l` on its own 10-second timer and lists every line of your personal crontab live — nothing needs to be piped in. This is an `arb` package: a dashboard for [`arb`](https://github.com/MenkeTechnologies/arb), the pipeline-to-TUI language on the fusevm bytecode VM.

### [`arb`](https://github.com/MenkeTechnologies/arb) &middot; [`arb-registry`](https://github.com/MenkeTechnologies/arb-registry)

---

## Table of Contents

- [\[0x00\] Overview](#0x00-overview)
- [\[0x01\] Install](#0x01-install)
- [\[0x02\] Usage](#0x02-usage)
- [\[0x03\] The Spec](#0x03-the-spec)
- [\[0x04\] How It Works](#0x04-how-it-works)
- [\[0xFF\] License](#0xff-license)

## [0x00] OVERVIEW

`crontab` is a live view of the current user's scheduled cron jobs. It shells out to `crontab -l`, splits the output into lines, and renders each entry in a list widget that refreshes on a timer — so the schedule you registered days ago stays visible and current without you re-running anything.

## [0x01] INSTALL

```sh
arb install crontab
arb search crontab
```

Installs from the [`arb-registry`](https://github.com/MenkeTechnologies/arb-registry) git index.

## [0x02] USAGE

```sh
arb crontab              # run the dashboard (self-sourcing)
arb crontab --serve      # serve as a browser dashboard
arb crontab --html > crontab.html   # emit a static HTML dashboard
```

## [0x03] THE SPEC

```arb
# crontab — The current user's scheduled cron jobs, self-sourced from `crontab -l`.
! crontab -l every 10s
list .crontab
source .crontab { in }
grid .crontab -row 0 -col 0
```

- `! crontab -l every 10s` is the self-source: it runs `crontab -l` every 10 seconds and feeds that command's stdout into the `.crontab` stream, so the dashboard supplies its own data.
- `list .crontab` declares a list widget bound to the `.crontab` stream, rendering each incoming line as a row.
- `source .crontab { in }` is the query pipeline for the stream; `in` takes the raw stdin lines from the self-source and passes them through to the widget.
- `grid .crontab -row 0 -col 0` places the list at row 0, column 0 of the dashboard grid.

## [0x04] HOW IT WORKS

The `!` self-source fires `crontab -l` on its 10-second timer and pushes the process stdout into the `.crontab` stream; the `source .crontab { in }` pipeline shapes those lines and hands them to the `list` widget, which redraws on each tick. `arb` lowers the pipeline compute to the fusevm bytecode VM with Cranelift JIT, so the polling loop and stream shaping run as compiled bytecode rather than an interpreted script.

## [0xFF] LICENSE

MIT.
