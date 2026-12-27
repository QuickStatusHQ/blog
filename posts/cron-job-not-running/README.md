---
title: "Cron job not running? The log can look fine"
seo_title: "Cron job not running: 10 causes, tested"
description: "First find out whether cron tried to start your job, then look at the command. Six of the jobs we broke left the same kind of log line as a healthy one."
section: Troubleshooting
cover:
  label: "cron"
  chain:
    steps:
      - { text: "schedule", state: ok }
      - { text: "CMD logged", state: ok }
      - { text: "script", state: fail }
next:
  - slug: github-actions-cron-delay
    when: "The schedule is on GitHub Actions"
  - slug: php-cron-job
    when: "The job is a PHP script"
  - slug: cron-job-every-5-minutes
    when: "You are not sure the schedule is right"
date: "2026-12-17"
validated: "2026-12-17"
# Target keyword: cron job not running (secondary: crontab not working, cron job is not running).
# Page one on 2026-12-17: Stack Overflow, Server Fault, Ask Ubuntu, DreamHost, OneUptime, Pulsetic, Cronitor. Checklists; none shows which failures leave no trace.
---

Find out whether cron started the command before you change anything. If the log has a `CMD` line at the right time, cron tried to run the job, so look at the command next. If there is no line, look at cron itself, the schedule, and the crontab file.

A `CMD` line proves only that cron tried. It does not say whether the command worked. We broke cron jobs on purpose on Debian 12 and Ubuntu 24.04. Six of the broken jobs logged the same kind of `CMD` line as a healthy one.

## 1. Did cron try to start it?

```
journalctl -t CRON -t cron --since "1 hour ago"
grep -i cron /var/log/syslog
```

Use whichever your system has. Keep the `-i`: jobs are logged as `CRON`, but errors about crontab files are logged as `cron`. On Red Hat based systems, use `journalctl -u crond` or read `/var/log/cron`.

| Broken on purpose | What the log showed |
| --- | --- |
| Command not on cron's `PATH` | `CMD`, same as a healthy job |
| Script not executable | `CMD`, same as a healthy job |
| Script saved with Windows line endings | `CMD`, same as a healthy job |
| Relative path that does not exist | `CMD`, same as a healthy job |
| Script exits with an error | `CMD`, same as a healthy job |
| `%` in the command | `CMD`, cut off at the `%` |
| `/etc/cron.d` file with a dot in its name | Nothing |
| `/etc/cron.d` line without a user | `Syntax error, this crontab file will be ignored` |
| `/etc/cron.d` file without a final newline | `Missing newline before EOF, this crontab file will be ignored` |
| `/etc/cron.d` file writable by everyone | `INSECURE MODE (group/other writable)` |

Go to step 2 if there is a `CMD` line, and to step 3 if there is not.

## 2. There is a CMD line: check the command

The command may have failed, or it may have worked and written its result somewhere you did not expect. Cron throws the output away unless you keep it. With no mail program installed, Ubuntu logged `No MTA installed, discarding output`. Send the output to a file:

```
* * * * * /opt/app/report.sh >> /tmp/report.log 2>&1
```

Wait for one run and read the file. These are the messages we got:

| Message | Cause | Fix |
| --- | --- | --- |
| `mytool: not found` | The command is not on cron's `PATH` | Use the full path, or set `PATH=` at the top of the crontab |
| `report.sh: Permission denied` | The script is not executable | `chmod +x report.sh` |
| `report.sh: not found`, but the file exists | Windows line endings after `#!/bin/sh` | `sed -i 's/\r$//' report.sh` |
| `can't cd to reports` | Cron starts in the home directory | Use absolute paths |

If the command contains a `%`, check that first. Cron ends the command at the first `%`, so `echo $(date +%F)` is logged as `echo $(date +)`. Write it as `\%`.

Cron does not use the `PATH` from your shell. On Debian 12 it was `/usr/bin:/bin`. On Ubuntu 24.04 it came from `/etc/environment`, which is longer but still leaves out directories you added in `.bashrc` or `.profile`.

To reproduce the failure without waiting for the clock, run the command with a bare environment. On Ubuntu, use the `PATH` from `/etc/environment` instead:

```
env -i HOME="$HOME" LOGNAME="$LOGNAME" PATH=/usr/bin:/bin SHELL=/bin/sh /bin/sh -c 'mytool'
```

A command that works in your terminal and fails here depends on something your login shell sets.

## 3. There is no CMD line: check cron and the entry

Make sure the scheduled time has passed and that you are reading the right log. Then work down this list and stop at the first match.

1. **Is cron running?** `systemctl status cron`. Containers usually do not start it.
2. **Is the entry in the crontab you think it is?** `crontab -l` shows yours. `sudo crontab -l` shows root's. They are different files.
3. **Is the schedule valid?** On x86 servers, `crontab` refuses a bad field with an error such as `bad minute`. On ARM servers it may not: Debian 12 and Ubuntu 24.04 installed `61 * * * * echo hi` without an error, never ran it, and logged nothing. On ARM, read the five fields yourself.
4. **Is it a file in `/etc/cron.d`?** The name must not contain a dot, so `backup.sh` or `my.job` is skipped without a message. The line needs a user after the five time fields, and the file needs a newline at the end.
5. **Is the time zone what you expect?** Cron uses the server's, and many servers are on UTC. Compare with `date`. If the server observes daylight saving time, avoid scheduling in the hour that changes.
6. **Was the machine on at that time?** Cron does not catch up on runs missed while a server was off or asleep. `anacron` does, for daily jobs and longer.

## 4. Make cron log failures

Cron on Debian and Ubuntu can log exit codes, but it is off by default. Set this in `/etc/default/cron`, then run `sudo systemctl restart cron`:

```
EXTRA_OPTS='-L 5'
```

The same broken jobs now say so:

```
(CRON) error (grandchild #3568 failed with exit status 127)
(CRON) error (grandchild #3564 failed with exit status 126)
(CRON) error (grandchild #3566 failed with exit status 1)
```

127 is a command that was not found, which includes the line-endings case. 126 is a file that cannot be executed. Other codes come from your script.

## 5. Find out next time without looking

A log only helps when somebody reads it, and four of the failures above never start a command, so there is no exit code to log. The check that covers all of them works the other way round: the job reports when it succeeds, and the alarm is silence.

```
0 3 * * * /opt/app/report.sh && curl -fsS -m 10 --retry 3 https://example.com/ping/your-job
```

Replace the address with the one your monitor gives you. `&&` means the request only goes out after a successful run. If cron is stopped, the entry is ignored, or the script fails, no request arrives.

## Setting it up in QuickStatus.dev

Click **Add check**, then **Heartbeat**. Set **Expected every** to how often the job runs, up to 1 day. Set **Grace** a little above the job's longest normal run. Then put the ping URL in the line above. Add `/fail` to the URL to report a failed run straight away.

The [cron expression generator](/tools/cron-expression-generator/) explains what a schedule means and shows its next runs, which is a quick way to catch a wrong field.

A job that fails silently needs something outside the server listening for it. [Cron job monitoring](/cron-job-monitoring/) shows the setup for crontab, Kubernetes, and backups.
