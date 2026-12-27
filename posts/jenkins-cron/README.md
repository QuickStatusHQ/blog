---
title: "Cron jobs in Jenkins: use H/5, not */5"
seo_title: "Cron job in Jenkins: syntax, H, and examples"
description: "Use H/5 instead of */5 in Jenkins, so your jobs don't all start at the same minute. Also worth knowing: runs that fall during a restart are skipped silently."
section: Monitoring
cover:
  label: "H/5"
  chain:
    steps:
      - { text: "build", state: ok }
      - { text: "restart", state: fail }
      - { text: "skipped", state: skip }
next:
  - slug: cron-job-every-5-minutes
    when: "You need the plain cron syntax"
  - slug: github-actions-cron-delay
    when: "The schedule is on GitHub Actions"
  - slug: cron-job-not-running
    when: "A system crontab job does not run"
date: "2026-12-18"
validated: "2026-12-18"
# Target keyword: cron job in jenkins (secondary: jenkins cron syntax, jenkins build periodically, jenkins cron every 5 minutes).
# Page one on 2026-12-18: CodeProject, DZone, Perficient, LinuxHint, StackAbuse, GeeksforGeeks, ShellHacks, Jenkins JIRA. Syntax tables; none shows Jenkins' own warnings or what happens to runs during a restart.
---

Jenkins runs a job on a schedule from a 5-field cron line: **Build periodically** in a freestyle job, or `triggers { cron('...') }` in a pipeline. Use `H` instead of a fixed minute. `H/5 * * * *` runs every 5 minutes at minutes picked from the job's name, so a hundred jobs do not all start at :00. Plain `*/5 * * * *` works too, but Jenkins warns about it.

We tested the schedule rules in the script console of Jenkins 2.541.3 and ran a real job on a timer.

## 1. Where the line goes

In a freestyle job, open **Configure**, go to **Build Triggers**, tick **Build periodically**, and type the schedule.

Pipeline jobs take the same line in code. The two snippets below follow the Jenkins documentation; our test ran a freestyle job, because the bare Jenkins image has no Pipeline plugin. In a declarative pipeline, put it in `triggers`:

```groovy
pipeline {
  agent any
  triggers { cron('H/5 * * * *') }
  stages {
    stage('Sync') { steps { sh './sync.sh' } }
  }
}
```

In a scripted pipeline, set it with `properties`:

```groovy
properties([pipelineTriggers([cron('H/5 * * * *')])])
```

Jenkins reads a pipeline's trigger from the Jenkinsfile when the pipeline runs, so start it once by hand after you change the schedule.

## 2. What H does

`H` stands for "hash". Jenkins turns the job's name into a fixed number and uses it to pick the minute. The same job always gets the same minutes, and different jobs get different ones:

| Schedule | Job | Ran at |
| --- | --- | --- |
| `H/5 * * * *` | nightly-report | :03, :08, :13, :18 |
| `H/5 * * * *` | deploy-check | :04, :09, :14, :19 |
| `*/5 * * * *` | any job | :00, :05, :10, :15 |
| `H * * * *` | nightly-report | :13 every hour |
| `@hourly` | nightly-report | :13 every hour |
| `H H(0-3) * * *` | nightly-report | 00:13 every day |

`@hourly` is the same as `H * * * *`, and `@daily` is accepted too. `H(0-3)` limits the hash to a range, here one time between midnight and 3:59. That is the usual way to write "once a night, at some quiet hour".

`H/7` behaves like `*/7` in plain cron: it ran at :03, :10, and so on up to :59, then at :03 again, only 4 minutes later. Use a step that divides 60 if the gap must stay even.

## 3. The warnings and errors Jenkins shows

Jenkins checks the line when you save it. These are the messages we got:

| You typed | Jenkins said |
| --- | --- |
| `*/5 * * * *` | Warning: Spread load evenly by using 'H/5 * * * *' rather than '*/5 * * * *' |
| `0 * * * *` | Warning: Spread load evenly by using 'H * * * *' rather than '0 * * * *' |
| `* * * * *` | Warning: Do you really mean "every minute" when you say "* * * * *"? Perhaps you meant "H * * * *" to poll once per hour |
| `61 * * * *` | Error: 61 is an invalid value. Must be within 0 and 59 |
| `0 0/5 * * * *` | Error: mismatched input '/' |
| `0 */5 * * * ?` | Error: token recognition error at: '?' |
| `H/5 * * *` | Error: mismatched input '<EOF>' |

A warning still saves and runs as typed. The errors in the middle come from schedules copied from Quartz or Spring, which have a seconds field and use `?`. Jenkins uses 5 fields only: drop the first field and replace `?` with `*`.

## 4. Time zone and several schedules

A schedule runs in the Jenkins controller's time zone. To use another one for a single job, put a `TZ=` line first:

```
TZ=Asia/Almaty
H 9 * * 1-5
```

That runs once between 9:00 and 9:59 Almaty time on weekdays. You can also put several schedules on separate lines, such as `H/5 * * * *` and `H 3 * * *` in one box. Jenkins accepted both forms.

## 5. Runs during a restart are skipped

Jenkins does not catch up on runs it missed. We ran a job on `* * * * *` and stopped the controller for three and a half minutes:

| Build | Started |
| --- | --- |
| 1 | 18:06:00 |
| 2 | 18:07:00 |
| (Jenkins stopped at 18:07:39, started at 18:11:09) | |
| 3 | 18:12:00 |

The runs due at 18:08, 18:09, 18:10, and 18:11 never happened, and nothing in the job's history shows that they were due. A nightly job whose time falls inside an upgrade or a crash is skipped the same way, and its history just looks one day shorter.

Use `H` so jobs spread out, check the warning under the box, and remember that Jenkins does not catch up after a restart.

## Know when a scheduled build did not happen

A skipped run leaves nothing to alert on inside Jenkins: there is no failed build, just one that never started. That is why the check has to live outside Jenkins and wait to hear from the job.

In QuickStatus.dev, click **Add check**, then **Heartbeat**. Set **Expected every** to the job's interval and **Grace** a little above its longest normal build. Then make the last step of the job call the ping URL:

```groovy
post {
  success { sh 'curl -fsS -m 10 --retry 3 https://example.com/ping/your-job' }
  failure { sh 'curl -fsS -m 10 --retry 3 https://example.com/ping/your-job/fail' }
}
```

Replace the address with your ping URL. A failed build reports at once through `/fail`. A build that never started sends nothing, and the heartbeat marks the check down when the grace period runs out.

The build that should have run during last night's restart will not tell you it is missing. [Start with 10 free checks](/pricing/).
