---
icon: material/docker
title: LLDAP
hide:
  - tags
tags:
  - lldap
  - ldap
  - authentication
  - user-management
saltbox_automation:
  app_links:
    - name: Manual
      url: https://github.com/lldap/lldap/blob/main/README.md
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/nitnelave/lldap/tags
      type: docker
      purpose: release
    - name: Community
      url: https://github.com/lldap/lldap/discussions
      type: github
      purpose: community
  project_description:
    name: LLDAP
    summary: |-
      a small, lightweight LDAP server designed for directory services with minimal overhead compared to full-featured implementations like OpenLDAP.
    link: https://github.com/lldap/lldap
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# LLDAP

## Overview

[LLDAP](https://github.com/lldap/lldap) is a small, lightweight LDAP server designed for directory services with minimal overhead compared to full-featured implementations like OpenLDAP.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://github.com/lldap/lldap/blob/main/README.md){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/nitnelave/lldap/tags){ .md-button .md-button--stretch }

[:fontawesome-brands-github:**Community**](https://github.com/lldap/lldap/discussions){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Pre-deployment

Opt in via:

```yaml
authelia_role_authentication_backend: "ldap"
```

## Deployment

```shell
sb install authelia
```

```shell
sb install lldap-reset # (1)!
```

1.  This optional tag deploys Authelia and deletes LLDAP user data for a fresh start.

## Usage

Visit <https://lldap.iYOUR_DOMAIN_NAMEi>.

LLDAP provides a lightweight LDAP server with a user-friendly web interface for managing users and groups. The configuration file is at `/opt/lldap/lldap_config.toml`.

Applications can connect using host `lldap`, port 3890 (LDAP) or 17170 (Web UI).

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        lldap_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `lldap_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `lldap_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`lldap_name`"

        ```yaml
        # Type: string
        lldap_name: lldap
        ```

=== "Paths"

    ??? variable string "`lldap_role_paths_folder`"

        ```yaml
        # Type: string
        lldap_role_paths_folder: "{{ lldap_name }}"
        ```

    ??? variable string "`lldap_role_paths_location`"

        ```yaml
        # Type: string
        lldap_role_paths_location: "{{ server_appdata_path }}/{{ lldap_role_paths_folder }}"
        ```

=== "Settings"

    ??? variable bool "`lldap_role_smtp_enabled`"

        ```yaml
        # Toggles if the configuration template uses SMTP or not.
        # Type: bool (true/false)
        lldap_role_smtp_enabled: false
        ```

    ??? variable string "`lldap_role_smtp_server`"

        ```yaml
        # The SMTP server.
        # Type: string
        lldap_role_smtp_server: "smtp.gmail.com"
        ```

    ??? variable string "`lldap_role_smtp_port`"

        ```yaml
        # The SMTP port.
        # Type: string
        lldap_role_smtp_port: "587"
        ```

    ??? variable string "`lldap_role_smtp_encryption`"

        ```yaml
        # How the connection is encrypted, either "NONE" (no encryption), "TLS" or "STARTTLS".
        # Type: string
        lldap_role_smtp_encryption: "TLS"
        ```

    ??? variable string "`lldap_role_smtp_user`"

        ```yaml
        # The SMTP user, usually your email address.
        # Type: string
        lldap_role_smtp_user: "sender@gmail.com"
        ```

    ??? variable string "`lldap_role_smtp_password`"

        ```yaml
        # The SMTP password.
        # Type: string
        lldap_role_smtp_password: "password"
        ```

    ??? variable string "`lldap_role_smtp_from`"

        ```yaml
        # is a free-form name, followed by an email between <>.
        # Type: string
        lldap_role_smtp_from: "LLDAP Admin <sender@gmail.com>"
        ```

    ??? variable string "`lldap_role_smtp_reply_to`"

        ```yaml
        # The header field, optional: how the sender appears in the email.
        # The first is a free-form name, followed by an email between <>.
        # Type: string
        lldap_role_smtp_reply_to: "Do not reply <noreply@localhost>"
        ```

=== "Web"

    ??? variable string "`lldap_role_web_subdomain`"

        ```yaml
        # Type: string
        lldap_role_web_subdomain: "lldap"
        ```

    ??? variable string "`lldap_role_web_domain`"

        ```yaml
        # Type: string
        lldap_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`lldap_role_web_port`"

        ```yaml
        # Type: string
        lldap_role_web_port: "17170"
        ```

    ??? variable string "`lldap_role_web_url`"

        ```yaml
        # Type: string
        lldap_role_web_url: "{{ lookup('role_web', role='lldap', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`lldap_role_dns_record`"

        ```yaml
        # Type: string
        lldap_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='lldap') }}"
        ```

    ??? variable string "`lldap_role_dns_zone`"

        ```yaml
        # Type: string
        lldap_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='lldap') }}"
        ```

    ??? variable bool "`lldap_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`lldap_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        lldap_role_traefik_sso_middleware: "{{ traefik_default_sso_middleware }}"
        ```

    ??? variable string "`lldap_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        lldap_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`lldap_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        lldap_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`lldap_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        lldap_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`lldap_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        lldap_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`lldap_role_traefik_certresolver`"

        ```yaml
        # Type: string
        lldap_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`lldap_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_traefik_enabled: true
        ```

    ??? variable bool "`lldap_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_traefik_api_enabled: false
        ```

    ??? variable string "`lldap_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        lldap_role_traefik_api_endpoint: ""
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`lldap_role_docker_container`"

        ```yaml
        # Type: string
        lldap_role_docker_container: "{{ lldap_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`lldap_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_image_pull: true
        ```

    ??? variable string "`lldap_role_docker_image_repo`"

        ```yaml
        # Type: string
        lldap_role_docker_image_repo: "nitnelave/lldap"
        ```

    ??? variable string "`lldap_role_docker_image_tag`"

        ```yaml
        # Type: string
        lldap_role_docker_image_tag: "stable"
        ```

    ??? variable string "`lldap_role_docker_image`"

        ```yaml
        # Type: string
        lldap_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='lldap') }}:{{ lookup('role_var', '_docker_image_tag', role='lldap') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`lldap_role_docker_envs_default`"

        ```yaml
        # Type: dict
        lldap_role_docker_envs_default:
          TZ: "{{ tz }}"
          UID: "{{ uid }}"
          GID: "{{ gid }}"
        ```

    ??? variable dict "`lldap_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        lldap_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`lldap_role_docker_volumes_default`"

        ```yaml
        # Type: list
        lldap_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='lldap') }}:/data"
        ```

    ??? variable list "`lldap_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        lldap_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`lldap_role_docker_hostname`"

        ```yaml
        # Type: string
        lldap_role_docker_hostname: "{{ lldap_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`lldap_role_docker_networks_alias`"

        ```yaml
        # Type: string
        lldap_role_docker_networks_alias: "{{ lldap_name }}"
        ```

    ??? variable list "`lldap_role_docker_networks_default`"

        ```yaml
        # Type: list
        lldap_role_docker_networks_default: []
        ```

    ??? variable list "`lldap_role_docker_networks_custom`"

        ```yaml
        # Type: list
        lldap_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`lldap_role_docker_restart_policy`"

        ```yaml
        # Type: string
        lldap_role_docker_restart_policy: unless-stopped
        ```

    ??? variable dict "`lldap_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        lldap_role_docker_healthcheck:
          test:
            - "CMD"
            - "/app/lldap"
            - "healthcheck"
            - "--config-file"
            - "/data/lldap_config.toml"
          interval: 30s
          timeout: 30s
          retries: 3
          start_period: 30s
          start_interval: 1s
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`lldap_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        lldap_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`lldap_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        lldap_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`lldap_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        lldap_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`lldap_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        lldap_role_docker_blkio_weight:
        ```

    ??? variable int "`lldap_role_docker_cpu_period`"

        ```yaml
        # Type: int
        lldap_role_docker_cpu_period:
        ```

    ??? variable int "`lldap_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        lldap_role_docker_cpu_quota:
        ```

    ??? variable int "`lldap_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        lldap_role_docker_cpu_shares:
        ```

    ??? variable string "`lldap_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        lldap_role_docker_cpus:
        ```

    ??? variable string "`lldap_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        lldap_role_docker_cpuset_cpus:
        ```

    ??? variable string "`lldap_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        lldap_role_docker_cpuset_mems:
        ```

    ??? variable string "`lldap_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        lldap_role_docker_kernel_memory:
        ```

    ??? variable string "`lldap_role_docker_memory`"

        ```yaml
        # Type: string
        lldap_role_docker_memory:
        ```

    ??? variable string "`lldap_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        lldap_role_docker_memory_reservation:
        ```

    ??? variable string "`lldap_role_docker_memory_swap`"

        ```yaml
        # Type: string
        lldap_role_docker_memory_swap:
        ```

    ??? variable int "`lldap_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        lldap_role_docker_memory_swappiness:
        ```

    ??? variable string "`lldap_role_docker_shm_size`"

        ```yaml
        # Type: string
        lldap_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`lldap_role_docker_cap_drop`"

        ```yaml
        # Type: list
        lldap_role_docker_cap_drop:
        ```

    ??? variable string "`lldap_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        lldap_role_docker_cgroupns_mode:
        ```

    ??? variable list "`lldap_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        lldap_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`lldap_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        lldap_role_docker_device_read_bps:
        ```

    ??? variable list "`lldap_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        lldap_role_docker_device_read_iops:
        ```

    ??? variable list "`lldap_role_docker_device_requests`"

        ```yaml
        # Type: list
        lldap_role_docker_device_requests:
        ```

    ??? variable list "`lldap_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        lldap_role_docker_device_write_bps:
        ```

    ??? variable list "`lldap_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        lldap_role_docker_device_write_iops:
        ```

    ??? variable list "`lldap_role_docker_devices`"

        ```yaml
        # Type: list
        lldap_role_docker_devices:
        ```

    ??? variable list "`lldap_role_docker_groups`"

        ```yaml
        # Type: list
        lldap_role_docker_groups:
        ```

    ??? variable bool "`lldap_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_privileged:
        ```

    ??? variable list "`lldap_role_docker_security_opts`"

        ```yaml
        # Type: list
        lldap_role_docker_security_opts:
        ```

    ??? variable string "`lldap_role_docker_user`"

        ```yaml
        # Type: string
        lldap_role_docker_user:
        ```

    ??? variable string "`lldap_role_docker_userns_mode`"

        ```yaml
        # Type: string
        lldap_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`lldap_role_docker_dns_opts`"

        ```yaml
        # Type: list
        lldap_role_docker_dns_opts:
        ```

    ??? variable list "`lldap_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        lldap_role_docker_dns_search_domains:
        ```

    ??? variable list "`lldap_role_docker_dns_servers`"

        ```yaml
        # Type: list
        lldap_role_docker_dns_servers:
        ```

    ??? variable string "`lldap_role_docker_domainname`"

        ```yaml
        # Type: string
        lldap_role_docker_domainname:
        ```

    ??? variable list "`lldap_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        lldap_role_docker_exposed_ports:
        ```

    ??? variable dict "`lldap_role_docker_hosts`"

        ```yaml
        # Type: dict
        lldap_role_docker_hosts:
        ```

    ??? variable bool "`lldap_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_hosts_use_common:
        ```

    ??? variable string "`lldap_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        lldap_role_docker_ipc_mode:
        ```

    ??? variable list "`lldap_role_docker_links`"

        ```yaml
        # Type: list
        lldap_role_docker_links:
        ```

    ??? variable string "`lldap_role_docker_network_mode`"

        ```yaml
        # Type: string
        lldap_role_docker_network_mode:
        ```

    ??? variable string "`lldap_role_docker_pid_mode`"

        ```yaml
        # Type: string
        lldap_role_docker_pid_mode:
        ```

    ??? variable list "`lldap_role_docker_ports`"

        ```yaml
        # Type: list
        lldap_role_docker_ports:
        ```

    ??? variable string "`lldap_role_docker_uts`"

        ```yaml
        # Type: string
        lldap_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`lldap_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_keep_volumes:
        ```

    ??? variable list "`lldap_role_docker_mounts`"

        ```yaml
        # Type: list
        lldap_role_docker_mounts:
        ```

    ??? variable dict "`lldap_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        lldap_role_docker_storage_opts:
        ```

    ??? variable list "`lldap_role_docker_tmpfs`"

        ```yaml
        # Type: list
        lldap_role_docker_tmpfs:
        ```

    ??? variable string "`lldap_role_docker_volume_driver`"

        ```yaml
        # Type: string
        lldap_role_docker_volume_driver:
        ```

    ??? variable list "`lldap_role_docker_volumes_from`"

        ```yaml
        # Type: list
        lldap_role_docker_volumes_from:
        ```

    ??? variable bool "`lldap_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_volumes_global:
        ```

    ??? variable string "`lldap_role_docker_working_dir`"

        ```yaml
        # Type: string
        lldap_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`lldap_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_auto_remove:
        ```

    ??? variable bool "`lldap_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_cleanup:
        ```

    ??? variable bool "`lldap_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_force_kill:
        ```

    ??? variable int "`lldap_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        lldap_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`lldap_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_init:
        ```

    ??? variable string "`lldap_role_docker_kill_signal`"

        ```yaml
        # Type: string
        lldap_role_docker_kill_signal:
        ```

    ??? variable string "`lldap_role_docker_log_driver`"

        ```yaml
        # Type: string
        lldap_role_docker_log_driver:
        ```

    ??? variable dict "`lldap_role_docker_log_options`"

        ```yaml
        # Type: dict
        lldap_role_docker_log_options:
        ```

    ??? variable bool "`lldap_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_oom_killer:
        ```

    ??? variable int "`lldap_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        lldap_role_docker_oom_score_adj:
        ```

    ??? variable bool "`lldap_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_output_logs:
        ```

    ??? variable bool "`lldap_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_paused:
        ```

    ??? variable bool "`lldap_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_recreate:
        ```

    ??? variable int "`lldap_role_docker_restart_retries`"

        ```yaml
        # Type: int
        lldap_role_docker_restart_retries:
        ```

    ??? variable string "`lldap_role_docker_stop_signal`"

        ```yaml
        # Type: string
        lldap_role_docker_stop_signal:
        ```

    ??? variable int "`lldap_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        lldap_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`lldap_role_docker_capabilities`"

        ```yaml
        # Type: list
        lldap_role_docker_capabilities:
        ```

    ??? variable string "`lldap_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        lldap_role_docker_cgroup_parent:
        ```

    ??? variable list "`lldap_role_docker_commands`"

        ```yaml
        # Type: list
        lldap_role_docker_commands:
        ```

    ??? variable int "`lldap_role_docker_create_timeout`"

        ```yaml
        # Type: int
        lldap_role_docker_create_timeout:
        ```

    ??? variable list "`lldap_role_docker_entrypoint`"

        ```yaml
        # Type: list
        lldap_role_docker_entrypoint:
        ```

    ??? variable string "`lldap_role_docker_env_file`"

        ```yaml
        # Type: string
        lldap_role_docker_env_file:
        ```

    ??? variable dict "`lldap_role_docker_labels`"

        ```yaml
        # Type: dict
        lldap_role_docker_labels:
        ```

    ??? variable bool "`lldap_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_labels_use_common:
        ```

    ??? variable bool "`lldap_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_read_only:
        ```

    ??? variable string "`lldap_role_docker_runtime`"

        ```yaml
        # Type: string
        lldap_role_docker_runtime:
        ```

    ??? variable dict "`lldap_role_docker_sysctls`"

        ```yaml
        # Type: dict
        lldap_role_docker_sysctls:
        ```

    ??? variable list "`lldap_role_docker_ulimits`"

        ```yaml
        # Type: list
        lldap_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`lldap_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        lldap_role_autoheal_enabled: true
        ```

    ??? variable string "`lldap_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        lldap_role_depends_on: ""
        ```

    ??? variable string "`lldap_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        lldap_role_depends_on_delay: "0"
        ```

    ??? variable string "`lldap_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        lldap_role_depends_on_healthchecks:
        ```

    ??? variable bool "`lldap_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        lldap_role_diun_enabled: true
        ```

    ??? variable bool "`lldap_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        lldap_role_dns_enabled: true
        ```

    ??? variable bool "`lldap_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        lldap_role_docker_controller: true
        ```

    ??? variable list "`lldap_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        lldap_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`lldap_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_docker_volumes_download:
        ```

    ??? variable list "`lldap_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        lldap_role_paths_folders_list_custom:
        ```

    ??? variable string "`lldap_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        lldap_role_paths_group:
        ```

    ??? variable string "`lldap_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        lldap_role_paths_owner:
        ```

    ??? variable string "`lldap_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        lldap_role_paths_permissions:
        ```

    ??? variable bool "`lldap_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        lldap_role_paths_recursive:
        ```

    ??? variable list "`lldap_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        lldap_role_themepark_addons:
        ```

    ??? variable string "`lldap_role_themepark_app`"

        ```yaml
        # Type: string
        lldap_role_themepark_app:
        ```

    ??? variable string "`lldap_role_themepark_theme`"

        ```yaml
        # Type: string
        lldap_role_themepark_theme:
        ```

    ??? variable string "`lldap_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        lldap_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`lldap_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        lldap_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`lldap_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`lldap_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`lldap_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        lldap_role_traefik_basicauth_password:
        ```

    ??? variable string "`lldap_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        lldap_role_traefik_basicauth_username:
        ```

    ??? variable bool "`lldap_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        lldap_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`lldap_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        lldap_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`lldap_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        lldap_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`lldap_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        lldap_role_traefik_middleware_http:
        ```

    ??? variable bool "`lldap_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`lldap_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        lldap_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`lldap_role_traefik_priority`"

        ```yaml
        # Type: string
        lldap_role_traefik_priority:
        ```

    ??? variable bool "`lldap_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        lldap_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`lldap_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        lldap_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`lldap_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        lldap_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`lldap_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        lldap_role_web_api_http_port:
        ```

    ??? variable string "`lldap_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        lldap_role_web_api_http_scheme:
        ```

    ??? variable dict "`lldap_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        lldap_role_web_api_http_serverstransport:
        ```

    ??? variable string "`lldap_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        lldap_role_web_api_port:
        ```

    ??? variable string "`lldap_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        lldap_role_web_api_scheme:
        ```

    ??? variable dict "`lldap_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        lldap_role_web_api_serverstransport:
        ```

    ??? variable list "`lldap_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        lldap_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            lldap_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "lldap2.{{ user.domain }}"
              - "lldap.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`lldap_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        lldap_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            lldap_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'lldap2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`lldap_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        lldap_role_web_http_port:
        ```

    ??? variable string "`lldap_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        lldap_role_web_http_scheme:
        ```

    ??? variable dict "`lldap_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        lldap_role_web_http_serverstransport:
        ```

    ??? variable string "`lldap_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        lldap_role_web_scheme:
        ```

    ??? variable dict "`lldap_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        lldap_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
