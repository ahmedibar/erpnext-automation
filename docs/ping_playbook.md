# Ping Playbook

## Purpose
Test connectivity between control node and all servers.

## Command
```bash
ansible-playbook playbooks/common/ping.yml

### Expected Output
SUCCESS for all hosts
### Notes
If it fails → SSH issue or key issue
