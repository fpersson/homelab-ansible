# Docker Network role

Creates the Docker networks used by Traefik and homelab service containers. Run this role after Docker is installed and before deploying stacks that depend on these networks. The role leaves Docker's built-in `bridge` network unchanged.

## Networks

- `frontend`: shared network for Traefik and services that need to be reachable through the reverse proxy.
- `backend`: shared network for service containers.

The role requires Docker to be installed and the `community.docker` collection to be available. It uses privilege escalation to manage Docker networks.

## Example role

```yaml
---
- name: Create Docker networks
  hosts: all
  roles:
    - role: dockernetwork
```

Include this role in the deployment playbook before the service roles that depend on these networks.