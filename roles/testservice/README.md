# Testservice role

Deploys a simple monitoring test service with Docker Compose.

## Security warning

`puppy4261/testservice` is a custom image maintained by this repository's owner. It may be unfamiliar to other users. Review the image's provenance and only run it if you trust its publisher; do not deploy unfamiliar images on systems you care about.

## Test behavior

This service is designed to generate monitoring test signals. It toggles between healthy and unhealthy states, emits large volumes of synthetic log messages at different log levels, can simulate heavy CPU load for a specified duration, and sends Prometheus metrics.

## Defaults

- `testservice_name`: `testservice`
- `testservice_dir`: `/opt/testservice`
- `testservice_image`: Docker image and tag used by the role.
- `testservice_remove`: `false`; removal is disabled by default.

Defined in `defaults/main.yml`.

## Runtime details

- Container name: configured with `testservice_name`.
- Image: [`puppy4261/testservice`](https://hub.docker.com/r/puppy4261/testservice), configured with `testservice_image`.
- Publishes host port `5000` to container port `5000` on the Compose network.

## Example

The playbook targets the `testservice_hosts` group in your Ansible inventory.

```bash
ansible-run playbooks/services/testservice.yml --limit testservice_hosts --tags testservice
```

## Example role

```yaml
---
- name: Deploy Testservice
  hosts: testservice_hosts
  become: true
  roles:
    - role: testservice
      tags: testservice
```

## Remove

Passing `-e remove=true` stops and removes the container, removes its image, and deletes the service directory and configuration. This operation is destructive. Since `remove` is a global extra variable, always limit the command to `testservice_hosts`.

```bash
ansible-run playbooks/services/testservice.yml --limit testservice_hosts --tags testservice -e remove=true
```
