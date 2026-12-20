# Traefik

Deploys Traefik using Docker Compose. Requires Docker Engine, the Compose v2
plugin and the `community.docker` Ansible collection.

## Configuration

Like Homepage, this role renders configuration data from inventory rather than
keeping private hostnames, email addresses or upstream addresses in the role.

- `traefik_path`: `/opt/traefik`
- `traefik_image`: `traefik:latest`
- `traefik_logname`: `traefik`
- `traefik_static_config`: required non-empty mapping containing Traefik's static
  configuration, including entry points, providers and certificate resolvers.
- `traefik_dynamic_config`: mapping of routing rules, services and middlewares;
  defaults to `{}`.

Add target hosts to the `traefik` inventory group. Put configuration in
`inventory/host_vars/<host>.yml`, or `inventory/group_vars/traefik.yml` when shared.
For example:

```yaml
traefik_static_config:
  entryPoints:
    web:
      address: ":80"
  providers:
    file:
      filename: /etc/traefik/rules.yml
      watch: true
traefik_dynamic_config:
  http:
    routers:
      example:
        rule: "Host(`app.example.org`)"
        entryPoints: [web]
        service: example
    services:
      example:
        loadBalancer:
          servers:
            - url: http://192.0.2.10:8080
```

## Deploy and update

Run from the project root:

```bash
ansible-playbook -i ../homelab-inventory/inventory/hosts.yml playbooks/services/traefik.yml
```

To pull the configured image and apply it:

```bash
ansible-playbook -i ../homelab-inventory/inventory/hosts.yml playbooks/services/traefik.yml --tags traefik,traefik_update
```

Normal deployments do not force an image pull, and updates do not prune old
images. `--tags traefik_update` alone updates an already deployed instance without
rendering configuration. Static configuration changes notify a restart handler.

ACME storage is preserved in `certs/acme.json` with root ownership and mode
`0600`. The container runs as root. The Compose configuration preserves the
original privileged SELinux setup and read-only Docker socket mount; the latter
is not a complete Docker API authorization boundary.

The dashboard port `8080` is published. An insecure dashboard, if enabled in
inventory, must remain restricted to the trusted LAN; do not expose it publicly.
