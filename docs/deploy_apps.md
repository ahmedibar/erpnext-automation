# Deploy Apps Playbook

## Purpose
Perform a controlled deployment for selected repositories.

## What it does
- selects target repos
- saves rollback commit snapshot
- optionally pulls latest commits
- optionally runs bench migrate
- optionally runs bench build
- optionally restarts services
- shows final supervisor status

## Default Behavior
- do_pull=true
- do_migrate=false
- do_build=false
- do_restart=true

## Command Examples

### Pull and restart only
```bash
ansible-playbook playbooks/deploy/deploy_apps.yml \
-e '{"target":"app_a","selected_repos":"his"}'
