---
title: "Cron job every 5 minutes: */5, and when it actually runs"
seo_title: "Cron job every 5 minutes: */5 * * * * explained"
description: "*/5 * * * * runs at :00, :05, :10 by the clock, not 5 minutes after you save it. We ran five schedules side by side and logged the minute each one fired."
section: Monitoring
cover:
  label: "*/5"
  chain:
    steps:
      - { text: "saved 17:54", state: plain }
      - { text: "17:55", state: ok }
      - { text: "18:00", state: ok }
next:
  - slug: cron-job-not-running
    when: "The job does not run at all"
  - slug: jenkins-cron
    when: "The schedule is in Jenkins"
  - slug: github-actions-cron-delay
    when: "The schedule is on GitHub Actions"
date: "2026-12-18"
validated: "2026-12-18"
# Target keyword: cron job every 5 minutes (secondary: cron job every five minutes, cron job run every 5 minutes, cron job expression every 5 minutes).
# Page one on 2026-12-18: Linuxize, UptimeRobot, NameHero, OnlineOrNot, Better Stack, Beekeeper Studio, dev.to. All give */5; none logs when the runs land or shows the */7 gap.
---

To run a cron job every 5 minutes, use `*/5 * * * *`. It runs at minute 0, 5, 10, and so on up to 55, every hour, by the clock. It does not count 5 minutes from when you saved the crontab or from when the last run finished. In our test, a job installed at 17:54:50 ran for the first time at 17:55:01.

## 1. The line

Open your crontab with `crontab -e` and add:

```
*/5 * * * * /usr/local/bin/sync-orders >> /var/log/sync-orders.log 2>&1
```

Use the full path to the command. Cron runs with a short `PATH`, so a command that works in your terminal can be "not found" under cron. Keep the `>> ... 2>&1` until you have seen it work: without it, cron throws the output away and you cannot tell a failed run from one that never started.

The five fields are minute, hour, day of month, month, and day of week. Only the first one changes here. `*/5` in the minute field means "every minute divisible by 5".

## 2. When the runs land

We installed five schedules on Debian 12 at the same moment and logged the time each one ran over 17 minutes:

| Schedule | Ran at |
| --- | --- |
| `*/5 * * * *` | 17:55, 18:00, 18:05, 18:10 |
| `0-59/5 * * * *` | 17:55, 18:00, 18:05, 18:10 |
| `2-59/5 * * * *` | 17:57, 18:02, 18:07, 18:12 |
| `*/7 * * * *` | 17:56, 18:00, 18:07 |
| `5 * * * *` | 18:05 only |

Each run started about one second after the minute.

Three things to take from this:

- `*/5` and `0-59/5` are the same schedule. Use whichever is easier to read.
- `2-59/5` keeps the 5-minute spacing but moves it to :02, :07, :12. That is useful when many jobs on one machine use `*/5` and all start at the same second.
- A step that does not divide 60 restarts every hour. `*/7` ran at :56 and then at :00, 4 minutes later, because the count starts again at minute 0. Use a divisor of 60 (1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30) if the gap must be even.

`5 * * * *` is the most common mistake. It means "at minute 5", so it runs once an hour, not every 5 minutes.

## 3. Other intervals

The same rule gives the other common schedules:

| Every | Schedule |
| --- | --- |
| minute | `* * * * *` |
| 2 minutes | `*/2 * * * *` |
| 10 minutes | `*/10 * * * *` |
| 15 minutes | `*/15 * * * *` |
| 30 minutes | `*/30 * * * *` |
| hour, on the hour | `0 * * * *` |
| 5 minutes, 9:00 to 17:55 on weekdays | `*/5 9-17 * * 1-5` |

Cron uses the server's time zone. Check it with `date` before you pick hours. The [cron expression generator](/tools/cron-expression-generator/) shows the next run times of any line, which catches a wrong field before you save it.

## 4. When a run takes longer than 5 minutes

Cron starts the next run on time, whether the last one has finished or not. In a separate test, a job that took 150 seconds on a one-minute schedule had three copies running at once. If two copies at the same time would cause trouble, wrap the command in `flock`:

```
*/5 * * * * flock -n /tmp/sync-orders.lock /usr/local/bin/sync-orders >> /var/log/sync-orders.log 2>&1
```

With `flock -n`, a run that finds the last one still going exits at once, and only one copy runs at a time.

Other schedulers handle the same line differently. Jenkins accepts `*/5` but warns you to use `H/5`, which gives each job its own minutes: see [cron jobs in Jenkins](/blog/jenkins-cron/). GitHub Actions accepts `*/5` but often starts late: see [how late GitHub Actions cron jobs run](/blog/github-actions-cron-delay/).

`*/5 * * * *` is every 5 minutes by the clock. Check the log once after the next :00 or :05 to see it run.

## Know when a run is missed

Checking the log works once. After that, nobody reads it, and a job that stops running looks exactly like a quiet one.

The check that catches it works the other way round: the job reports in after each successful run, and silence is the alarm. In QuickStatus.dev, click **Add check**, then **Heartbeat**. Set **Expected every** to 5 minutes and **Grace** a little above the job's longest normal run. Then add the ping to the line:

```
*/5 * * * * /usr/local/bin/sync-orders && curl -fsS -m 10 --retry 3 https://example.com/ping/your-job
```

Replace the address with your ping URL. `&&` sends the ping only after a successful run, so a failed run, a stopped cron, or a deleted crontab line all end in an alert. Add `/fail` to the URL to report a failure straight away. [Cron job monitoring](/cron-job-monitoring/) has the same setup for Kubernetes and backups.

A job that runs every 5 minutes can be gone for hours before anyone notices. [Start with 10 free checks](/pricing/).
