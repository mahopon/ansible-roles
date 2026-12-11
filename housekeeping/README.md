# Housekeeping

An Ansible role for configuring systemd journal rotation, retention, and compression on Linux. Both task files write to `/etc/systemd/journald.conf`, back up the existing file when it changes, and notify a handler to restart `systemd-journald.service`.

## Requirements

- Managed hosts must run systemd with `systemd-journald.service`. Run the tasks with privileges to write the configuration and restart the service.
- The `ini` variation requires the `community.general` collection. Install it on the Ansible controller with `ansible-galaxy collection install community.general`.

## Enable journald configuration

Journald configuration is disabled by default (`run_journald_log_config: false`). Set `run_journald_log_config: true` in inventory or in the playbook to enable it. Set `journald_log_config_variation` to one of the following values.

| Variation | Effect |
| --- | --- |
| `ini` (default) | Updates the six managed settings in the `[Journal]` section and preserves other settings. |
| `template` | Replaces the entire configuration file with a template containing the six managed settings. Uses built-in Ansible modules. |

An unrecognized variation skips journald configuration.

## Role variables

Override these string values in inventory or in the playbook. Quote values such as `'yes'` so YAML treats them as strings.

| Variable | Default | journald setting | Effect |
| --- | --- | --- | --- |
| `sys_max_use` | `'10G'` | `SystemMaxUse` | Maximum total disk space for persistent journal files. |
| `sys_keep_free` | `'10G'` | `SystemKeepFree` | Disk space the persistent journal aims to leave free. |
| `sys_max_file_size` | `'1G'` | `SystemMaxFileSize` | Maximum size of an individual persistent journal file. |
| `sys_journal_compress` | `'yes'` | `Compress` | Enables journal data compression. |
| `sys_journal_max_retention_sec` | `'30day'` | `MaxRetentionSec` | Maximum retention time for journal entries. |
| `sys_journal_max_file_sec` | `'1day'` | `MaxFileSec` | Maximum time span of entries in a single journal file before rotation. |

## Example playbook

Place `housekeeping` on Ansible's role search path. This example sets the persistent journal size limit to 5 GB and retention to 14 days.

```yaml
---
- name: Configure journal rotation
  hosts: servers
  become: true
  tasks:
    - name: Update journald settings
      ansible.builtin.import_role:
        name: housekeeping
      vars:
        run_journald_log_config: true
        journald_log_config_variation: 'ini'
        sys_max_use: '5G'
        sys_journal_max_retention_sec: '14day'
```

## License

The role source files with SPDX headers specify `MIT-0`.
