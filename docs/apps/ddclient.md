---
icon: material/server-network-outline
title: DDClient
hide:
  - tags
tags:
  - ddclient
  - dynamic-dns
  - cloudflare
  - dns
saltbox_automation:
  app_links:
    - name: Manual
      url: https://ddclient.net/general
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/linuxserver/ddclient/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: DDClient
    summary: |-
      a dynamic DNS client that automatically updates DNS records when your public IP address changes.
    link: https://ddclient.net
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# DDClient

## Overview

[DDClient](https://ddclient.net) is a dynamic DNS client that automatically updates DNS records when your public IP address changes.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://ddclient.net/general){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/linuxserver/ddclient/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Pre-deployment

Requires Cloudflare to be enabled in your Saltbox configuration with valid API credentials in `accounts.yml`.

## Deployment

```shell
sb install ddclient
```

## Usage

DDClient is automatically configured for Cloudflare with common Saltbox subdomains. Configuration file is created at `/opt/ddclient/ddclient.conf` - edit this file to customize subdomains.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        ddclient_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `ddclient_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `ddclient_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`ddclient_name`"

        ```yaml
        # Type: string
        ddclient_name: ddclient
        ```

=== "Paths"

    ??? variable string "`ddclient_role_paths_folder`"

        ```yaml
        # Type: string
        ddclient_role_paths_folder: "{{ ddclient_name }}"
        ```

    ??? variable string "`ddclient_role_paths_location`"

        ```yaml
        # Type: string
        ddclient_role_paths_location: "{{ server_appdata_path }}/{{ ddclient_role_paths_folder }}"
        ```

=== "Settings"

    ??? variable list "`ddclient_role_roles_default`"

        ```yaml
        # Roles whose web hostnames ddclient keeps updated in Cloudflare
        # Roles that support instances include every instance in "<role>_instances",
        # other roles use their single "<role>_name"
        # Hostnames follow each role or instance's web subdomain and domain settings
        # Type: list
        ddclient_role_roles_default:
          - authelia
          - traefik
          - plex
          - autoscan
          - tautulli
          - overseerr
          - portainer
          - organizr
          - nzbget
          - sabnzbd
          - prowlarr
          - jackett
          - nzbhydra2
          - sonarr
          - radarr
          - lidarr
        ```

    ??? variable list "`ddclient_role_roles_custom`"

        ```yaml
        # Type: list
        ddclient_role_roles_custom: []
        ```

    ??? variable list "`ddclient_role_hostnames_custom`"

        ```yaml
        # Additional hostnames to keep updated, in the same Cloudflare zone as user.domain
        # Example: ["files.example.com", "example.com"]
        # Type: list
        ddclient_role_hostnames_custom: []
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`ddclient_role_docker_container`"

        ```yaml
        # Type: string
        ddclient_role_docker_container: "{{ ddclient_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`ddclient_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_image_pull: true
        ```

    ??? variable string "`ddclient_role_docker_image_repo`"

        ```yaml
        # Type: string
        ddclient_role_docker_image_repo: "linuxserver/ddclient"
        ```

    ??? variable string "`ddclient_role_docker_image_tag`"

        ```yaml
        # Type: string
        ddclient_role_docker_image_tag: "latest"
        ```

    ??? variable string "`ddclient_role_docker_image`"

        ```yaml
        # Type: string
        ddclient_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='ddclient') }}:{{ lookup('role_var', '_docker_image_tag', role='ddclient') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`ddclient_role_docker_envs_default`"

        ```yaml
        # Type: dict
        ddclient_role_docker_envs_default:
          PUID: "{{ uid }}"
          PGID: "{{ gid }}"
          TZ: "{{ tz }}"
        ```

    ??? variable dict "`ddclient_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        ddclient_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable bool "`ddclient_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_volumes_global: false
        ```

    ??? variable list "`ddclient_role_docker_volumes_default`"

        ```yaml
        # Type: list
        ddclient_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='ddclient') }}:/config"
        ```

    ??? variable list "`ddclient_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        ddclient_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`ddclient_role_docker_hostname`"

        ```yaml
        # Type: string
        ddclient_role_docker_hostname: "{{ ddclient_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`ddclient_role_docker_networks_alias`"

        ```yaml
        # Type: string
        ddclient_role_docker_networks_alias: "{{ ddclient_name }}"
        ```

    ??? variable list "`ddclient_role_docker_networks_default`"

        ```yaml
        # Type: list
        ddclient_role_docker_networks_default: []
        ```

    ??? variable list "`ddclient_role_docker_networks_custom`"

        ```yaml
        # Type: list
        ddclient_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`ddclient_role_docker_restart_policy`"

        ```yaml
        # Type: string
        ddclient_role_docker_restart_policy: unless-stopped
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`ddclient_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        ddclient_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`ddclient_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        ddclient_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`ddclient_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        ddclient_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`ddclient_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        ddclient_role_docker_blkio_weight:
        ```

    ??? variable int "`ddclient_role_docker_cpu_period`"

        ```yaml
        # Type: int
        ddclient_role_docker_cpu_period:
        ```

    ??? variable int "`ddclient_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        ddclient_role_docker_cpu_quota:
        ```

    ??? variable int "`ddclient_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        ddclient_role_docker_cpu_shares:
        ```

    ??? variable string "`ddclient_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        ddclient_role_docker_cpus:
        ```

    ??? variable string "`ddclient_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        ddclient_role_docker_cpuset_cpus:
        ```

    ??? variable string "`ddclient_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        ddclient_role_docker_cpuset_mems:
        ```

    ??? variable string "`ddclient_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        ddclient_role_docker_kernel_memory:
        ```

    ??? variable string "`ddclient_role_docker_memory`"

        ```yaml
        # Type: string
        ddclient_role_docker_memory:
        ```

    ??? variable string "`ddclient_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        ddclient_role_docker_memory_reservation:
        ```

    ??? variable string "`ddclient_role_docker_memory_swap`"

        ```yaml
        # Type: string
        ddclient_role_docker_memory_swap:
        ```

    ??? variable int "`ddclient_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        ddclient_role_docker_memory_swappiness:
        ```

    ??? variable string "`ddclient_role_docker_shm_size`"

        ```yaml
        # Type: string
        ddclient_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`ddclient_role_docker_cap_drop`"

        ```yaml
        # Type: list
        ddclient_role_docker_cap_drop:
        ```

    ??? variable string "`ddclient_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        ddclient_role_docker_cgroupns_mode:
        ```

    ??? variable list "`ddclient_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        ddclient_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`ddclient_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        ddclient_role_docker_device_read_bps:
        ```

    ??? variable list "`ddclient_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        ddclient_role_docker_device_read_iops:
        ```

    ??? variable list "`ddclient_role_docker_device_requests`"

        ```yaml
        # Type: list
        ddclient_role_docker_device_requests:
        ```

    ??? variable list "`ddclient_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        ddclient_role_docker_device_write_bps:
        ```

    ??? variable list "`ddclient_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        ddclient_role_docker_device_write_iops:
        ```

    ??? variable list "`ddclient_role_docker_devices`"

        ```yaml
        # Type: list
        ddclient_role_docker_devices:
        ```

    ??? variable list "`ddclient_role_docker_groups`"

        ```yaml
        # Type: list
        ddclient_role_docker_groups:
        ```

    ??? variable bool "`ddclient_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_privileged:
        ```

    ??? variable list "`ddclient_role_docker_security_opts`"

        ```yaml
        # Type: list
        ddclient_role_docker_security_opts:
        ```

    ??? variable string "`ddclient_role_docker_user`"

        ```yaml
        # Type: string
        ddclient_role_docker_user:
        ```

    ??? variable string "`ddclient_role_docker_userns_mode`"

        ```yaml
        # Type: string
        ddclient_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`ddclient_role_docker_dns_opts`"

        ```yaml
        # Type: list
        ddclient_role_docker_dns_opts:
        ```

    ??? variable list "`ddclient_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        ddclient_role_docker_dns_search_domains:
        ```

    ??? variable list "`ddclient_role_docker_dns_servers`"

        ```yaml
        # Type: list
        ddclient_role_docker_dns_servers:
        ```

    ??? variable string "`ddclient_role_docker_domainname`"

        ```yaml
        # Type: string
        ddclient_role_docker_domainname:
        ```

    ??? variable list "`ddclient_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        ddclient_role_docker_exposed_ports:
        ```

    ??? variable dict "`ddclient_role_docker_hosts`"

        ```yaml
        # Type: dict
        ddclient_role_docker_hosts:
        ```

    ??? variable bool "`ddclient_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_hosts_use_common:
        ```

    ??? variable string "`ddclient_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        ddclient_role_docker_ipc_mode:
        ```

    ??? variable list "`ddclient_role_docker_links`"

        ```yaml
        # Type: list
        ddclient_role_docker_links:
        ```

    ??? variable string "`ddclient_role_docker_network_mode`"

        ```yaml
        # Type: string
        ddclient_role_docker_network_mode:
        ```

    ??? variable string "`ddclient_role_docker_pid_mode`"

        ```yaml
        # Type: string
        ddclient_role_docker_pid_mode:
        ```

    ??? variable list "`ddclient_role_docker_ports`"

        ```yaml
        # Type: list
        ddclient_role_docker_ports:
        ```

    ??? variable string "`ddclient_role_docker_uts`"

        ```yaml
        # Type: string
        ddclient_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`ddclient_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_keep_volumes:
        ```

    ??? variable list "`ddclient_role_docker_mounts`"

        ```yaml
        # Type: list
        ddclient_role_docker_mounts:
        ```

    ??? variable dict "`ddclient_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        ddclient_role_docker_storage_opts:
        ```

    ??? variable list "`ddclient_role_docker_tmpfs`"

        ```yaml
        # Type: list
        ddclient_role_docker_tmpfs:
        ```

    ??? variable string "`ddclient_role_docker_volume_driver`"

        ```yaml
        # Type: string
        ddclient_role_docker_volume_driver:
        ```

    ??? variable list "`ddclient_role_docker_volumes_from`"

        ```yaml
        # Type: list
        ddclient_role_docker_volumes_from:
        ```

    ??? variable string "`ddclient_role_docker_working_dir`"

        ```yaml
        # Type: string
        ddclient_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`ddclient_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_auto_remove:
        ```

    ??? variable bool "`ddclient_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_cleanup:
        ```

    ??? variable bool "`ddclient_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_force_kill:
        ```

    ??? variable dict "`ddclient_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        ddclient_role_docker_healthcheck:
        ```

    ??? variable int "`ddclient_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        ddclient_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`ddclient_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_init:
        ```

    ??? variable string "`ddclient_role_docker_kill_signal`"

        ```yaml
        # Type: string
        ddclient_role_docker_kill_signal:
        ```

    ??? variable string "`ddclient_role_docker_log_driver`"

        ```yaml
        # Type: string
        ddclient_role_docker_log_driver:
        ```

    ??? variable dict "`ddclient_role_docker_log_options`"

        ```yaml
        # Type: dict
        ddclient_role_docker_log_options:
        ```

    ??? variable bool "`ddclient_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_oom_killer:
        ```

    ??? variable int "`ddclient_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        ddclient_role_docker_oom_score_adj:
        ```

    ??? variable bool "`ddclient_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_output_logs:
        ```

    ??? variable bool "`ddclient_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_paused:
        ```

    ??? variable bool "`ddclient_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_recreate:
        ```

    ??? variable int "`ddclient_role_docker_restart_retries`"

        ```yaml
        # Type: int
        ddclient_role_docker_restart_retries:
        ```

    ??? variable string "`ddclient_role_docker_stop_signal`"

        ```yaml
        # Type: string
        ddclient_role_docker_stop_signal:
        ```

    ??? variable int "`ddclient_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        ddclient_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`ddclient_role_docker_capabilities`"

        ```yaml
        # Type: list
        ddclient_role_docker_capabilities:
        ```

    ??? variable string "`ddclient_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        ddclient_role_docker_cgroup_parent:
        ```

    ??? variable list "`ddclient_role_docker_commands`"

        ```yaml
        # Type: list
        ddclient_role_docker_commands:
        ```

    ??? variable int "`ddclient_role_docker_create_timeout`"

        ```yaml
        # Type: int
        ddclient_role_docker_create_timeout:
        ```

    ??? variable list "`ddclient_role_docker_entrypoint`"

        ```yaml
        # Type: list
        ddclient_role_docker_entrypoint:
        ```

    ??? variable string "`ddclient_role_docker_env_file`"

        ```yaml
        # Type: string
        ddclient_role_docker_env_file:
        ```

    ??? variable dict "`ddclient_role_docker_labels`"

        ```yaml
        # Type: dict
        ddclient_role_docker_labels:
        ```

    ??? variable bool "`ddclient_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_labels_use_common:
        ```

    ??? variable bool "`ddclient_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_read_only:
        ```

    ??? variable string "`ddclient_role_docker_runtime`"

        ```yaml
        # Type: string
        ddclient_role_docker_runtime:
        ```

    ??? variable dict "`ddclient_role_docker_sysctls`"

        ```yaml
        # Type: dict
        ddclient_role_docker_sysctls:
        ```

    ??? variable list "`ddclient_role_docker_ulimits`"

        ```yaml
        # Type: list
        ddclient_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`ddclient_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        ddclient_role_autoheal_enabled: true
        ```

    ??? variable string "`ddclient_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        ddclient_role_depends_on: ""
        ```

    ??? variable string "`ddclient_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        ddclient_role_depends_on_delay: "0"
        ```

    ??? variable string "`ddclient_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        ddclient_role_depends_on_healthchecks:
        ```

    ??? variable bool "`ddclient_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        ddclient_role_diun_enabled: true
        ```

    ??? variable bool "`ddclient_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        ddclient_role_docker_controller: true
        ```

    ??? variable list "`ddclient_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        ddclient_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`ddclient_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        ddclient_role_docker_volumes_download:
        ```

    ??? variable list "`ddclient_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        ddclient_role_paths_folders_list_custom:
        ```

    ??? variable string "`ddclient_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        ddclient_role_paths_group:
        ```

    ??? variable string "`ddclient_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        ddclient_role_paths_owner:
        ```

    ??? variable string "`ddclient_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        ddclient_role_paths_permissions:
        ```

    ??? variable bool "`ddclient_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        ddclient_role_paths_recursive:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
