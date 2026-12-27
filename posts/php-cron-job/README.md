---
title: "Cron job in PHP: what changes when cron runs your script"
seo_title: "Cron job in PHP: run a script on a schedule"
description: "A PHP script that works in your terminal can still fail under cron. Check the path to PHP, the folder it runs in, its environment and runs that overlap."
section: Troubleshooting
cover:
  label: "PHP"
  chain:
    steps:
      - { text: "cron", state: ok }
      - { text: "php", state: ok }
      - { text: "./config", state: fail }
next:
  - slug: cron-job-not-running
    when: "Cron does not start the job at all"
  - slug: cron-job-every-5-minutes
    when: "You need a different schedule"
date: "2026-12-18"
validated: "2026-12-18"
# Target keyword: cron job in php (secondary: php cron job, run php script with cron, php cron not working).
# Page one on 2026-12-18: Cronitor, Better Stack, Cloudways, IONOS, Liquid Web, hosting.com, A2 Hosting. Setup steps; none tests what differs between the terminal and cron.
---

To run a PHP script on a schedule, add a crontab line that calls the PHP binary and the script by their full paths, and sends the output to a log:

```
*/5 * * * * /usr/bin/php /var/www/app/cron.php >> /var/log/app-cron.log 2>&1
```

Most scripts that work in the terminal and fail under cron hit one of four differences: where `php` is, which directory the script runs in, which environment variables it sees, and what happens when a run takes longer than the schedule. We ran the same scripts under cron with Debian's PHP 8.2 and the official `php:8.3-cli` Docker image, and recorded each one.

## 1. Add the line

Find the PHP binary first:

```
command -v php
```

Then open your crontab with `crontab -e` and use that path. Each user has their own crontab, so add the line as the user that owns the files the script writes, not as root unless it needs root.

## 2. Call php by its full path

| Setup | Where php is | `php` in the crontab line |
| --- | --- | --- |
| Debian or Ubuntu package (`php-cli`) | `/usr/bin/php` | worked |
| Official `php` Docker image | `/usr/local/bin/php` | `/bin/sh: 1: php: not found` |

Cron runs with a short `PATH`, usually `/usr/bin:/bin`. A PHP installed somewhere else, such as `/usr/local/bin`, a version manager, or a control panel's own build, is not found. The full path from `command -v php` works everywhere.

## 3. Build paths from the script's folder

Cron starts the script in the user's home directory, not in the script's folder. Our script reported `cwd=/root`. What happened to relative paths:

| In the script | Under cron |
| --- | --- |
| `require 'config.php';` | worked |
| `require './config.php';` | Failed. Debian's PHP 8.2: `Failed opening required './config.php'`. The `php:8.3-cli` image: `Warning: require(./config.php): Failed to open stream` |
| `file_get_contents('data.txt')` | `Failed to open stream: No such file or directory`, returned `false` |
| `require __DIR__ . '/config.php';` | worked |

The first line worked only because PHP also looks in the calling script's own folder when the name has no `./`. Anything that starts with `./`, and anything that is not an include, such as reading a file or writing a cache, uses the home directory. Build every path from `__DIR__`:

```php
$data = file_get_contents(__DIR__ . '/data.txt');
```

## 4. Environment variables are not there

We set `DB_HOST` in the container's environment. Under cron, `getenv('DB_HOST')` returned `false`. Cron does not load your shell's profile, so variables set in `.bashrc`, `.profile`, or a container's environment do not reach the script.

Read settings from a file at a fixed path, built from `__DIR__`, or set the variable in the crontab above the job:

```
DB_HOST=db.internal
*/5 * * * * /usr/bin/php /var/www/app/cron.php >> /var/log/app-cron.log 2>&1
```

## 5. Long runs overlap

PHP on the command line has no time limit: `max_execution_time` was `0`. Cron does not wait for the last run either. A script that took 150 seconds on a one-minute schedule had three copies running at once. Wrap it in `flock` so a new run exits while the old one is still going:

```
* * * * * flock -n /tmp/app-cron.lock /usr/bin/php /var/www/app/cron.php >> /var/log/app-cron.log 2>&1
```

With the lock, only one copy ran at a time. If a stuck run should not block the next ones forever, put your own limit at the top of the script with `set_time_limit(240);`.

## 6. See the errors

Without the `>> ... 2>&1` at the end, cron throws the output away, and PHP's warnings with it. With it, every warning above landed in the log file. Debian's PHP wrote them as `PHP Warning:` lines; the Docker image's PHP wrote `Warning:`. Run the job once, open the log, and only then trust it.

Frameworks need only one line. Laravel's scheduler, for example, is started by one cron entry that runs every minute; see the [Laravel scheduling docs](https://laravel.com/docs/scheduling#running-the-scheduler). The rules above still apply to that line.

Full path to `php`, paths from `__DIR__`, settings from a file, a lock for long runs, and a log: then the script behaves the same under cron as in your terminal.

## Know when the script stops running

The log shows what happened when someone reads it. A script that stops running, because cron stopped, the line was removed, or PHP was upgraded to a new path, writes nothing at all.

In QuickStatus.dev, click **Add check**, then **Heartbeat**. Set **Expected every** to the job's interval and **Grace** a little above its longest normal run. Then add the ping after the command:

```
*/5 * * * * /usr/bin/php /var/www/app/cron.php && curl -fsS -m 10 --retry 3 https://example.com/ping/your-job
```

Replace the address with your ping URL. `&&` sends the ping only when PHP exits with 0, so call `exit(1);` in the script when the work fails. Add `/fail` to the URL to report a failure straight away. If you cannot change the crontab, send the request from the end of the script instead. [Cron job monitoring](/cron-job-monitoring/) has more setups.

A PHP job that stopped running last week looks just like one with nothing to do. [Start with 10 free checks](/pricing/).
