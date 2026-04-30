# Replication Check Playbook

## Purpose
Check whether MariaDB replication is healthy on replica servers.

## What it checks
- Slave_IO_Running = Yes
- Slave_SQL_Running = Yes
- Seconds_Behind_Master is not NULL
- Seconds_Behind_Master is below threshold

## Default lag threshold
60 seconds

## Command
```bash
ansible-playbook playbooks/db/replication_check.yml -K
