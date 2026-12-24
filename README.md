# ansible-system_local_users

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_local_users-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_local_users)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_local_users.svg)](https://github.com/lotusnoir/ansible-system_local_users/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_local_users?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_local_users)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_local_users)](https://galaxy.ansible.com/lotusnoir/system_local_users)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Configure local system users

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 12.7 s | 10.3 s | 1 |
| debian12 | 11.4 s | 10.9 s | 1 |
| debian13 | 11.1 s | 13.5 s | 1 |
| oraclelinux10 | 3.1 s | 3.4 s | 1 |
| oraclelinux8 | 11.1 s | 11.5 s | 1 |
| oraclelinux9 | 13.8 s | 13.7 s | 1 |
| redhat10 | 2.9 s | 2.8 s | 1 |
| redhat8 | 10.7 s | 10.3 s | 1 |
| redhat9 | 2.7 s | 2.6 s | 1 |
| rocky10 | 3.7 s | 3.3 s | 1 |
| rocky8 | 10.7 s | 11.3 s | 1 |
| rocky9 | 2.8 s | 2.7 s | 1 |
| ubuntu22 | 13.3 s | 8.8 s | 1 |
| ubuntu24 | 15.4 s | 15.3 s | 1 |
| ubuntu26 | 15.3 s | 11.7 s | 1 |
| **Mean** | **9.4 s** | **8.8 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Notes

> `groups` of a user are added to the groups it already has. With `append: false`, the user is removed from its other groups.
>

## Examples

```yaml
---
- hosts: system_local_users
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_local_users # or lotusnoir.base.system_local_users
  vars:
    local_groups:
      - name: "titi"
        system: true

    local_users:
      - name: "titi"
        shell: "/usr/sbin/nologin"
        home: /tmp/titi
        create_home: true
        system: true
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
