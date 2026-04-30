# Switch Scheduler Playbook

## Purpose
Move scheduler ownership to one app node and disable it on the others.

## Default owner
Uses `default_scheduler_owner` from variables.

## Override example
```bash
ansible-playbook playbooks/control/switch_scheduler.yml \
-e '{"new_scheduler_owner":"app_b"}'
