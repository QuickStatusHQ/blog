# Validation summary

Status
validated

Date: 2026-12-18

Host: two containers on Docker Desktop (ARM), each with Debian's cron package installed and running in the foreground:

- `debian:12` (x86_64 image, emulated) with `php-cli`: PHP 8.2.37, `/usr/bin/php`
- `php:8.3-cli`: PHP 8.3.38, `/usr/local/bin/php`

Both containers were started with `-e DB_HOST=db.internal`.

## What was checked

One crontab per container, every line on `* * * * *`, each writing stdout and stderr to its own file:

```
php /lab/app/job.php plain
<full path> /lab/app/job.php fullpath
<full path> /lab/app/relative.php      require 'config.php';
<full path> /lab/app/dot.php           require './config.php';
<full path> /lab/app/read.php          file_get_contents('data.txt')
<full path> /lab/app/dir.php           require __DIR__ . '/config.php';
<full path> /lab/app/env.php           getenv('DB_HOST')
<full path> /lab/app/slow.php overlap  sleep(150)
flock -n /tmp/slow.lock <full path> /lab/app/slow.php locked
```

`config.php` and `data.txt` sit next to the scripts in `/lab/app`.

## 1. Results (both containers unless noted)

```
plain (bare php)   Debian: ran, cwd=/root      Docker image: /bin/sh: 1: php: not found
fullpath           ran, cwd=/root
relative.php       ran (bare name found in the script's folder)
dot.php            PHP Fatal error:  Uncaught Error: Failed opening required './config.php' (include_path='.:/usr/share/php')     (Debian)
                   Warning: require(./config.php): Failed to open stream: No such file or directory                              (Docker image)
read.php           read=false, Warning: file_get_contents(data.txt): Failed to open stream: No such file or directory
dir.php            ran
env.php            DB_HOST=false
```

Debian's CLI wrote warnings as `PHP Warning:`; the Docker image wrote `Warning:`.

`php -r 'echo ini_get("max_execution_time");'` printed `0` (Debian).

## 2. Overlap

Docker image, without the lock:

```
18:03:01 start pid 1008
18:04:01 start pid 1041
18:05:01 start pid 1064
18:05:31 end pid 1008
18:06:01 start pid 1093
```

With `flock -n`:

```
18:03:01 start pid 1014
18:05:31 end pid 1014
18:06:01 start pid 1096
```

The runs due at 18:04 and 18:05 found the lock held and exited before PHP started. Debian showed the same pattern.

## 3. Not run

- Setting `DB_HOST=` as a line in the crontab, `set_time_limit()`, and `exit(1)` with `&&` were not tested.
- Laravel's scheduler, cPanel and other hosting control panels were not tested.
