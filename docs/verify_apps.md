# Verify Apps Playbook

## Purpose
Verify that selected repositories are present and safe before deployment.

## What it checks
- bench path exists
- apps path exists
- selected repo directories exist
- selected repos are git repositories
- origin and upstream remotes are readable
- current branch is readable
- working tree is clean

## Command Examples

### Verify all managed repos
```bash
ansible-playbook playbooks/deploy/verify_apps.yml -e "target=app_a"
