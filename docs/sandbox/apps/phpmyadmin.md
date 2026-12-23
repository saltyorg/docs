---
icon: material/docker
title: phpMyAdmin
hide:
  - tags
tags:
  - phpmyadmin
  - database
  - admin
saltbox_automation:
  app_links:
    - name: Manual
      url: https://www.phpmyadmin.net/docs
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/_/phpmyadmin/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: phpMyAdmin
    summary: |-
      a free software tool written in PHP, intended to handle the administration of MySQL over the Web. phpMyAdmin supports a wide range of operations on MySQL and MariaDB. Frequently used operations (managing databases, tables, columns, relations, indexes, users, permissions, etc) can be performed via the user interface, while you still have the ability to directly execute any SQL statement.
    link: https://www.phpmyadmin.net/
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# phpMyAdmin

## Overview

[phpMyAdmin](https://www.phpmyadmin.net/) is a free software tool written in PHP, intended to handle the administration of MySQL over the Web. phpMyAdmin supports a wide range of operations on MySQL and MariaDB. Frequently used operations (managing databases, tables, columns, relations, indexes, users, permissions, etc) can be performed via the user interface, while you still have the ability to directly execute any SQL statement.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://www.phpmyadmin.net/docs){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/_/phpmyadmin/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-phpmyadmin
```

## Usage

Visit <https://phpmyadmin.iYOUR_DOMAIN_NAMEi>.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        phpmyadmin_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `phpmyadmin_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `phpmyadmin_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`phpmyadmin_name`"

        ```yaml
        # Type: string
        phpmyadmin_name: phpmyadmin
        ```

=== "Web"

    ??? variable string "`phpmyadmin_role_web_subdomain`"

        ```yaml
        # Type: string
        phpmyadmin_role_web_subdomain: "{{ phpmyadmin_name }}"
        ```

    ??? variable string "`phpmyadmin_role_web_domain`"

        ```yaml
        # Type: string
        phpmyadmin_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`phpmyadmin_role_web_port`"

        ```yaml
        # Type: string
        phpmyadmin_role_web_port: "80"
        ```

    ??? variable string "`phpmyadmin_role_web_url`"

        ```yaml
        # Type: string
        phpmyadmin_role_web_url: "{{ lookup('role_web', role='phpmyadmin', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`phpmyadmin_role_dns_record`"

        ```yaml
        # Type: string
        phpmyadmin_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='phpmyadmin') }}"
        ```

    ??? variable string "`phpmyadmin_role_dns_zone`"

        ```yaml
        # Type: string
        phpmyadmin_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='phpmyadmin') }}"
        ```

    ??? variable bool "`phpmyadmin_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`phpmyadmin_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_sso_middleware: "{{ traefik_default_sso_middleware }}"
        ```

    ??? variable string "`phpmyadmin_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`phpmyadmin_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`phpmyadmin_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`phpmyadmin_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`phpmyadmin_role_traefik_certresolver`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`phpmyadmin_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_traefik_enabled: true
        ```

    ??? variable bool "`phpmyadmin_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_traefik_api_enabled: false
        ```

    ??? variable string "`phpmyadmin_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_api_endpoint: ""
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`phpmyadmin_role_docker_container`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_container: "{{ phpmyadmin_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`phpmyadmin_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_image_pull: true
        ```

    ??? variable string "`phpmyadmin_role_docker_image_tag`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_image_tag: "latest"
        ```

    ??? variable string "`phpmyadmin_role_docker_image_repo`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_image_repo: "phpmyadmin"
        ```

    ??? variable string "`phpmyadmin_role_docker_image`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='phpmyadmin') }}:{{ lookup('role_var', '_docker_image_tag', role='phpmyadmin') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`phpmyadmin_role_docker_envs_default`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_envs_default:
          TZ: "{{ tz }}"
          PMA_ARBITRARY: "1"
          PMA_ABSOLUTE_URI: "{{ lookup('role_var', '_web_url', role='phpmyadmin') }}"
          PMA_VERBOSE: "Saltbox"
          PMA_PORT: "3306"
          HIDE_PHP_VERSION: "true"
        ```

    ??? variable dict "`phpmyadmin_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_envs_custom: {}
        ```

    <h5>Hostname</h5>

    ??? variable string "`phpmyadmin_role_docker_hostname`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_hostname: "{{ phpmyadmin_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`phpmyadmin_role_docker_networks_alias`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_networks_alias: "{{ phpmyadmin_name }}"
        ```

    ??? variable list "`phpmyadmin_role_docker_networks_default`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_networks_default: []
        ```

    ??? variable list "`phpmyadmin_role_docker_networks_custom`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`phpmyadmin_role_docker_restart_policy`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_restart_policy: unless-stopped
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`phpmyadmin_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        phpmyadmin_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`phpmyadmin_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        phpmyadmin_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`phpmyadmin_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        phpmyadmin_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`phpmyadmin_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_blkio_weight:
        ```

    ??? variable int "`phpmyadmin_role_docker_cpu_period`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_cpu_period:
        ```

    ??? variable int "`phpmyadmin_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_cpu_quota:
        ```

    ??? variable int "`phpmyadmin_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_cpu_shares:
        ```

    ??? variable string "`phpmyadmin_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        phpmyadmin_role_docker_cpus:
        ```

    ??? variable string "`phpmyadmin_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_cpuset_cpus:
        ```

    ??? variable string "`phpmyadmin_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_cpuset_mems:
        ```

    ??? variable string "`phpmyadmin_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_kernel_memory:
        ```

    ??? variable string "`phpmyadmin_role_docker_memory`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_memory:
        ```

    ??? variable string "`phpmyadmin_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_memory_reservation:
        ```

    ??? variable string "`phpmyadmin_role_docker_memory_swap`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_memory_swap:
        ```

    ??? variable int "`phpmyadmin_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_memory_swappiness:
        ```

    ??? variable string "`phpmyadmin_role_docker_shm_size`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`phpmyadmin_role_docker_cap_drop`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_cap_drop:
        ```

    ??? variable string "`phpmyadmin_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_cgroupns_mode:
        ```

    ??? variable list "`phpmyadmin_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`phpmyadmin_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_device_read_bps:
        ```

    ??? variable list "`phpmyadmin_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_device_read_iops:
        ```

    ??? variable list "`phpmyadmin_role_docker_device_requests`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_device_requests:
        ```

    ??? variable list "`phpmyadmin_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_device_write_bps:
        ```

    ??? variable list "`phpmyadmin_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_device_write_iops:
        ```

    ??? variable list "`phpmyadmin_role_docker_devices`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_devices:
        ```

    ??? variable list "`phpmyadmin_role_docker_groups`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_groups:
        ```

    ??? variable bool "`phpmyadmin_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_privileged:
        ```

    ??? variable list "`phpmyadmin_role_docker_security_opts`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_security_opts:
        ```

    ??? variable string "`phpmyadmin_role_docker_user`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_user:
        ```

    ??? variable string "`phpmyadmin_role_docker_userns_mode`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`phpmyadmin_role_docker_dns_opts`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_dns_opts:
        ```

    ??? variable list "`phpmyadmin_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_dns_search_domains:
        ```

    ??? variable list "`phpmyadmin_role_docker_dns_servers`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_dns_servers:
        ```

    ??? variable string "`phpmyadmin_role_docker_domainname`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_domainname:
        ```

    ??? variable list "`phpmyadmin_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_exposed_ports:
        ```

    ??? variable dict "`phpmyadmin_role_docker_hosts`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_hosts:
        ```

    ??? variable bool "`phpmyadmin_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_hosts_use_common:
        ```

    ??? variable string "`phpmyadmin_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_ipc_mode:
        ```

    ??? variable list "`phpmyadmin_role_docker_links`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_links:
        ```

    ??? variable string "`phpmyadmin_role_docker_network_mode`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_network_mode:
        ```

    ??? variable string "`phpmyadmin_role_docker_pid_mode`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_pid_mode:
        ```

    ??? variable list "`phpmyadmin_role_docker_ports`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_ports:
        ```

    ??? variable string "`phpmyadmin_role_docker_uts`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`phpmyadmin_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_keep_volumes:
        ```

    ??? variable list "`phpmyadmin_role_docker_mounts`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_mounts:
        ```

    ??? variable dict "`phpmyadmin_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_storage_opts:
        ```

    ??? variable list "`phpmyadmin_role_docker_tmpfs`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_tmpfs:
        ```

    ??? variable string "`phpmyadmin_role_docker_volume_driver`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_volume_driver:
        ```

    ??? variable list "`phpmyadmin_role_docker_volumes`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_volumes:
        ```

    ??? variable list "`phpmyadmin_role_docker_volumes_from`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_volumes_from:
        ```

    ??? variable bool "`phpmyadmin_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_volumes_global:
        ```

    ??? variable string "`phpmyadmin_role_docker_working_dir`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`phpmyadmin_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_auto_remove:
        ```

    ??? variable bool "`phpmyadmin_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_cleanup:
        ```

    ??? variable bool "`phpmyadmin_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_force_kill:
        ```

    ??? variable dict "`phpmyadmin_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_healthcheck:
        ```

    ??? variable int "`phpmyadmin_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        phpmyadmin_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`phpmyadmin_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_init:
        ```

    ??? variable string "`phpmyadmin_role_docker_kill_signal`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_kill_signal:
        ```

    ??? variable string "`phpmyadmin_role_docker_log_driver`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_log_driver:
        ```

    ??? variable dict "`phpmyadmin_role_docker_log_options`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_log_options:
        ```

    ??? variable bool "`phpmyadmin_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_oom_killer:
        ```

    ??? variable int "`phpmyadmin_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_oom_score_adj:
        ```

    ??? variable bool "`phpmyadmin_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_output_logs:
        ```

    ??? variable bool "`phpmyadmin_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_paused:
        ```

    ??? variable bool "`phpmyadmin_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_recreate:
        ```

    ??? variable int "`phpmyadmin_role_docker_restart_retries`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_restart_retries:
        ```

    ??? variable string "`phpmyadmin_role_docker_stop_signal`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_stop_signal:
        ```

    ??? variable int "`phpmyadmin_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`phpmyadmin_role_docker_capabilities`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_capabilities:
        ```

    ??? variable string "`phpmyadmin_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_cgroup_parent:
        ```

    ??? variable list "`phpmyadmin_role_docker_commands`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_commands:
        ```

    ??? variable int "`phpmyadmin_role_docker_create_timeout`"

        ```yaml
        # Type: int
        phpmyadmin_role_docker_create_timeout:
        ```

    ??? variable list "`phpmyadmin_role_docker_entrypoint`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_entrypoint:
        ```

    ??? variable string "`phpmyadmin_role_docker_env_file`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_env_file:
        ```

    ??? variable dict "`phpmyadmin_role_docker_labels`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_labels:
        ```

    ??? variable bool "`phpmyadmin_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_labels_use_common:
        ```

    ??? variable bool "`phpmyadmin_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_read_only:
        ```

    ??? variable string "`phpmyadmin_role_docker_runtime`"

        ```yaml
        # Type: string
        phpmyadmin_role_docker_runtime:
        ```

    ??? variable dict "`phpmyadmin_role_docker_sysctls`"

        ```yaml
        # Type: dict
        phpmyadmin_role_docker_sysctls:
        ```

    ??? variable list "`phpmyadmin_role_docker_ulimits`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`phpmyadmin_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        phpmyadmin_role_autoheal_enabled: true
        ```

    ??? variable string "`phpmyadmin_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        phpmyadmin_role_depends_on: ""
        ```

    ??? variable string "`phpmyadmin_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        phpmyadmin_role_depends_on_delay: "0"
        ```

    ??? variable string "`phpmyadmin_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        phpmyadmin_role_depends_on_healthchecks:
        ```

    ??? variable bool "`phpmyadmin_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        phpmyadmin_role_diun_enabled: true
        ```

    ??? variable bool "`phpmyadmin_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        phpmyadmin_role_dns_enabled: true
        ```

    ??? variable bool "`phpmyadmin_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        phpmyadmin_role_docker_controller: true
        ```

    ??? variable list "`phpmyadmin_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        phpmyadmin_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`phpmyadmin_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_docker_volumes_download:
        ```

    ??? variable list "`phpmyadmin_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        phpmyadmin_role_themepark_addons:
        ```

    ??? variable string "`phpmyadmin_role_themepark_app`"

        ```yaml
        # Type: string
        phpmyadmin_role_themepark_app:
        ```

    ??? variable string "`phpmyadmin_role_themepark_theme`"

        ```yaml
        # Type: string
        phpmyadmin_role_themepark_theme:
        ```

    ??? variable string "`phpmyadmin_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`phpmyadmin_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`phpmyadmin_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`phpmyadmin_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`phpmyadmin_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_basicauth_password:
        ```

    ??? variable string "`phpmyadmin_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_basicauth_username:
        ```

    ??? variable bool "`phpmyadmin_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`phpmyadmin_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`phpmyadmin_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`phpmyadmin_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_middleware_http:
        ```

    ??? variable bool "`phpmyadmin_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`phpmyadmin_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        phpmyadmin_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`phpmyadmin_role_traefik_priority`"

        ```yaml
        # Type: string
        phpmyadmin_role_traefik_priority:
        ```

    ??? variable bool "`phpmyadmin_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`phpmyadmin_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`phpmyadmin_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        phpmyadmin_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`phpmyadmin_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        phpmyadmin_role_web_api_http_port:
        ```

    ??? variable string "`phpmyadmin_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        phpmyadmin_role_web_api_http_scheme:
        ```

    ??? variable dict "`phpmyadmin_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        phpmyadmin_role_web_api_http_serverstransport:
        ```

    ??? variable string "`phpmyadmin_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        phpmyadmin_role_web_api_port:
        ```

    ??? variable string "`phpmyadmin_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        phpmyadmin_role_web_api_scheme:
        ```

    ??? variable dict "`phpmyadmin_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        phpmyadmin_role_web_api_serverstransport:
        ```

    ??? variable list "`phpmyadmin_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        phpmyadmin_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            phpmyadmin_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "phpmyadmin2.{{ user.domain }}"
              - "phpmyadmin.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`phpmyadmin_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        phpmyadmin_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            phpmyadmin_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'phpmyadmin2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`phpmyadmin_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        phpmyadmin_role_web_http_port:
        ```

    ??? variable string "`phpmyadmin_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        phpmyadmin_role_web_http_scheme:
        ```

    ??? variable dict "`phpmyadmin_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        phpmyadmin_role_web_http_serverstransport:
        ```

    ??? variable string "`phpmyadmin_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        phpmyadmin_role_web_scheme:
        ```

    ??? variable dict "`phpmyadmin_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        phpmyadmin_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
