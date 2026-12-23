---
icon: material/docker
title: LazyLibrarian
hide:
  - tags
tags:
  - lazylibrarian
  - media
  - books
saltbox_automation:
  app_links:
    - name: Manual
      url: https://lazylibrarian.gitlab.io
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/linuxserver/lazylibrarian/tags
      type: docker
      purpose: release
    - name: Community
      url: https://linuxserver.io/discord
      type: discord
      purpose: community
  project_description:
    name: LazyLibrarian
    summary: |-
      a program to follow authors and grab metadata for all your digital reading needs.
    link: https://gitlab.com/LazyLibrarian/LazyLibrarian
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# LazyLibrarian

## Overview

[LazyLibrarian](https://gitlab.com/LazyLibrarian/LazyLibrarian) is a program to follow authors and grab metadata for all your digital reading needs.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://lazylibrarian.gitlab.io){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/linuxserver/lazylibrarian/tags){ .md-button .md-button--stretch }

[:fontawesome-brands-discord:**Community**](https://linuxserver.io/discord){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-lazylibrarian
```

## Usage

Visit <https://lazylibrarian.iYOUR_DOMAIN_NAMEi>.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        lazylibrarian_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `lazylibrarian_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `lazylibrarian_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`lazylibrarian_name`"

        ```yaml
        # Type: string
        lazylibrarian_name: lazylibrarian
        ```

=== "Paths"

    ??? variable string "`lazylibrarian_role_paths_folder`"

        ```yaml
        # Type: string
        lazylibrarian_role_paths_folder: "{{ lazylibrarian_name }}"
        ```

    ??? variable string "`lazylibrarian_role_paths_location`"

        ```yaml
        # Type: string
        lazylibrarian_role_paths_location: "{{ server_appdata_path }}/{{ lazylibrarian_role_paths_folder }}"
        ```

=== "Web"

    ??? variable string "`lazylibrarian_role_web_subdomain`"

        ```yaml
        # Type: string
        lazylibrarian_role_web_subdomain: "{{ lazylibrarian_name }}"
        ```

    ??? variable string "`lazylibrarian_role_web_domain`"

        ```yaml
        # Type: string
        lazylibrarian_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`lazylibrarian_role_web_port`"

        ```yaml
        # Type: string
        lazylibrarian_role_web_port: "5299"
        ```

    ??? variable string "`lazylibrarian_role_web_url`"

        ```yaml
        # Type: string
        lazylibrarian_role_web_url: "{{ lookup('role_web', role='lazylibrarian', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`lazylibrarian_role_dns_record`"

        ```yaml
        # Type: string
        lazylibrarian_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='lazylibrarian') }}"
        ```

    ??? variable string "`lazylibrarian_role_dns_zone`"

        ```yaml
        # Type: string
        lazylibrarian_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='lazylibrarian') }}"
        ```

    ??? variable bool "`lazylibrarian_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`lazylibrarian_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_sso_middleware: ""
        ```

    ??? variable string "`lazylibrarian_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`lazylibrarian_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`lazylibrarian_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`lazylibrarian_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`lazylibrarian_role_traefik_certresolver`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`lazylibrarian_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_traefik_enabled: true
        ```

    ??? variable bool "`lazylibrarian_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_traefik_api_enabled: false
        ```

    ??? variable string "`lazylibrarian_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_api_endpoint: ""
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`lazylibrarian_role_docker_container`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_container: "{{ lazylibrarian_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`lazylibrarian_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_image_pull: true
        ```

    ??? variable string "`lazylibrarian_role_docker_image_tag`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_image_tag: "latest"
        ```

    ??? variable string "`lazylibrarian_role_docker_image_repo`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_image_repo: "linuxserver/lazylibrarian"
        ```

    ??? variable string "`lazylibrarian_role_docker_image`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='lazylibrarian') }}:{{ lookup('role_var', '_docker_image_tag', role='lazylibrarian') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`lazylibrarian_role_docker_envs_default`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_envs_default:
          PUID: "{{ uid }}"
          PGID: "{{ gid }}"
          TZ: "{{ tz }}"
          DOCKER_MODS: "linuxserver/mods:universal-calibre|linuxserver/mods:lazylibrarian-ffmpeg"
        ```

    ??? variable dict "`lazylibrarian_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`lazylibrarian_role_docker_volumes_default`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='lazylibrarian') }}:/config"
        ```

    ??? variable list "`lazylibrarian_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`lazylibrarian_role_docker_hostname`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_hostname: "{{ lazylibrarian_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`lazylibrarian_role_docker_networks_alias`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_networks_alias: "{{ lazylibrarian_name }}"
        ```

    ??? variable list "`lazylibrarian_role_docker_networks_default`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_networks_default: []
        ```

    ??? variable list "`lazylibrarian_role_docker_networks_custom`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`lazylibrarian_role_docker_restart_policy`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_restart_policy: unless-stopped
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`lazylibrarian_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        lazylibrarian_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`lazylibrarian_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        lazylibrarian_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`lazylibrarian_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        lazylibrarian_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`lazylibrarian_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_blkio_weight:
        ```

    ??? variable int "`lazylibrarian_role_docker_cpu_period`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_cpu_period:
        ```

    ??? variable int "`lazylibrarian_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_cpu_quota:
        ```

    ??? variable int "`lazylibrarian_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_cpu_shares:
        ```

    ??? variable string "`lazylibrarian_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        lazylibrarian_role_docker_cpus:
        ```

    ??? variable string "`lazylibrarian_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_cpuset_cpus:
        ```

    ??? variable string "`lazylibrarian_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_cpuset_mems:
        ```

    ??? variable string "`lazylibrarian_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_kernel_memory:
        ```

    ??? variable string "`lazylibrarian_role_docker_memory`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_memory:
        ```

    ??? variable string "`lazylibrarian_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_memory_reservation:
        ```

    ??? variable string "`lazylibrarian_role_docker_memory_swap`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_memory_swap:
        ```

    ??? variable int "`lazylibrarian_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_memory_swappiness:
        ```

    ??? variable string "`lazylibrarian_role_docker_shm_size`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`lazylibrarian_role_docker_cap_drop`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_cap_drop:
        ```

    ??? variable string "`lazylibrarian_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_cgroupns_mode:
        ```

    ??? variable list "`lazylibrarian_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`lazylibrarian_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_device_read_bps:
        ```

    ??? variable list "`lazylibrarian_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_device_read_iops:
        ```

    ??? variable list "`lazylibrarian_role_docker_device_requests`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_device_requests:
        ```

    ??? variable list "`lazylibrarian_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_device_write_bps:
        ```

    ??? variable list "`lazylibrarian_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_device_write_iops:
        ```

    ??? variable list "`lazylibrarian_role_docker_devices`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_devices:
        ```

    ??? variable list "`lazylibrarian_role_docker_groups`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_groups:
        ```

    ??? variable bool "`lazylibrarian_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_privileged:
        ```

    ??? variable list "`lazylibrarian_role_docker_security_opts`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_security_opts:
        ```

    ??? variable string "`lazylibrarian_role_docker_user`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_user:
        ```

    ??? variable string "`lazylibrarian_role_docker_userns_mode`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`lazylibrarian_role_docker_dns_opts`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_dns_opts:
        ```

    ??? variable list "`lazylibrarian_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_dns_search_domains:
        ```

    ??? variable list "`lazylibrarian_role_docker_dns_servers`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_dns_servers:
        ```

    ??? variable string "`lazylibrarian_role_docker_domainname`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_domainname:
        ```

    ??? variable list "`lazylibrarian_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_exposed_ports:
        ```

    ??? variable dict "`lazylibrarian_role_docker_hosts`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_hosts:
        ```

    ??? variable bool "`lazylibrarian_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_hosts_use_common:
        ```

    ??? variable string "`lazylibrarian_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_ipc_mode:
        ```

    ??? variable list "`lazylibrarian_role_docker_links`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_links:
        ```

    ??? variable string "`lazylibrarian_role_docker_network_mode`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_network_mode:
        ```

    ??? variable string "`lazylibrarian_role_docker_pid_mode`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_pid_mode:
        ```

    ??? variable list "`lazylibrarian_role_docker_ports`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_ports:
        ```

    ??? variable string "`lazylibrarian_role_docker_uts`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`lazylibrarian_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_keep_volumes:
        ```

    ??? variable list "`lazylibrarian_role_docker_mounts`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_mounts:
        ```

    ??? variable dict "`lazylibrarian_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_storage_opts:
        ```

    ??? variable list "`lazylibrarian_role_docker_tmpfs`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_tmpfs:
        ```

    ??? variable string "`lazylibrarian_role_docker_volume_driver`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_volume_driver:
        ```

    ??? variable list "`lazylibrarian_role_docker_volumes_from`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_volumes_from:
        ```

    ??? variable bool "`lazylibrarian_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_volumes_global:
        ```

    ??? variable string "`lazylibrarian_role_docker_working_dir`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`lazylibrarian_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_auto_remove:
        ```

    ??? variable bool "`lazylibrarian_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_cleanup:
        ```

    ??? variable bool "`lazylibrarian_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_force_kill:
        ```

    ??? variable dict "`lazylibrarian_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_healthcheck:
        ```

    ??? variable int "`lazylibrarian_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        lazylibrarian_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`lazylibrarian_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_init:
        ```

    ??? variable string "`lazylibrarian_role_docker_kill_signal`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_kill_signal:
        ```

    ??? variable string "`lazylibrarian_role_docker_log_driver`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_log_driver:
        ```

    ??? variable dict "`lazylibrarian_role_docker_log_options`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_log_options:
        ```

    ??? variable bool "`lazylibrarian_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_oom_killer:
        ```

    ??? variable int "`lazylibrarian_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_oom_score_adj:
        ```

    ??? variable bool "`lazylibrarian_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_output_logs:
        ```

    ??? variable bool "`lazylibrarian_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_paused:
        ```

    ??? variable bool "`lazylibrarian_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_recreate:
        ```

    ??? variable int "`lazylibrarian_role_docker_restart_retries`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_restart_retries:
        ```

    ??? variable string "`lazylibrarian_role_docker_stop_signal`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_stop_signal:
        ```

    ??? variable int "`lazylibrarian_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`lazylibrarian_role_docker_capabilities`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_capabilities:
        ```

    ??? variable string "`lazylibrarian_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_cgroup_parent:
        ```

    ??? variable list "`lazylibrarian_role_docker_commands`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_commands:
        ```

    ??? variable int "`lazylibrarian_role_docker_create_timeout`"

        ```yaml
        # Type: int
        lazylibrarian_role_docker_create_timeout:
        ```

    ??? variable list "`lazylibrarian_role_docker_entrypoint`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_entrypoint:
        ```

    ??? variable string "`lazylibrarian_role_docker_env_file`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_env_file:
        ```

    ??? variable dict "`lazylibrarian_role_docker_labels`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_labels:
        ```

    ??? variable bool "`lazylibrarian_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_labels_use_common:
        ```

    ??? variable bool "`lazylibrarian_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_read_only:
        ```

    ??? variable string "`lazylibrarian_role_docker_runtime`"

        ```yaml
        # Type: string
        lazylibrarian_role_docker_runtime:
        ```

    ??? variable dict "`lazylibrarian_role_docker_sysctls`"

        ```yaml
        # Type: dict
        lazylibrarian_role_docker_sysctls:
        ```

    ??? variable list "`lazylibrarian_role_docker_ulimits`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`lazylibrarian_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        lazylibrarian_role_autoheal_enabled: true
        ```

    ??? variable string "`lazylibrarian_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        lazylibrarian_role_depends_on: ""
        ```

    ??? variable string "`lazylibrarian_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        lazylibrarian_role_depends_on_delay: "0"
        ```

    ??? variable string "`lazylibrarian_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        lazylibrarian_role_depends_on_healthchecks:
        ```

    ??? variable bool "`lazylibrarian_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        lazylibrarian_role_diun_enabled: true
        ```

    ??? variable bool "`lazylibrarian_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        lazylibrarian_role_dns_enabled: true
        ```

    ??? variable bool "`lazylibrarian_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        lazylibrarian_role_docker_controller: true
        ```

    ??? variable list "`lazylibrarian_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        lazylibrarian_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`lazylibrarian_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_docker_volumes_download:
        ```

    ??? variable list "`lazylibrarian_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        lazylibrarian_role_paths_folders_list_custom:
        ```

    ??? variable string "`lazylibrarian_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        lazylibrarian_role_paths_group:
        ```

    ??? variable string "`lazylibrarian_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        lazylibrarian_role_paths_owner:
        ```

    ??? variable string "`lazylibrarian_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        lazylibrarian_role_paths_permissions:
        ```

    ??? variable bool "`lazylibrarian_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        lazylibrarian_role_paths_recursive:
        ```

    ??? variable list "`lazylibrarian_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        lazylibrarian_role_themepark_addons:
        ```

    ??? variable string "`lazylibrarian_role_themepark_app`"

        ```yaml
        # Type: string
        lazylibrarian_role_themepark_app:
        ```

    ??? variable string "`lazylibrarian_role_themepark_theme`"

        ```yaml
        # Type: string
        lazylibrarian_role_themepark_theme:
        ```

    ??? variable string "`lazylibrarian_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`lazylibrarian_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`lazylibrarian_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`lazylibrarian_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`lazylibrarian_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_basicauth_password:
        ```

    ??? variable string "`lazylibrarian_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_basicauth_username:
        ```

    ??? variable bool "`lazylibrarian_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`lazylibrarian_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`lazylibrarian_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`lazylibrarian_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_middleware_http:
        ```

    ??? variable bool "`lazylibrarian_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`lazylibrarian_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        lazylibrarian_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`lazylibrarian_role_traefik_priority`"

        ```yaml
        # Type: string
        lazylibrarian_role_traefik_priority:
        ```

    ??? variable bool "`lazylibrarian_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`lazylibrarian_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`lazylibrarian_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        lazylibrarian_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`lazylibrarian_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        lazylibrarian_role_web_api_http_port:
        ```

    ??? variable string "`lazylibrarian_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        lazylibrarian_role_web_api_http_scheme:
        ```

    ??? variable dict "`lazylibrarian_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        lazylibrarian_role_web_api_http_serverstransport:
        ```

    ??? variable string "`lazylibrarian_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        lazylibrarian_role_web_api_port:
        ```

    ??? variable string "`lazylibrarian_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        lazylibrarian_role_web_api_scheme:
        ```

    ??? variable dict "`lazylibrarian_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        lazylibrarian_role_web_api_serverstransport:
        ```

    ??? variable list "`lazylibrarian_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        lazylibrarian_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            lazylibrarian_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "lazylibrarian2.{{ user.domain }}"
              - "lazylibrarian.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`lazylibrarian_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        lazylibrarian_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            lazylibrarian_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'lazylibrarian2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`lazylibrarian_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        lazylibrarian_role_web_http_port:
        ```

    ??? variable string "`lazylibrarian_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        lazylibrarian_role_web_http_scheme:
        ```

    ??? variable dict "`lazylibrarian_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        lazylibrarian_role_web_http_serverstransport:
        ```

    ??? variable string "`lazylibrarian_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        lazylibrarian_role_web_scheme:
        ```

    ??? variable dict "`lazylibrarian_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        lazylibrarian_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
