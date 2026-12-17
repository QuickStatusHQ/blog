# Validation summary

Status
validated

Date: 2026-12-17

Host: throwaway containers on ARM (aarch64) and x86 (x86_64, emulated by Docker Desktop), debian:12 (cron 3.0pl1-162) and ubuntu:24.04 (cron 3.0pl1-184ubuntu2)

## What was checked

Each failure in the post was created in a fresh container with cron and rsyslog running, left for at least one minute, and compared with a healthy job. Both systems gave the same results on both processors, except where noted. The log lines below are from Debian on ARM.

## 1. Log lines with default settings

```
CRON[3600]: (root) CMD (echo ok >> /lab/control.out)     healthy
CRON[3595]: (root) CMD (mytool)                          not on PATH
CRON[3597]: (root) CMD (/lab/noexec.sh)                  not executable
CRON[3594]: (root) CMD (/lab/crlf.sh)                    CRLF line endings
CRON[3596]: (root) CMD (cd reports && echo ok >> ...)    missing relative path
CRON[3599]: (root) CMD (/lab/fails.sh)                   exits 1
CRON[3598]: (root) CMD (echo $(date +)                   % in the command
cron[3538]: (*system*nouser) ERROR (Syntax error, this crontab file will be ignored)
cron[3538]: (*system*nonewline) ERROR (Missing newline before EOF, this crontab file will be ignored)
cron[3538]: (*system*writable) INSECURE MODE (group/other writable) (/etc/cron.d/writable)
```

`/etc/cron.d/my.job` produced no line and did not run. Only the healthy jobs wrote their output files.

Ubuntu also logged `(CRON) info (No MTA installed, discarding output)`. On Debian, installing cron pulled in a mail program, so the output went to local mail.

## 2. Error text

```
/bin/sh: 1: mytool: not found
/bin/sh: 1: /lab/noexec.sh: Permission denied
/bin/sh: 1: /lab/crlf.sh: not found
/bin/sh: 1: cd: can't cd to reports
```

With cron running as a systemd service, `PATH` was `/usr/bin:/bin` on Debian. On Ubuntu, whose service starts cron with `-P`, it was the value in `/etc/environment`:

```
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
```

A command in `/opt/bin` gave `mytool: not found` on both. The `env -i` command in the post gave the same message and exit code 127.

## 3. A bad schedule depends on the processor

```
                       ARM (aarch64)                          x86 (x86_64)
61 * * * * echo hi     install: exit 0, crontab -n: exit 0    "bad minute", exit 1
x * * * * echo hi      install: exit 0, crontab -n: exit 0    "bad minute", exit 1
```

Same results on Debian 12 and Ubuntu 24.04, with the same cron package versions. On ARM, a crontab with a `61` line between two good ones installed with exit 0. Both good lines ran. The `61` line did not run and logged nothing.

A user crontab without a final newline is refused on both: `new crontab file is missing newline before EOF, can't install.`

## 4. Exit codes with `-L 5`

```
not on PATH 127    CRLF 127    not executable 126    exits 1: 1    missing directory 2    % 2
```

Setting `EXTRA_OPTS='-L 5'` in `/etc/default/cron` and running `systemctl restart cron` was checked on both systems under systemd. The service came back as `cron -f -L 5` on Debian and `cron -f -P -L 5` on Ubuntu, and failed jobs logged their exit status.

## 5. Not run

- The systemd checks (the `PATH` value and restarting the service) were run on ARM only.
- The Red Hat names in step 1 (`crond`, `/var/log/cron`), daylight saving time, and `anacron` were not tested.
