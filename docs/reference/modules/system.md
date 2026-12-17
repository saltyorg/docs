---
icon: material/cogs
status: draft
hide:
  - tags
tags:
  - cpu
  - pam_limits
  - sysctl
  - system
  - tuning
saltbox_automation:
  project_description:
    name: system
    summary: |-
      a Saltbox module that configures system-wide settings including APT updates, network optimizations, sysctl tunings, CPU performance mode, timezone, locale, and log rotation.
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# system

## Overview

`system` is a Saltbox module that configures system-wide settings including APT updates, network optimizations, sysctl tunings, CPU performance mode, timezone, locale, and log rotation.

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

Core Saltbox role.

```shell
sb install system
```

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        run_sysctl_tasks: true
        ```

=== "General"

    ??? variable bool "`run_sysctl_tasks`"

        ```yaml
        # Type: bool (true/false)
        run_sysctl_tasks: true
        ```

    ??? variable bool "`cpu_performance_mode`"

        ```yaml
        # Manage CPU governor settings in performance mode on non-virtualized hosts.
        # Set to false to leave the existing CPU governor configuration unchanged.
        # Type: bool (true/false)
        cpu_performance_mode: true
        ```

    ??? variable bool "`system_mount_tuning_enabled`"

        ```yaml
        # Ensure nodiratime and relatime on mounted local ext4 filesystems.
        # Preserve existing noatime and explicit diratime or strictatime settings.
        # Set to false to leave existing mount options unmanaged.
        # Type: bool (true/false)
        system_mount_tuning_enabled: true
        ```

    ??? variable list "`system_mount_tuning_excluded_mounts`"

        ```yaml
        # Mount points to exclude from automatic access-time tuning.
        # Example: ["/mnt/archive", "/mnt/backups"]
        # Type: list
        system_mount_tuning_excluded_mounts: []
        ```

    ??? variable string "`system_inotify`"

        ```yaml
        # Type: string
        system_inotify: "524288"
        ```

    ??? variable string "`pam_limit_nofile`"

        ```yaml
        # Type: string
        pam_limit_nofile: "100000"
        ```

    ??? variable string "`timezone`"

        ```yaml
        # Type: string
        timezone: "{{ tz }}"
        ```

    ??? variable string "`timezone_string`"

        ```yaml
        # Type: string
        timezone_string: "Time zone: {{ timezone }}"
        ```

    ??? variable bool "`timezone_use_local_rtc`"

        ```yaml
        # Type: bool (true/false)
        timezone_use_local_rtc: false
        ```

    ??? variable string "`system_locale`"

        ```yaml
        # Type: string
        system_locale: "en_US.UTF-8"
        ```

    ??? variable string "`system_language`"

        ```yaml
        # Type: string
        system_language: "en_US.UTF-8"
        ```

    ??? variable string "`saltbox_max_log_size`"

        ```yaml
        # Type: string
        saltbox_max_log_size: 2M
        ```

    ??? variable string "`sysctl_netdev_budget_usecs`"

        ```yaml
        # Reminder to change the conditional in sysctl.yml if defaults change
        # Type: string
        sysctl_netdev_budget_usecs: "5000"
        ```

    ??? variable list "`sysctl_remove_settings`"

        ```yaml
        # Type: list
        sysctl_remove_settings:
          - fs.file-max
          - kernel.numa_balancing
          - net.core.busy_poll
          - net.core.busy_read
          - net.core.optmem_max
          - net.core.rmem_default
          - net.core.wmem_default
          - net.ipv4.conf.all.rp_filter
          - net.ipv4.conf.default.rp_filter
          - net.ipv4.ip_local_port_range
          - net.ipv4.tcp_fastopen
          - net.ipv4.tcp_keepalive_intvl
          - net.ipv4.tcp_keepalive_probes
          - net.ipv4.tcp_keepalive_time
          - net.ipv4.tcp_syncookies
          - net.ipv6.conf.all.accept_redirects
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
