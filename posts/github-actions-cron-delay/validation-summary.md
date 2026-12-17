# Validation summary

Status
validated

Date: 2026-12-17

Host: api.github.com

## What was checked

Every number in the post comes from public workflow run metadata read through the GitHub API on 2026-12-17. No repository is named and no repository was changed.

## 1. Sample

Code search for `"M H * * *" path:.github/workflows` with M in 0, 17, 30, 43 and H in 0, 3, 6, 12, 18. Up to 40 workflows per time, one per owner, forks excluded, random seed 20261217.

```
sampled                                  800
  not exactly this one cron line          83
  time zone set                            8
  workflow not readable                    3
eligible                                 706
  disabled_inactivity                    119
  disabled_manually                       18
  deleted                                  2
  active                                 567
    file changed in the window           163
    measured                             404
      no scheduled run in the window      12
      with runs                          392
```

## 2. Delay, 2026-11-16 to 2026-12-15

`created_at` minus the latest scheduled time before it. This is the smallest delay each run can have.

```
runs 11306   median 491 min
0-5 min 742   5-15 min 1584   15-60 min 1016   1-6 h 616   6-12 h 4747   over 12 h 2601
minute 0    3202 runs   median 7.7 h   66% over 1 h
minute 17   3272 runs   median 8.5 h   76% over 1 h
minute 30   3274 runs   median 7.4 h   64% over 1 h
minute 43   1558 runs   median 8.5 h   80% over 1 h
```

No workflow had two runs between one scheduled time and the next, so no run was left out. 454 of 11,760 scheduled times had no run before the next one, 153 of them on December 2.

Median delay per workflow: 92 at 15 minutes or less, 19 from 15 to 60 minutes, 1 from 1 to 6 hours, 280 above 6 hours. At 15 minutes or less: 67 of 190 organization and 25 of 202 personal repositories; 23 of 50 with 1,000 stars or more and 69 of 342 below that.

## 3. By month

86 measured workflows had not been edited since 2026-03-08, and 73 of them had runs in every month. Days 8 to 14 of each month, those 73 workflows, no second runs:

```
April 59 min   May 81 min   June 113 min   July 89 min   August 57 min
September 160 min   October 259 min   November 315 min   December 790 min
```

March is left out of the post because it returned far fewer runs (192, against about 510 in the other months).

## 4. Grace, simulated

An alert is a gap between two run starts longer than 24 hours plus the grace, for the 392 workflows.

```
grace   workflows   alerts   every day had a run   a day had no run
1 h     284         2803     2538                  265
3 h     282         1741     1543                  198
6 h     281         639      635                   4
9 h     15          15       11                    4
12 h    4           4        0                     4
```

This is a simulation on start times. No heartbeat was sent. It does not show whether any job succeeded, and a day with no run can be a dropped run or one that came more than a day late.

## 5. Not run

The `workflow_dispatch` request in the post was sent with a branch name that does not exist. GitHub accepted the address, the token and the body format, and refused only the branch (`422 No ref found`). No run was started, and the token was not a fine-grained one.

## 6. Data

Every figure above is computed from [github-actions-cron-delay-2026-12.json](https://quickstatus.dev/data/github-actions-cron-delay-2026-12.json).
