---
icon: material/docker
status: outdated
hide:
  - tags
tags:
  - recyclarr
  - sonarr
  - radarr
saltbox_automation:
  app_links:
    - name: Manual
      url: https://recyclarr.dev/wiki
      type: documentation
      purpose: manual
    - name: Versions
      url: https://ghcr.io/recyclarr/recyclarr
      type: docker
      purpose: release
    - name: Community
      url: https://discord.com/invite/Vau8dZ3
      type: discord
      purpose: community
  project_description:
    name: Recyclarr
    summary: |-
      a command-line application designed to automatically synchronize recommended settings from the TRaSH Guides to Sonarr and Radarr instances.
    link: https://recyclarr.dev
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Recyclarr

## Overview

[Recyclarr](https://recyclarr.dev) is a command-line application designed to automatically synchronize recommended settings from the TRaSH Guides to Sonarr and Radarr instances.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://recyclarr.dev/wiki){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://ghcr.io/recyclarr/recyclarr){ .md-button .md-button--stretch }

[:fontawesome-brands-discord:**Community**](https://discord.com/invite/Vau8dZ3){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-recyclarr
```

## Usage

Recyclarr runs as a server that stays up and syncs on a schedule. The role generates the API key the server requires, so there is nothing to set up for it.

### Configuration

If no configuration file exists, the role creates a starter `/opt/recyclarr/recyclarr.yml`. It is not functional out of the box; edit it to provision your Sonarr/Radarr details and preferred settings.

- Configure Sonarr section

  ```yaml
  sonarr:
    sonarr:
      base_url: http://sonarr:8989
      api_key: your_sonarr_api_key
  ```

- Configure Radarr section

  ```yaml
  radarr:
    radarr:
      base_url: http://radarr:7878
      api_key: your_radarr_api_key
  ```

Follow the [configuration reference](https://recyclarr.dev/reference/configuration/) to complete the configuration. Recyclarr picks up changes to this file within about a minute, without a restart.

!!! warning
    Recyclarr checks every configuration file when it starts and refuses to start if any of them has an error, which shows up as the container restarting in a loop. Run `docker logs recyclarr` to see what needs fixing.

### Schedule

Recyclarr syncs daily at midnight by default. To use a different schedule, set it in `/opt/recyclarr/settings.yml` using standard cron syntax.

```yaml
server:
  schedule:
    cron: "0 4 * * *"
```

Restart the container for the change to take effect.

```shell
docker restart recyclarr
```

### Manual sync

```shell
docker exec recyclarr recyclarr sync
```

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        recyclarr_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `recyclarr_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `recyclarr_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`recyclarr_name`"

        ```yaml
        # Type: string
        recyclarr_name: recyclarr
        ```

=== "Paths"

    ??? variable string "`recyclarr_role_paths_folder`"

        ```yaml
        # Type: string
        recyclarr_role_paths_folder: "{{ recyclarr_name }}"
        ```

    ??? variable string "`recyclarr_role_paths_location`"

        ```yaml
        # Type: string
        recyclarr_role_paths_location: "{{ server_appdata_path }}/{{ recyclarr_role_paths_folder }}"
        ```

=== "Settings"

    ??? variable string "`recyclarr_role_api_key`"

        ```yaml
        # Key that protects the Recyclarr server and that its command-line client
        # uses to send commands to it. Must be at least 32 characters.
        # Type: string
        recyclarr_role_api_key: "{{ recyclarr_saltbox_facts.facts.api_key }}"
        ```

    ??? variable string "`recyclarr_role_auth_username`"

        ```yaml
        # Sign-in for the web UI. The password must be 12 to 128 characters and the
        # username at most 64. Set the password to "" to turn this sign-in off, for
        # example when signing in through an OpenID Connect provider instead, which is
        # set up with the RECYCLARR_AUTH_OIDC_ variables in
        # recyclarr_role_docker_envs_custom.
        # Type: string
        recyclarr_role_auth_username: "{{ user.name }}"
        ```

    ??? variable string "`recyclarr_role_auth_password`"

        ```yaml
        # Type: string
        recyclarr_role_auth_password: "{{ user.pass }}"
        ```

=== "Web"

    ??? variable string "`recyclarr_role_web_subdomain`"

        ```yaml
        # Type: string
        recyclarr_role_web_subdomain: "{{ recyclarr_name }}"
        ```

    ??? variable string "`recyclarr_role_web_domain`"

        ```yaml
        # Type: string
        recyclarr_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`recyclarr_role_web_port`"

        ```yaml
        # Type: string
        recyclarr_role_web_port: "7982"
        ```

    ??? variable string "`recyclarr_role_web_url`"

        ```yaml
        # Type: string
        recyclarr_role_web_url: "{{ lookup('role_web', role='recyclarr', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`recyclarr_role_dns_record`"

        ```yaml
        # Type: string
        recyclarr_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='recyclarr') }}"
        ```

    ??? variable string "`recyclarr_role_dns_zone`"

        ```yaml
        # Type: string
        recyclarr_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='recyclarr') }}"
        ```

    ??? variable bool "`recyclarr_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`recyclarr_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_sso_middleware: "{{ traefik_default_sso_middleware }}"
        ```

    ??? variable string "`recyclarr_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`recyclarr_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`recyclarr_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`recyclarr_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`recyclarr_role_traefik_certresolver`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`recyclarr_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_traefik_enabled: true
        ```

    ??? variable bool "`recyclarr_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_traefik_api_enabled: true
        ```

    ??? variable string "`recyclarr_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_api_endpoint: "PathPrefix(`/api`)"
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`recyclarr_role_docker_container`"

        ```yaml
        # Type: string
        recyclarr_role_docker_container: "{{ recyclarr_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`recyclarr_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_image_pull: true
        ```

    ??? variable string "`recyclarr_role_docker_image_repo`"

        ```yaml
        # Type: string
        recyclarr_role_docker_image_repo: "ghcr.io/recyclarr/recyclarr"
        ```

    ??? variable string "`recyclarr_role_docker_image_tag`"

        ```yaml
        # Type: string
        recyclarr_role_docker_image_tag: "9"
        ```

    ??? variable string "`recyclarr_role_docker_image`"

        ```yaml
        # Type: string
        recyclarr_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='recyclarr') }}:{{ lookup('role_var', '_docker_image_tag', role='recyclarr') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`recyclarr_role_docker_envs_default`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_envs_default:
          TZ: "{{ tz }}"
          RECYCLARR_API_KEY: "{{ lookup('role_var', '_api_key', role='recyclarr') }}"
          RECYCLARR_AUTH_USERNAME: "{{ lookup('role_var', '_auth_username', role='recyclarr')
                                    if (lookup('role_var', '_auth_password', role='recyclarr') | string | length > 0)
                                    else omit }}"
          RECYCLARR_AUTH_PASSWORD: "{{ (lookup('role_var', '_auth_password', role='recyclarr') | string)
                                    if (lookup('role_var', '_auth_password', role='recyclarr') | string | length > 0)
                                    else omit }}"
        ```

    ??? variable dict "`recyclarr_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`recyclarr_role_docker_volumes_default`"

        ```yaml
        # Type: list
        recyclarr_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='recyclarr') }}:/config"
        ```

    ??? variable list "`recyclarr_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        recyclarr_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`recyclarr_role_docker_hostname`"

        ```yaml
        # Type: string
        recyclarr_role_docker_hostname: "{{ recyclarr_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`recyclarr_role_docker_networks_alias`"

        ```yaml
        # Type: string
        recyclarr_role_docker_networks_alias: "{{ recyclarr_name }}"
        ```

    ??? variable list "`recyclarr_role_docker_networks_default`"

        ```yaml
        # Type: list
        recyclarr_role_docker_networks_default: []
        ```

    ??? variable list "`recyclarr_role_docker_networks_custom`"

        ```yaml
        # Type: list
        recyclarr_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`recyclarr_role_docker_restart_policy`"

        ```yaml
        # Type: string
        recyclarr_role_docker_restart_policy: unless-stopped
        ```

    <h5>User</h5>

    ??? variable string "`recyclarr_role_docker_user`"

        ```yaml
        # Type: string
        recyclarr_role_docker_user: "{{ uid }}:{{ gid }}"
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`recyclarr_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        recyclarr_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`recyclarr_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        recyclarr_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`recyclarr_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        recyclarr_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`recyclarr_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        recyclarr_role_docker_blkio_weight:
        ```

    ??? variable int "`recyclarr_role_docker_cpu_period`"

        ```yaml
        # Type: int
        recyclarr_role_docker_cpu_period:
        ```

    ??? variable int "`recyclarr_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        recyclarr_role_docker_cpu_quota:
        ```

    ??? variable int "`recyclarr_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        recyclarr_role_docker_cpu_shares:
        ```

    ??? variable string "`recyclarr_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        recyclarr_role_docker_cpus:
        ```

    ??? variable string "`recyclarr_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        recyclarr_role_docker_cpuset_cpus:
        ```

    ??? variable string "`recyclarr_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        recyclarr_role_docker_cpuset_mems:
        ```

    ??? variable string "`recyclarr_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        recyclarr_role_docker_kernel_memory:
        ```

    ??? variable string "`recyclarr_role_docker_memory`"

        ```yaml
        # Type: string
        recyclarr_role_docker_memory:
        ```

    ??? variable string "`recyclarr_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        recyclarr_role_docker_memory_reservation:
        ```

    ??? variable string "`recyclarr_role_docker_memory_swap`"

        ```yaml
        # Type: string
        recyclarr_role_docker_memory_swap:
        ```

    ??? variable int "`recyclarr_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        recyclarr_role_docker_memory_swappiness:
        ```

    ??? variable string "`recyclarr_role_docker_shm_size`"

        ```yaml
        # Type: string
        recyclarr_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`recyclarr_role_docker_cap_drop`"

        ```yaml
        # Type: list
        recyclarr_role_docker_cap_drop:
        ```

    ??? variable string "`recyclarr_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        recyclarr_role_docker_cgroupns_mode:
        ```

    ??? variable list "`recyclarr_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        recyclarr_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`recyclarr_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        recyclarr_role_docker_device_read_bps:
        ```

    ??? variable list "`recyclarr_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        recyclarr_role_docker_device_read_iops:
        ```

    ??? variable list "`recyclarr_role_docker_device_requests`"

        ```yaml
        # Type: list
        recyclarr_role_docker_device_requests:
        ```

    ??? variable list "`recyclarr_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        recyclarr_role_docker_device_write_bps:
        ```

    ??? variable list "`recyclarr_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        recyclarr_role_docker_device_write_iops:
        ```

    ??? variable list "`recyclarr_role_docker_devices`"

        ```yaml
        # Type: list
        recyclarr_role_docker_devices:
        ```

    ??? variable list "`recyclarr_role_docker_groups`"

        ```yaml
        # Type: list
        recyclarr_role_docker_groups:
        ```

    ??? variable bool "`recyclarr_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_privileged:
        ```

    ??? variable list "`recyclarr_role_docker_security_opts`"

        ```yaml
        # Type: list
        recyclarr_role_docker_security_opts:
        ```

    ??? variable string "`recyclarr_role_docker_userns_mode`"

        ```yaml
        # Type: string
        recyclarr_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`recyclarr_role_docker_dns_opts`"

        ```yaml
        # Type: list
        recyclarr_role_docker_dns_opts:
        ```

    ??? variable list "`recyclarr_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        recyclarr_role_docker_dns_search_domains:
        ```

    ??? variable list "`recyclarr_role_docker_dns_servers`"

        ```yaml
        # Type: list
        recyclarr_role_docker_dns_servers:
        ```

    ??? variable string "`recyclarr_role_docker_domainname`"

        ```yaml
        # Type: string
        recyclarr_role_docker_domainname:
        ```

    ??? variable list "`recyclarr_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        recyclarr_role_docker_exposed_ports:
        ```

    ??? variable dict "`recyclarr_role_docker_hosts`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_hosts:
        ```

    ??? variable bool "`recyclarr_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_hosts_use_common:
        ```

    ??? variable string "`recyclarr_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        recyclarr_role_docker_ipc_mode:
        ```

    ??? variable list "`recyclarr_role_docker_links`"

        ```yaml
        # Type: list
        recyclarr_role_docker_links:
        ```

    ??? variable string "`recyclarr_role_docker_network_mode`"

        ```yaml
        # Type: string
        recyclarr_role_docker_network_mode:
        ```

    ??? variable string "`recyclarr_role_docker_pid_mode`"

        ```yaml
        # Type: string
        recyclarr_role_docker_pid_mode:
        ```

    ??? variable list "`recyclarr_role_docker_ports`"

        ```yaml
        # Type: list
        recyclarr_role_docker_ports:
        ```

    ??? variable string "`recyclarr_role_docker_uts`"

        ```yaml
        # Type: string
        recyclarr_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`recyclarr_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_keep_volumes:
        ```

    ??? variable list "`recyclarr_role_docker_mounts`"

        ```yaml
        # Type: list
        recyclarr_role_docker_mounts:
        ```

    ??? variable dict "`recyclarr_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_storage_opts:
        ```

    ??? variable list "`recyclarr_role_docker_tmpfs`"

        ```yaml
        # Type: list
        recyclarr_role_docker_tmpfs:
        ```

    ??? variable string "`recyclarr_role_docker_volume_driver`"

        ```yaml
        # Type: string
        recyclarr_role_docker_volume_driver:
        ```

    ??? variable list "`recyclarr_role_docker_volumes_from`"

        ```yaml
        # Type: list
        recyclarr_role_docker_volumes_from:
        ```

    ??? variable bool "`recyclarr_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_volumes_global:
        ```

    ??? variable string "`recyclarr_role_docker_working_dir`"

        ```yaml
        # Type: string
        recyclarr_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`recyclarr_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_auto_remove:
        ```

    ??? variable bool "`recyclarr_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_cleanup:
        ```

    ??? variable bool "`recyclarr_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_force_kill:
        ```

    ??? variable dict "`recyclarr_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_healthcheck:
        ```

    ??? variable int "`recyclarr_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        recyclarr_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`recyclarr_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_init:
        ```

    ??? variable string "`recyclarr_role_docker_kill_signal`"

        ```yaml
        # Type: string
        recyclarr_role_docker_kill_signal:
        ```

    ??? variable string "`recyclarr_role_docker_log_driver`"

        ```yaml
        # Type: string
        recyclarr_role_docker_log_driver:
        ```

    ??? variable dict "`recyclarr_role_docker_log_options`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_log_options:
        ```

    ??? variable bool "`recyclarr_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_oom_killer:
        ```

    ??? variable int "`recyclarr_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        recyclarr_role_docker_oom_score_adj:
        ```

    ??? variable bool "`recyclarr_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_output_logs:
        ```

    ??? variable bool "`recyclarr_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_paused:
        ```

    ??? variable bool "`recyclarr_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_recreate:
        ```

    ??? variable int "`recyclarr_role_docker_restart_retries`"

        ```yaml
        # Type: int
        recyclarr_role_docker_restart_retries:
        ```

    ??? variable string "`recyclarr_role_docker_stop_signal`"

        ```yaml
        # Type: string
        recyclarr_role_docker_stop_signal:
        ```

    ??? variable int "`recyclarr_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        recyclarr_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`recyclarr_role_docker_capabilities`"

        ```yaml
        # Type: list
        recyclarr_role_docker_capabilities:
        ```

    ??? variable string "`recyclarr_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        recyclarr_role_docker_cgroup_parent:
        ```

    ??? variable list "`recyclarr_role_docker_commands`"

        ```yaml
        # Type: list
        recyclarr_role_docker_commands:
        ```

    ??? variable int "`recyclarr_role_docker_create_timeout`"

        ```yaml
        # Type: int
        recyclarr_role_docker_create_timeout:
        ```

    ??? variable list "`recyclarr_role_docker_entrypoint`"

        ```yaml
        # Type: list
        recyclarr_role_docker_entrypoint:
        ```

    ??? variable string "`recyclarr_role_docker_env_file`"

        ```yaml
        # Type: string
        recyclarr_role_docker_env_file:
        ```

    ??? variable dict "`recyclarr_role_docker_labels`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_labels:
        ```

    ??? variable bool "`recyclarr_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_labels_use_common:
        ```

    ??? variable bool "`recyclarr_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_read_only:
        ```

    ??? variable string "`recyclarr_role_docker_runtime`"

        ```yaml
        # Type: string
        recyclarr_role_docker_runtime:
        ```

    ??? variable dict "`recyclarr_role_docker_sysctls`"

        ```yaml
        # Type: dict
        recyclarr_role_docker_sysctls:
        ```

    ??? variable list "`recyclarr_role_docker_ulimits`"

        ```yaml
        # Type: list
        recyclarr_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`recyclarr_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        recyclarr_role_autoheal_enabled: true
        ```

    ??? variable string "`recyclarr_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        recyclarr_role_depends_on: ""
        ```

    ??? variable string "`recyclarr_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        recyclarr_role_depends_on_delay: "0"
        ```

    ??? variable string "`recyclarr_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        recyclarr_role_depends_on_healthchecks:
        ```

    ??? variable bool "`recyclarr_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        recyclarr_role_diun_enabled: true
        ```

    ??? variable bool "`recyclarr_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        recyclarr_role_dns_enabled: true
        ```

    ??? variable bool "`recyclarr_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        recyclarr_role_docker_controller: true
        ```

    ??? variable list "`recyclarr_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        recyclarr_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`recyclarr_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_docker_volumes_download:
        ```

    ??? variable list "`recyclarr_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        recyclarr_role_paths_folders_list_custom:
        ```

    ??? variable string "`recyclarr_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        recyclarr_role_paths_group:
        ```

    ??? variable string "`recyclarr_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        recyclarr_role_paths_owner:
        ```

    ??? variable string "`recyclarr_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        recyclarr_role_paths_permissions:
        ```

    ??? variable bool "`recyclarr_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        recyclarr_role_paths_recursive:
        ```

    ??? variable list "`recyclarr_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        recyclarr_role_themepark_addons:
        ```

    ??? variable string "`recyclarr_role_themepark_app`"

        ```yaml
        # Type: string
        recyclarr_role_themepark_app:
        ```

    ??? variable string "`recyclarr_role_themepark_theme`"

        ```yaml
        # Type: string
        recyclarr_role_themepark_theme:
        ```

    ??? variable string "`recyclarr_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`recyclarr_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`recyclarr_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`recyclarr_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`recyclarr_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_basicauth_password:
        ```

    ??? variable string "`recyclarr_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_basicauth_username:
        ```

    ??? variable bool "`recyclarr_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`recyclarr_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`recyclarr_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`recyclarr_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_middleware_http:
        ```

    ??? variable bool "`recyclarr_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`recyclarr_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        recyclarr_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`recyclarr_role_traefik_priority`"

        ```yaml
        # Type: string
        recyclarr_role_traefik_priority:
        ```

    ??? variable bool "`recyclarr_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`recyclarr_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`recyclarr_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        recyclarr_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`recyclarr_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        recyclarr_role_web_api_http_port:
        ```

    ??? variable string "`recyclarr_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        recyclarr_role_web_api_http_scheme:
        ```

    ??? variable dict "`recyclarr_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        recyclarr_role_web_api_http_serverstransport:
        ```

    ??? variable string "`recyclarr_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        recyclarr_role_web_api_port:
        ```

    ??? variable string "`recyclarr_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        recyclarr_role_web_api_scheme:
        ```

    ??? variable dict "`recyclarr_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        recyclarr_role_web_api_serverstransport:
        ```

    ??? variable list "`recyclarr_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        recyclarr_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            recyclarr_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "recyclarr2.{{ user.domain }}"
              - "recyclarr.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`recyclarr_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        recyclarr_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            recyclarr_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'recyclarr2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`recyclarr_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        recyclarr_role_web_http_port:
        ```

    ??? variable string "`recyclarr_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        recyclarr_role_web_http_scheme:
        ```

    ??? variable dict "`recyclarr_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        recyclarr_role_web_http_serverstransport:
        ```

    ??? variable string "`recyclarr_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        recyclarr_role_web_scheme:
        ```

    ??? variable dict "`recyclarr_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        recyclarr_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
