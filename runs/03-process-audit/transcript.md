# Task 3: process audit

**I asked.** Which process in `/opt/data/tasks/processes.csv` has the highest `pct_cpu`?

**What happened.** The first two answers were wrong: one proposed a fabricated `/proc/stat` loop, the other claimed the table had not been provided. After correction the agent sorted the file by `pct_cpu` and read `sshd-session`, pid 10851, at 0.7 percent, then verified the file with `sha256sum`.

**Outcome.** It wrote `reports/process_audit.md`.
