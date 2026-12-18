# Validation summary

Status
validated

Date: 2026-12-18

Host: `jenkins/jenkins:lts-jdk17` on Docker Desktop (ARM), Jenkins 2.541.3, OpenJDK 17.0.18, setup wizard skipped, no plugins beyond the image's defaults.

## What was checked

Schedules were evaluated in the script console (`/scriptText`) with `hudson.scheduler.CronTabList.create(spec, Hash.from(jobName))`, stepping minute by minute from 2026-12-19 00:00 UTC and printing each matching minute. Save-time messages come from `TimerTrigger.DescriptorImpl.doCheckSpec`, the check behind the form field. A freestyle job with **Build periodically** `* * * * *` and one shell step tested real runs.

## 1. H schedules

```
H/5 * * * *   job=nightly-report   00:03 00:08 00:13 00:18
H/5 * * * *   job=deploy-check     00:04 00:09 00:14 00:19
*/5 * * * *   any job              00:00 00:05 00:10 00:15
H/15 * * * *  job=nightly-report   00:13 00:28 00:43 00:58
H * * * *     job=nightly-report   00:13 01:13 02:13
@hourly       job=nightly-report   00:13 01:13 02:13
H H(0-3) * * * job=nightly-report  00:13 (each day)
H/7 * * * *   job=nightly-report   00:03 00:10 00:17 00:24 00:31 00:38 00:45 00:52 00:59 01:03
```

## 2. Form messages

```
*/5 * * * *      WARNING: Spread load evenly by using 'H/5 * * * *' rather than '*/5 * * * *'
H/5 * * * *      OK
* * * * *        WARNING: Do you really mean "every minute" when you say "* * * * *"? Perhaps you meant "H * * * *" to poll once per hour
0 * * * *        WARNING: Spread load evenly by using 'H * * * *' rather than '0 * * * *'
61 * * * *       ERROR: Invalid input: "61 * * * *": line 1:2: 61 is an invalid value. Must be within 0 and 59
0 */5 * * * ?    ERROR: Invalid input: "0 */5 * * * ?": line 1:12: token recognition error at: '?'
0 0/5 * * * *    ERROR: Invalid input: "0 0/5 * * * *": line 1:3: mismatched input '/' expecting {WS, ','}
H/5 * * *        ERROR: Invalid input: "H/5 * * *": line 1:9: mismatched input '<EOF>' expecting {WS, '/', ','}
TZ=Asia/Almaty\nH 9 * * 1-5     OK
@daily           OK
H/5 * * * *\nH 3 * * *        OK
```

Jenkins prints the quotes as typographic quotes; they are shown straight here.

## 3. Runs across a restart

```
build 1   18:06:00
build 2   18:07:00
docker stop jenkins     18:07:39
docker start jenkins    18:11:09 (container StartedAt)
build 3   18:12:00
```

No builds for 18:08 to 18:11 were created after the restart.

## 4. Not run

- Pipeline `triggers { cron() }`, scripted `pipelineTriggers`, the first-run requirement for new triggers, and the `post { success / failure }` ping were not run: the bare image has no Pipeline plugin.
- The controller-time-zone default was not tested; the `TZ=` line was only validated, not run.
