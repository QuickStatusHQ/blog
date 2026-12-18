# Validation summary

Status
validated

Date: 2026-12-18

Host: `debian:12` (x86_64 image, emulated by Docker Desktop on ARM), cron 3.0pl1 from Debian 12, container time zone UTC.

## What was checked

Five lines were installed in one crontab at 17:54:50 UTC, each appending `date -u +%H:%M:%S` and its own tag to one file. cron ran in the foreground (`cron -f -L 15`) until 18:12.

```
*/5 * * * *     0-59/5 * * * *     */7 * * * *     2-59/5 * * * *     5 * * * *
```

## 1. Runs

```
17:55:01 0-59/5
17:55:01 */5
17:56:01 */7
17:57:01 2-59/5
18:00:01 0-59/5
18:00:01 */5
18:00:01 */7
18:02:01 2-59/5
18:05:01 0-59/5
18:05:01 5-star
18:05:01 */5
18:07:01 */7
18:07:01 2-59/5
18:10:01 0-59/5
18:10:01 */5
18:12:01 2-59/5
```

## 2. Overlap and flock

From the PHP cron test on the same day (see `php-cron-job.md`): a 150-second job on `* * * * *` had three copies running at once; under `flock -n /tmp/slow.lock` only one ran, and the runs that found the lock held wrote nothing.

## 3. Not run

- The other intervals in the table (`*/2`, `*/10`, `*/15`, `*/30`, `0 * * * *`, `*/5 9-17 * * 1-5`) were not run; they follow the same field rules.
- Time zones other than UTC and daylight saving changes were not tested.
