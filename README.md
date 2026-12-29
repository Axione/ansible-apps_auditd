# ansible-system_auditd

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_auditd-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_auditd)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_auditd.svg)](https://github.com/lotusnoir/ansible-system_auditd/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_auditd?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_auditd)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_auditd)](https://galaxy.ansible.com/lotusnoir/system_auditd)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Installs auditd and deploys its rules: a base set (accounts, sudo, SSH, kernel modules, mounts, permission changes, commands run by real users), rules common to all the systems, and rules specific to one system. The rules are locked once loaded. Also writes Prometheus metrics telling whether auditd runs with its rules.

The rules are written in `/etc/audit/rules.d`, merged by `augenrules` in the order of the file names, then loaded in the kernel.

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

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Rules

| Variable | Default | Description |
|----------|---------|--------------|
| `auditd_rules_common` | `[]` | Rules added on all the systems, one per entry, in the `auditctl` syntax. Written in `10-common.rules`. An empty list removes the file. |
| `auditd_rules_os_specific` | `[]` | Rules added on one system, e.g. in `group_vars/os_debian13.yml`. Written in `20-<os_family>.rules`. An empty list removes the file. |

### Metrics

| Variable | Default | Description |
|----------|---------|--------------|
| `auditd_metrics_dir` | `/var/lib/node_exporter` | Directory of the textfile collector of node_exporter, where `auditd.prom` is written. Created if missing. |

The base rules (`00-minimal.rules`) are part of the role and always deployed.

### Notes

> The rules end with `-e 2`: once loaded, they are locked until the next reboot. When the role changes them on a locked system, it only writes the files and tells that a reboot is needed.
>
> auditd stops at the first rule it refuses, and does not load the next ones: the role fails, and loads them again at its next run.
>
> The name of a system call must be known by the auditd of each system: `fchmodat2` is refused before Debian 13, Ubuntu 26 and RedHat 10. Its number (`452`) is accepted everywhere. `ausyscall --dump` lists the known names.
>
> The metrics are only written when the role runs: `auditd_last_check_timestamp` gives the date. Run `/usr/local/bin/check_auditd_metrics.sh` from a cron job to keep them up to date.
>
> In a container, the kernel refuses all the audit commands: the role writes the files, but does not start auditd nor load the rules. This part is not tested by Molecule.
>

## Generated files layout

```text
/etc/audit/rules.d/00-minimal.rules         (base rules and lock)
/etc/audit/rules.d/10-common.rules          (if auditd_rules_common is not empty)
/etc/audit/rules.d/20-<os_family>.rules     (if auditd_rules_os_specific is not empty)
/usr/local/bin/check_auditd_metrics.sh
/var/lib/node_exporter/auditd.prom          (in auditd_metrics_dir)
/var/cache/ansible/<role_name>              (success run flag, when success_run_flag is true)

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | All the tasks of the role. |

## Examples

Only the base rules of the role.

```yaml
---
- hosts: system_auditd
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_auditd # or lotusnoir.base.system_auditd
```

More rules for all the systems, and for one of them.

```yaml
---
- hosts: system_auditd
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_auditd # or lotusnoir.base.system_auditd
  vars:
    auditd_rules_common:
      - "-w /etc/localtime -p wa -k time-change"
    auditd_rules_os_specific:
      - "-a always,exit -F path=/usr/bin/kmod -F perm=x -F auid>=1000 -F auid!=unset -F key=privileged"
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
