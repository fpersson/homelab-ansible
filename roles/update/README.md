# Update role

Updates installed packages with `community.general.zypper`. The role requires
gathered Ansible facts and fails on unsupported distributions.

## Example

```bash
ansible-run playbooks/update.yml --limit HOST_OR_GROUP
```

## Example role

```yaml
- name: Update hosts
	hosts: all
	gather_facts: false
	roles:
		- role: update
```

## Update behavior

- openSUSE Leap uses `zypper up` to install the latest packages.
- openSUSE Tumbleweed, Tumbleweed-Slowroll and MicroOS use `zypper dup` for a
	distribution upgrade.
- On MicroOS, the module runs the update transactionally; a reboot activates the
	changes.

The update playbook reboots selected hosts after updating them.