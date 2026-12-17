---
title: "How late do GitHub Actions cron jobs run?"
seo_title: "GitHub Actions cron delay: 11,306 runs measured"
description: "Across 392 public workflows, the median scheduled run started at least 8 hours and 11 minutes late. How to check yours, and how long to wait before alerting."
section: Monitoring
cover:
  label: "cron"
  chain:
    steps:
      - { text: "03:17", state: ok }
      - { text: "waiting", state: skip }
      - { text: "11:28", state: fail }
next:
  - slug: one-failed-check-is-noise
    when: "My alerts fire when nothing is broken"
  - slug: a-200-that-is-still-down
    when: "The job ran, but did it work?"
date: "2026-12-17"
validated: "2026-12-17"
# Target keyword: github actions cron delay (secondary: github actions scheduled workflow delayed, github actions schedule not running on time).
# Page one on 2026-12-17: forum threads, Medium posts, small monitoring tools. Nobody had a distribution across repositories.
# Data: public/data/github-actions-cron-delay-2026-12.json. scripts/research/github-cron-report.py prints every number here. See validation/github-actions-cron-delay.md.
---

In our sample, the median scheduled GitHub Actions run started at least 8 hours and 11 minutes late. We compared the scheduled time with the time GitHub created each of 11,306 daily runs from 392 public workflows between November 16 and December 15, 2026. At most 21% started within 15 minutes, and at least 70% were more than an hour late.

If your nightly job has been turning up at lunchtime, your YAML is probably fine.

## How late the runs were

| Started | Runs | Share |
| --- | --- | --- |
| Within 5 minutes | 742 | 7% |
| 5 to 15 minutes late | 1,584 | 14% |
| 15 to 60 minutes late | 1,016 | 9% |
| 1 to 6 hours late | 616 | 5% |
| 6 to 12 hours late | 4,747 | 42% |
| More than 12 hours late | 2,601 | 23% |

There is very little in the middle. Of the 392 workflows, 92 had a median delay of 15 minutes or less and 280 had a median above 6 hours. Only one fell between 1 and 6 hours. Your workflow is most likely in one group or the other.

Organization repositories did better: 35% of their workflows were in the on-time group, against 12% for personal accounts. So did repositories with 1,000 stars or more: 46%, against 20% for the rest. We can see the pattern, but not the reason for it.

## It got much worse this year

We took 73 workflows whose schedule has not been edited since early March and measured the same week of each month, the 8th to the 14th.

| Month (2026) | Median delay |
| --- | --- |
| April | 59 minutes |
| May | 1 hour 21 minutes |
| June | 1 hour 53 minutes |
| July | 1 hour 29 minutes |
| August | 57 minutes |
| September | 2 hours 40 minutes |
| October | 4 hours 19 minutes |
| November | 5 hours 15 minutes |
| December | 13 hours 10 minutes |

GitHub's documentation says scheduled runs [can be delayed under high load and that some may be dropped](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). In a reply [published by developer Kevin Renskers](https://www.loopwerk.io/articles/2026/github-actions-schedule-reliability/), GitHub support called it a known platform-side issue dating from late May 2026, with improvements in progress and no date. He measured a median of 7 hours 48 minutes on his own workflow.

## We found no advantage in avoiding minute 0

The usual advice, including GitHub's, is to avoid minute 0. We compared workflows scheduled at four different minutes.

| Minute in the cron line | Runs | Median delay | More than 1 hour late |
| --- | --- | --- | --- |
| `0` | 3,202 | 7.7 hours | 66% |
| `17` | 3,272 | 8.5 hours | 76% |
| `30` | 3,274 | 7.4 hours | 64% |
| `43` | 1,558 | 8.5 hours | 80% |

In our sample, workflows at minute 17 were no more punctual than workflows at minute 0. These are different workflows, not the same ones before and after a change, so this does not prove that moving yours would do nothing. It does suggest that the minute is not what separates a punctual workflow from one that is hours late.

## Check your own workflow

This prints when the last 30 scheduled runs were created, in UTC. Compare the times with your cron line.

```
gh api "repos/OWNER/REPO/actions/workflows/nightly.yml/runs?event=schedule&per_page=30" \
  --jq '.workflow_runs[].created_at'
```

