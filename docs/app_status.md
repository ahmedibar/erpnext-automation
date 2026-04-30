# App Status Playbook

## Purpose
Read the current state of all app servers without making changes.

## What it checks
- inventory host summary
- bench path
- sites path
- remote user
- uptime
- bench version
- supervisor status
- apps directory contents

## Command
```bash
ansible-playbook playbooks/observe/app_status.yml

### Expected result
Bench path exists
Sites path exists
Bench version returns successfully
Supervisor status returns process list
Apps directory lists installed app folders
### Notes
This playbook is read-only
It is safe to run anytime
If bench version fails, bench path or bench environment may be wrong
If supervisor status fails, supervisor may not be installed or may require sudo

---

## Run it like this

#### First syntax check:

```bash
ansible-playbook playbooks/observe/app_status.yml --syntax-check

#### Then run on one host first:

ansible-playbook playbooks/observe/app_status.yml --limit app_a

#### Then run on all app hosts:

ansible-playbook playbooks/observe/app_status.yml

#### After that, we build plan_deploy.yml.
