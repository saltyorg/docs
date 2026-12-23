---
icon: material/docker
title: HandBrake
hide:
  - tags
tags:
  - handbrake
  - media
  - encoding
saltbox_automation:
  app_links:
    - name: Manual
      url: https://handbrake.fr/docs
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/jlesage/handbrake/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: HandBrake
    summary: |-
      a tool for converting video from nearly any format to a selection of modern, widely supported codecs.
    link: https://handbrake.fr/
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# HandBrake

## Overview

[HandBrake](https://handbrake.fr/) is a tool for converting video from nearly any format to a selection of modern, widely supported codecs.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://handbrake.fr/docs){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/jlesage/handbrake/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-handbrake
```

## Usage

Visit <https://handbrake.iYOUR_DOMAIN_NAMEi>.

1. Edit the HandBrake section in Sandbox `settings.yml` and enter your desired password. Please note that it MUST be less than eight characters.

    ```yaml
    handbrake:
      handbrake_pass: saltbox
    ```

2. Run the role install command

    ```shell
    sb install sandbox-handbrake
    ```

3. Access HandBrake <https://handbrake.iYOUR_DOMAIN_NAMEi>

4. See the HandBrake documentation for usage:
      - [:octicons-link-16: Documentation](https://handbrake.fr/docs){: .header-icons }

!!! tip
      This container has an automatic video converter built in, see the [container documentation here](https://github.com/jlesage/docker-handbrake#automatic-video-conversion){: .header-icons }.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        handbrake_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `handbrake_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `handbrake_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`handbrake_name`"

        ```yaml
        # Type: string
        handbrake_name: handbrake
        ```

=== "Paths"

    ??? variable string "`handbrake_role_paths_folder`"

        ```yaml
        # Type: string
        handbrake_role_paths_folder: "{{ handbrake_name }}"
        ```

    ??? variable string "`handbrake_role_paths_location`"

        ```yaml
        # Type: string
        handbrake_role_paths_location: "{{ server_appdata_path }}/{{ handbrake_role_paths_folder }}"
        ```

=== "Settings"

    ??? variable string "`handbrake_role_handbrake_pass`"

        ```yaml
        # Type: string
        handbrake_role_handbrake_pass: "saltbox"
        ```

=== "Web"

    ??? variable string "`handbrake_role_web_subdomain`"

        ```yaml
        # Type: string
        handbrake_role_web_subdomain: "{{ handbrake_name }}"
        ```

    ??? variable string "`handbrake_role_web_domain`"

        ```yaml
        # Type: string
        handbrake_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`handbrake_role_web_port`"

        ```yaml
        # Type: string
        handbrake_role_web_port: "5800"
        ```

    ??? variable string "`handbrake_role_web_url`"

        ```yaml
        # Type: string
        handbrake_role_web_url: "{{ lookup('role_web', role='handbrake', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`handbrake_role_dns_record`"

        ```yaml
        # Type: string
        handbrake_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='handbrake') }}"
        ```

    ??? variable string "`handbrake_role_dns_zone`"

        ```yaml
        # Type: string
        handbrake_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='handbrake') }}"
        ```

    ??? variable bool "`handbrake_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`handbrake_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        handbrake_role_traefik_sso_middleware: ""
        ```

    ??? variable string "`handbrake_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        handbrake_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`handbrake_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        handbrake_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`handbrake_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        handbrake_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`handbrake_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        handbrake_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`handbrake_role_traefik_certresolver`"

        ```yaml
        # Type: string
        handbrake_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`handbrake_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_traefik_enabled: true
        ```

    ??? variable bool "`handbrake_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_traefik_api_enabled: false
        ```

    ??? variable string "`handbrake_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        handbrake_role_traefik_api_endpoint: ""
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`handbrake_role_docker_container`"

        ```yaml
        # Type: string
        handbrake_role_docker_container: "{{ handbrake_name }}"
        ```

    <h5>GPU</h5>

    ??? variable bool "`handbrake_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        handbrake_role_docker_gpu_enabled: true
        ```

    ??? variable bool "`handbrake_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        handbrake_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`handbrake_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        handbrake_role_docker_dev_dri_disabled: false
        ```

    <h5>Image</h5>

    ??? variable bool "`handbrake_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_image_pull: true
        ```

    ??? variable string "`handbrake_role_docker_image_repo`"

        ```yaml
        # Type: string
        handbrake_role_docker_image_repo: "jlesage/handbrake"
        ```

    ??? variable string "`handbrake_role_docker_image_tag`"

        ```yaml
        # Type: string
        handbrake_role_docker_image_tag: "latest"
        ```

    ??? variable string "`handbrake_role_docker_image`"

        ```yaml
        # Type: string
        handbrake_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='handbrake') }}:{{ lookup('role_var', '_docker_image_tag', role='handbrake') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`handbrake_role_docker_envs_default`"

        ```yaml
        # Type: dict
        handbrake_role_docker_envs_default:
          USER_ID: "{{ uid }}"
          GROUP_ID: "{{ gid }}"
          TZ: "{{ tz }}"
          CLEAN_TMP_DIR: "1"
          ENABLE_CJK_FONT: "1"
          VNC_PASSWORD: "{{ lookup('role_var', '_handbrake_pass', role='handbrake') }}"
        ```

    ??? variable dict "`handbrake_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        handbrake_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`handbrake_role_docker_volumes_default`"

        ```yaml
        # Type: list
        handbrake_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='handbrake') }}:/config"
          - "/mnt:/storage:ro"
          - "/mnt/unionfs/downloads/handbrake/watch:/watch"
          - "/mnt/unionfs/downloads/handbrake/output:/output"
        ```

    ??? variable list "`handbrake_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        handbrake_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`handbrake_role_docker_hostname`"

        ```yaml
        # Type: string
        handbrake_role_docker_hostname: "{{ handbrake_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`handbrake_role_docker_networks_alias`"

        ```yaml
        # Type: string
        handbrake_role_docker_networks_alias: "{{ handbrake_name }}"
        ```

    ??? variable list "`handbrake_role_docker_networks_default`"

        ```yaml
        # Type: list
        handbrake_role_docker_networks_default: []
        ```

    ??? variable list "`handbrake_role_docker_networks_custom`"

        ```yaml
        # Type: list
        handbrake_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`handbrake_role_docker_restart_policy`"

        ```yaml
        # Type: string
        handbrake_role_docker_restart_policy: unless-stopped
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>Resource Limits</h5>

    ??? variable int "`handbrake_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        handbrake_role_docker_blkio_weight:
        ```

    ??? variable int "`handbrake_role_docker_cpu_period`"

        ```yaml
        # Type: int
        handbrake_role_docker_cpu_period:
        ```

    ??? variable int "`handbrake_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        handbrake_role_docker_cpu_quota:
        ```

    ??? variable int "`handbrake_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        handbrake_role_docker_cpu_shares:
        ```

    ??? variable string "`handbrake_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        handbrake_role_docker_cpus:
        ```

    ??? variable string "`handbrake_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        handbrake_role_docker_cpuset_cpus:
        ```

    ??? variable string "`handbrake_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        handbrake_role_docker_cpuset_mems:
        ```

    ??? variable string "`handbrake_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        handbrake_role_docker_kernel_memory:
        ```

    ??? variable string "`handbrake_role_docker_memory`"

        ```yaml
        # Type: string
        handbrake_role_docker_memory:
        ```

    ??? variable string "`handbrake_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        handbrake_role_docker_memory_reservation:
        ```

    ??? variable string "`handbrake_role_docker_memory_swap`"

        ```yaml
        # Type: string
        handbrake_role_docker_memory_swap:
        ```

    ??? variable int "`handbrake_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        handbrake_role_docker_memory_swappiness:
        ```

    ??? variable string "`handbrake_role_docker_shm_size`"

        ```yaml
        # Type: string
        handbrake_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`handbrake_role_docker_cap_drop`"

        ```yaml
        # Type: list
        handbrake_role_docker_cap_drop:
        ```

    ??? variable string "`handbrake_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        handbrake_role_docker_cgroupns_mode:
        ```

    ??? variable list "`handbrake_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        handbrake_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`handbrake_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        handbrake_role_docker_device_read_bps:
        ```

    ??? variable list "`handbrake_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        handbrake_role_docker_device_read_iops:
        ```

    ??? variable list "`handbrake_role_docker_device_requests`"

        ```yaml
        # Type: list
        handbrake_role_docker_device_requests:
        ```

    ??? variable list "`handbrake_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        handbrake_role_docker_device_write_bps:
        ```

    ??? variable list "`handbrake_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        handbrake_role_docker_device_write_iops:
        ```

    ??? variable list "`handbrake_role_docker_devices`"

        ```yaml
        # Type: list
        handbrake_role_docker_devices:
        ```

    ??? variable list "`handbrake_role_docker_groups`"

        ```yaml
        # Type: list
        handbrake_role_docker_groups:
        ```

    ??? variable bool "`handbrake_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_privileged:
        ```

    ??? variable list "`handbrake_role_docker_security_opts`"

        ```yaml
        # Type: list
        handbrake_role_docker_security_opts:
        ```

    ??? variable string "`handbrake_role_docker_user`"

        ```yaml
        # Type: string
        handbrake_role_docker_user:
        ```

    ??? variable string "`handbrake_role_docker_userns_mode`"

        ```yaml
        # Type: string
        handbrake_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`handbrake_role_docker_dns_opts`"

        ```yaml
        # Type: list
        handbrake_role_docker_dns_opts:
        ```

    ??? variable list "`handbrake_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        handbrake_role_docker_dns_search_domains:
        ```

    ??? variable list "`handbrake_role_docker_dns_servers`"

        ```yaml
        # Type: list
        handbrake_role_docker_dns_servers:
        ```

    ??? variable string "`handbrake_role_docker_domainname`"

        ```yaml
        # Type: string
        handbrake_role_docker_domainname:
        ```

    ??? variable list "`handbrake_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        handbrake_role_docker_exposed_ports:
        ```

    ??? variable dict "`handbrake_role_docker_hosts`"

        ```yaml
        # Type: dict
        handbrake_role_docker_hosts:
        ```

    ??? variable bool "`handbrake_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_hosts_use_common:
        ```

    ??? variable string "`handbrake_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        handbrake_role_docker_ipc_mode:
        ```

    ??? variable list "`handbrake_role_docker_links`"

        ```yaml
        # Type: list
        handbrake_role_docker_links:
        ```

    ??? variable string "`handbrake_role_docker_network_mode`"

        ```yaml
        # Type: string
        handbrake_role_docker_network_mode:
        ```

    ??? variable string "`handbrake_role_docker_pid_mode`"

        ```yaml
        # Type: string
        handbrake_role_docker_pid_mode:
        ```

    ??? variable list "`handbrake_role_docker_ports`"

        ```yaml
        # Type: list
        handbrake_role_docker_ports:
        ```

    ??? variable string "`handbrake_role_docker_uts`"

        ```yaml
        # Type: string
        handbrake_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`handbrake_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_keep_volumes:
        ```

    ??? variable list "`handbrake_role_docker_mounts`"

        ```yaml
        # Type: list
        handbrake_role_docker_mounts:
        ```

    ??? variable dict "`handbrake_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        handbrake_role_docker_storage_opts:
        ```

    ??? variable list "`handbrake_role_docker_tmpfs`"

        ```yaml
        # Type: list
        handbrake_role_docker_tmpfs:
        ```

    ??? variable string "`handbrake_role_docker_volume_driver`"

        ```yaml
        # Type: string
        handbrake_role_docker_volume_driver:
        ```

    ??? variable list "`handbrake_role_docker_volumes_from`"

        ```yaml
        # Type: list
        handbrake_role_docker_volumes_from:
        ```

    ??? variable bool "`handbrake_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_volumes_global:
        ```

    ??? variable string "`handbrake_role_docker_working_dir`"

        ```yaml
        # Type: string
        handbrake_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`handbrake_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_auto_remove:
        ```

    ??? variable bool "`handbrake_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_cleanup:
        ```

    ??? variable bool "`handbrake_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_force_kill:
        ```

    ??? variable dict "`handbrake_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        handbrake_role_docker_healthcheck:
        ```

    ??? variable int "`handbrake_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        handbrake_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`handbrake_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_init:
        ```

    ??? variable string "`handbrake_role_docker_kill_signal`"

        ```yaml
        # Type: string
        handbrake_role_docker_kill_signal:
        ```

    ??? variable string "`handbrake_role_docker_log_driver`"

        ```yaml
        # Type: string
        handbrake_role_docker_log_driver:
        ```

    ??? variable dict "`handbrake_role_docker_log_options`"

        ```yaml
        # Type: dict
        handbrake_role_docker_log_options:
        ```

    ??? variable bool "`handbrake_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_oom_killer:
        ```

    ??? variable int "`handbrake_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        handbrake_role_docker_oom_score_adj:
        ```

    ??? variable bool "`handbrake_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_output_logs:
        ```

    ??? variable bool "`handbrake_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_paused:
        ```

    ??? variable bool "`handbrake_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_recreate:
        ```

    ??? variable int "`handbrake_role_docker_restart_retries`"

        ```yaml
        # Type: int
        handbrake_role_docker_restart_retries:
        ```

    ??? variable string "`handbrake_role_docker_stop_signal`"

        ```yaml
        # Type: string
        handbrake_role_docker_stop_signal:
        ```

    ??? variable int "`handbrake_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        handbrake_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`handbrake_role_docker_capabilities`"

        ```yaml
        # Type: list
        handbrake_role_docker_capabilities:
        ```

    ??? variable string "`handbrake_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        handbrake_role_docker_cgroup_parent:
        ```

    ??? variable list "`handbrake_role_docker_commands`"

        ```yaml
        # Type: list
        handbrake_role_docker_commands:
        ```

    ??? variable int "`handbrake_role_docker_create_timeout`"

        ```yaml
        # Type: int
        handbrake_role_docker_create_timeout:
        ```

    ??? variable list "`handbrake_role_docker_entrypoint`"

        ```yaml
        # Type: list
        handbrake_role_docker_entrypoint:
        ```

    ??? variable string "`handbrake_role_docker_env_file`"

        ```yaml
        # Type: string
        handbrake_role_docker_env_file:
        ```

    ??? variable dict "`handbrake_role_docker_labels`"

        ```yaml
        # Type: dict
        handbrake_role_docker_labels:
        ```

    ??? variable bool "`handbrake_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_labels_use_common:
        ```

    ??? variable bool "`handbrake_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_read_only:
        ```

    ??? variable string "`handbrake_role_docker_runtime`"

        ```yaml
        # Type: string
        handbrake_role_docker_runtime:
        ```

    ??? variable dict "`handbrake_role_docker_sysctls`"

        ```yaml
        # Type: dict
        handbrake_role_docker_sysctls:
        ```

    ??? variable list "`handbrake_role_docker_ulimits`"

        ```yaml
        # Type: list
        handbrake_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`handbrake_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        handbrake_role_autoheal_enabled: true
        ```

    ??? variable string "`handbrake_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        handbrake_role_depends_on: ""
        ```

    ??? variable string "`handbrake_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        handbrake_role_depends_on_delay: "0"
        ```

    ??? variable string "`handbrake_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        handbrake_role_depends_on_healthchecks:
        ```

    ??? variable bool "`handbrake_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        handbrake_role_diun_enabled: true
        ```

    ??? variable bool "`handbrake_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        handbrake_role_dns_enabled: true
        ```

    ??? variable bool "`handbrake_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        handbrake_role_docker_controller: true
        ```

    ??? variable list "`handbrake_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        handbrake_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`handbrake_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_docker_volumes_download:
        ```

    ??? variable list "`handbrake_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        handbrake_role_paths_folders_list_custom:
        ```

    ??? variable string "`handbrake_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        handbrake_role_paths_group:
        ```

    ??? variable string "`handbrake_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        handbrake_role_paths_owner:
        ```

    ??? variable string "`handbrake_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        handbrake_role_paths_permissions:
        ```

    ??? variable bool "`handbrake_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        handbrake_role_paths_recursive:
        ```

    ??? variable list "`handbrake_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        handbrake_role_themepark_addons:
        ```

    ??? variable string "`handbrake_role_themepark_app`"

        ```yaml
        # Type: string
        handbrake_role_themepark_app:
        ```

    ??? variable string "`handbrake_role_themepark_theme`"

        ```yaml
        # Type: string
        handbrake_role_themepark_theme:
        ```

    ??? variable string "`handbrake_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        handbrake_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`handbrake_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        handbrake_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`handbrake_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`handbrake_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`handbrake_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        handbrake_role_traefik_basicauth_password:
        ```

    ??? variable string "`handbrake_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        handbrake_role_traefik_basicauth_username:
        ```

    ??? variable bool "`handbrake_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        handbrake_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`handbrake_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        handbrake_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`handbrake_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        handbrake_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`handbrake_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        handbrake_role_traefik_middleware_http:
        ```

    ??? variable bool "`handbrake_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`handbrake_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        handbrake_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`handbrake_role_traefik_priority`"

        ```yaml
        # Type: string
        handbrake_role_traefik_priority:
        ```

    ??? variable bool "`handbrake_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        handbrake_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`handbrake_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        handbrake_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`handbrake_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        handbrake_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`handbrake_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        handbrake_role_web_api_http_port:
        ```

    ??? variable string "`handbrake_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        handbrake_role_web_api_http_scheme:
        ```

    ??? variable dict "`handbrake_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        handbrake_role_web_api_http_serverstransport:
        ```

    ??? variable string "`handbrake_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        handbrake_role_web_api_port:
        ```

    ??? variable string "`handbrake_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        handbrake_role_web_api_scheme:
        ```

    ??? variable dict "`handbrake_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        handbrake_role_web_api_serverstransport:
        ```

    ??? variable list "`handbrake_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        handbrake_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            handbrake_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "handbrake2.{{ user.domain }}"
              - "handbrake.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`handbrake_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        handbrake_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            handbrake_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'handbrake2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`handbrake_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        handbrake_role_web_http_port:
        ```

    ??? variable string "`handbrake_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        handbrake_role_web_http_scheme:
        ```

    ??? variable dict "`handbrake_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        handbrake_role_web_http_serverstransport:
        ```

    ??? variable string "`handbrake_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        handbrake_role_web_scheme:
        ```

    ??? variable dict "`handbrake_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        handbrake_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
