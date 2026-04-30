
---

📄 `docs/debug_vars.md`

```markdown
# Debug Variables Playbook

## Purpose
Verify that group_vars are loading correctly.

## Command
```bash
ansible-playbook playbooks/common/debug_vars.yml

### Expected Output

Shows:

managed_repos
excluded_repos
default_scheduler_owner
### Common Errors
UNDEFINED → group_vars not loading
