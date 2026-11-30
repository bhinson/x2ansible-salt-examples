# trivial_nginx

Ansible role to install the nginx web server.

## Description

This role installs the nginx package using the system package manager. It is a minimal implementation suitable for basic nginx installation.

## Requirements

- Ansible 2.9 or higher
- Target system with a standard package manager (apt, yum, dnf, etc.)

## Role Variables

This role has no configurable variables.

## Dependencies

None.

## Example Playbook

```yaml
---
- name: Install nginx
  hosts: webservers
  become: true
  roles:
    - x2a.project.trivial_nginx
```

## License

Apache-2.0

## Author Information

Migrated from Salt to Ansible.
