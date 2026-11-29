# Hostname role

Sets the system hostname to the Ansible host name. Python is required on the managed host.

## Example

Run the hostname playbook using your configured Ansible setup:

```bash
ansible-run playbooks/hostname.yml
```

## Example role

```yaml
- name: Set hostnames
  hosts: all
  roles:
    - role: hostname
```