1. **Times match within a few minutes.** You are in the on-time group. Stop here.
2. **Times are hours late, one run a day.** This is the delay above. We saw no sign that a different minute avoids it.
3. **The list stops on some date.** Check whether GitHub turned the schedule off:

```
gh api repos/OWNER/REPO/actions/workflows/nightly.yml --jq .state
```

`disabled_inactivity` means a public repository went 60 days without activity. That was the state of 119 of the 706 daily workflows we checked, or 17%. Turn it back on with `gh workflow enable nightly.yml`.

4. **The list is empty.** The workflow file must be on the default branch, and schedules are off by default in forks.

## If the time matters, start the run from somewhere else

The delay happens before GitHub creates the run. In the raw runs we inspected, the run started in the same minute it was created. So keep the job in Actions and move the clock. Add `workflow_dispatch:` under `on:`, then save this as `/opt/app/start-nightly.sh` on a server you control:

```
#!/bin/sh
TOKEN=$(cat /opt/app/github-token)
curl -fsS -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/actions/workflows/nightly.yml/dispatches \
  -d '{"ref":"main"}'
```

Make it executable and call it from that server's crontab. Keep the `curl` in the script, because a crontab entry has to fit on one line. If it does not run, [start with cron's log](/blog/cron-job-not-running/).

```
17 3 * * * /opt/app/start-nightly.sh
```

Use a fine-grained token limited to that repository, with Actions write permission, in a file only that user can read. Remove the `schedule:` block, or the job will run twice.

If the job only needs to run once a day at some point, leave it alone and write it so that a late start does no harm. Compute "yesterday" from the last successful run, not from the current hour.

## Alert on a missed run, not a late one

A run that never starts sends no failure email. The standard answer is a heartbeat: the job calls a URL when it finishes, and a monitor alerts when the call does not arrive in time. The hard part is how long to wait.

We simulated it on the same 30 days. The monitor expects something every 24 hours, and alerts when the gap between two run starts is longer than that plus the extra wait:

| Extra wait (grace) | Workflows with an alert | Alerts where every day had a run | Alerts where a day had no run |
| --- | --- | --- | --- |
| 1 hour | 72% | 2,538 | 265 |
| 3 hours | 72% | 1,543 | 198 |
| 6 hours | 72% | 635 | 4 |
| 9 hours | 4% | 11 | 4 |
| 12 hours | 1% | 0 | 4 |

With 1 hour of grace, 91% of the alerts came between runs on back-to-back days, which points to late runs rather than missing ones. With 12 hours, the only alerts left were for gaps that include a day with no run.

For a daily job on GitHub's schedule, start with 12 hours. Add more if the job's own run time varies by hours, because a real heartbeat is sent when the job finishes and this simulation uses start times. If 12 hours is too long to find out, the job should not be on GitHub's scheduler.

## Setting it up in QuickStatus.dev

Click **Add check**, then **Heartbeat**. Set **Expected every** to 1 day and **Grace** to 12 hours, and call the ping URL in the last step of the job. The [GitHub Actions cron monitoring](/github-actions-cron-monitoring/) page has the full workflow file, including the step that reports a failed run.

If you start the run with `workflow_dispatch`, change the condition in that file, because it only pings on `schedule` events. You can then bring **Grace** down to the job's normal run time plus a margin.

Expected every goes up to 1 day, so a weekly workflow does not fit a heartbeat check yet.

A schedule you do not control needs something outside it that notices when it stops. A [heartbeat check](/cron-job-monitoring/) does that.

## How we measured it

We searched public, non-fork repositories for workflows that run once a day at one of 20 fixed times, then took up to 40 per time and one per owner. We kept workflows with exactly one cron line, no time zone setting, and no edits to the file during the window. The delay is the run's `created_at` minus its scheduled time.

The limits:

- Code search does not return a random sample, and private repositories are not in it. Treat the shares as a picture of this sample.
- GitHub does not say which scheduled time a run belongs to. We match each run to the latest one before it, which gives the smallest delay it can have. A run 25 hours late counts as 1 hour late, so the real delays are the same or longer. This probably happened around December 2, when 153 of the 392 workflows had no run before the next scheduled time.
- For the same reason, we cannot always tell a dropped run from one that came more than a day late.
- We only looked at daily schedules.

The full counts are in the validation report at the top of this page. The [dataset](/data/github-actions-cron-delay-2026-12.json) has every delay we measured, without repository names.
