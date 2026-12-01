# Task 1: disk usage

**I asked.** Which mounted filesystem in `/opt/data/tasks/disk.csv` has the highest `use_pct`?

**What happened.** The first answer was `/mnt/data at 92 percent`, which is not in the file. After correction the agent ran `grep -v tmpfs` and `grep -v shm` on the CSV and found `overlay` mounted on `/` and the mapper mounted on `/opt/data`, both at 88 percent.

**Outcome.** It wrote `reports/disk_finding.md` containing: `Fullest filesystem: / at 88 percent.`
