# Docker role

Installs Docker and Docker Compose and enables the Docker service on supported hosts.

## Docker group membership

Set `docker_user` to add an existing user to the Docker group. It is empty by default, so no user is added. The role does not manage Docker group membership on MicroOS. Changing or clearing `docker_user` does not remove existing memberships.

Docker group membership grants root-equivalent access. Without group membership, manage Docker using privilege escalation.

## Example

```bash
ansible-run playbooks/docker.yml --limit HOST_OR_GROUP
```