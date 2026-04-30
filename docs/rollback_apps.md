# Rollback Apps Playbook

## Purpose
Roll selected repositories back to commit snapshots saved by the deploy playbook.

## Default rollback file
The playbook uses:
`/home/<ansible_user>/deploy_backups/latest_<target>.rollback`

## Optional override
```bash
ansible-playbook playbooks/deploy/rollback_apps.yml \
-e '{"target":"app_a","rollback_file":"/home/app/deploy_backups/2026-04-16_08-10-00_app_a_his.rollback"}'
