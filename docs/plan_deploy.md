# Plan Deploy Playbook

## Purpose
Analyze selected repositories and decide whether deployment actions like pull, migrate, build, and restart may be needed.

## What it checks
- selected repo list after exclusions
- repo directory exists
- repo is a git repository
- current branch
- remote selection (`upstream` preferred, `origin` fallback)
- local working tree cleanliness
- whether local is behind remote
- pending commits
- changed files
- whether migrate may be needed
- whether build may be needed
- whether restart may be needed

## Command Examples

### Plan all managed repos on one app server
```bash
ansible-playbook playbooks/deploy/plan_deploy.yml -e "target=app_a"
