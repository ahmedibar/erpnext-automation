# Variables Design

## Goal
Keep automation configurable without unsafe hardcoding.

## Rules
- Do not hardcode usernames inside paths
- Derive paths from inventory variables where possible
- Keep operational decisions explicit in group_vars
- Match `group_vars/<name>.yml` to the actual inventory group name

## Examples
- Good:
  bench_owner: "{{ ansible_user }}"
  bench_path: "/home/{{ bench_owner }}/{{ bench_name }}"

- Bad:
  bench_path: /home/app/frappe-bench

## Important
`group_vars/apps.yml` applies to the `[apps]` inventory group.
`group_vars/db.yml` applies to the `[db]` inventory group.
`group_vars/all.yml` applies to all hosts.
