# Reboot role

Reboots the selected hosts and waits for them to become available again. The role requires privilege escalation.

## Example playbook

```yaml
---
- name: Reboot hosts
  hosts: all
  gather_facts: false
  roles:
    - role: reboot
```

Run it with a limit to select which hosts to reboot:

```bash
ansible-run playbooks/reboot.yml --limit HOST_OR_GROUP
```