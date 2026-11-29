# Cockpit role

Installs Cockpit, starts its service and socket, and can configure a gateway with a list of hosts.

## Gateway

Set `cockpit_gateway: true` for the gateway host to deploy its web UI host list. The default is `false`. The list is rendered from the hosts and connection variables available to Ansible.

The role does not restrict network access to Cockpit. Configure firewall rules separately to enforce your access policy.

## Example

```bash
ansible-playbook playbooks/services/cockpit.yml --limit HOST_OR_GROUP -K
```