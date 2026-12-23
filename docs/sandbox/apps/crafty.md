---
icon: material/docker
title: Crafty Controller
hide:
  - tags
tags:
  - crafty
  - minecraft
  - gaming
saltbox_automation:
  app_links:
    - name: Manual
      url: https://docs.craftycontrol.com
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/arcadiatechnology/crafty-4/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: Crafty Controller
    summary: |-
      a cross-platform Minecraft server control panel with web-based interface. It features server scheduling, interactive console, and support for multiple server types including vanilla, modded, and plugin-based servers.
    link: https://craftycontrol.com/
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Crafty Controller

## Overview

[Crafty Controller](https://craftycontrol.com/) is a cross-platform Minecraft server control panel with web-based interface. It features server scheduling, interactive console, and support for multiple server types including vanilla, modded, and plugin-based servers.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://docs.craftycontrol.com){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/arcadiatechnology/crafty-4/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-crafty
```

## Usage

Visit <https://crafty.iYOUR_DOMAIN_NAMEi>.

Default credentials are generated on first run and stored in `default-creds.txt` in your app data folder.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        crafty_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `crafty_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `crafty_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`crafty_name`"

        ```yaml
        # Type: string
        crafty_name: crafty
        ```

=== "Paths"

    ??? variable string "`crafty_role_paths_folder`"

        ```yaml
        # Type: string
        crafty_role_paths_folder: "{{ crafty_name }}"
        ```

    ??? variable string "`crafty_role_paths_location`"

        ```yaml
        # Type: string
        crafty_role_paths_location: "{{ server_appdata_path }}/{{ crafty_role_paths_folder }}"
        ```

=== "Settings"

    ??? variable string "`crafty_role_admin_username`"

        ```yaml
        # Login for the account created when Crafty is first installed. Changing
        # these later doesn't change the existing account.
        # Type: string
        crafty_role_admin_username: "{{ user.name }}"
        ```

    ??? variable string "`crafty_role_admin_password`"

        ```yaml
        # Type: string
        crafty_role_admin_password: "{{ user.pass }}"
        ```

=== "Web"

    ??? variable string "`crafty_role_web_subdomain`"

        ```yaml
        # Type: string
        crafty_role_web_subdomain: "{{ crafty_name }}"
        ```

    ??? variable string "`crafty_role_web_domain`"

        ```yaml
        # Type: string
        crafty_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`crafty_role_web_port`"

        ```yaml
        # Type: string
        crafty_role_web_port: "8443"
        ```

    ??? variable string "`crafty_role_web_scheme`"

        ```yaml
        # Type: string
        crafty_role_web_scheme: "https"
        ```

    ??? variable string "`crafty_role_web_serverstransport`"

        ```yaml
        # Type: string
        crafty_role_web_serverstransport: "skipverify@file"
        ```

    ??? variable string "`crafty_role_web_url`"

        ```yaml
        # Type: string
        crafty_role_web_url: "{{ lookup('role_web', role='crafty', scheme='https') }}"
        ```

    ??? variable string "`crafty_role_dynmap_web_subdomain`"

        ```yaml
        # Type: string
        crafty_role_dynmap_web_subdomain: "{{ crafty_name }}-map"
        ```

    ??? variable string "`crafty_role_dynmap_web_domain`"

        ```yaml
        # Type: string
        crafty_role_dynmap_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`crafty_role_dynmap_web_port`"

        ```yaml
        # Type: string
        crafty_role_dynmap_web_port: "8123"
        ```

    ??? variable string "`crafty_role_dynmap_web_host`"

        ```yaml
        # Type: string
        crafty_role_dynmap_web_host: "{{ lookup('role_web', role='crafty', endpoint='dynmap_web') }}"
        ```

=== "DNS"

    ??? variable string "`crafty_role_dns_record`"

        ```yaml
        # Type: string
        crafty_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='crafty') }}"
        ```

    ??? variable string "`crafty_role_dns_zone`"

        ```yaml
        # Type: string
        crafty_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='crafty') }}"
        ```

    ??? variable bool "`crafty_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_dns_proxy: "{{ dns_proxied }}"
        ```

    ??? variable string "`crafty_role_dynmap_dns_record`"

        ```yaml
        # Type: string
        crafty_role_dynmap_dns_record: "{{ lookup('role_var', '_dynmap_web_subdomain', role='crafty') }}"
        ```

    ??? variable string "`crafty_role_dynmap_dns_zone`"

        ```yaml
        # Type: string
        crafty_role_dynmap_dns_zone: "{{ lookup('role_var', '_dynmap_web_domain', role='crafty') }}"
        ```

    ??? variable bool "`crafty_role_dynmap_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_dynmap_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`crafty_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        crafty_role_traefik_sso_middleware: ""
        ```

    ??? variable string "`crafty_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        crafty_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`crafty_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        crafty_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`crafty_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        crafty_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`crafty_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        crafty_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`crafty_role_traefik_certresolver`"

        ```yaml
        # Type: string
        crafty_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`crafty_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_traefik_enabled: true
        ```

    ??? variable bool "`crafty_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_traefik_api_enabled: false
        ```

    ??? variable string "`crafty_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        crafty_role_traefik_api_endpoint: ""
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`crafty_role_docker_container`"

        ```yaml
        # Type: string
        crafty_role_docker_container: "{{ crafty_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`crafty_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_image_pull: true
        ```

    ??? variable string "`crafty_role_docker_image_repo`"

        ```yaml
        # Type: string
        crafty_role_docker_image_repo: "arcadiatechnology/crafty-4"
        ```

    ??? variable string "`crafty_role_docker_image_tag`"

        ```yaml
        # Type: string
        crafty_role_docker_image_tag: "latest"
        ```

    ??? variable string "`crafty_role_docker_image`"

        ```yaml
        # Type: string
        crafty_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='crafty') }}:{{ lookup('role_var', '_docker_image_tag', role='crafty') }}"
        ```

    <h5>Ports</h5>

    ??? variable list "`crafty_role_docker_ports_default`"

        ```yaml
        # Type: list
        crafty_role_docker_ports_default:
          - "19132:19132/udp"
          - "25500-25600:25500-25600"
        ```

    ??? variable list "`crafty_role_docker_ports_custom`"

        ```yaml
        # Type: list
        crafty_role_docker_ports_custom: []
        ```

    <h5>Envs</h5>

    ??? variable dict "`crafty_role_docker_envs_default`"

        ```yaml
        # Type: dict
        crafty_role_docker_envs_default:
          TZ: "{{ tz }}"
        ```

    ??? variable dict "`crafty_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        crafty_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`crafty_role_docker_volumes_default`"

        ```yaml
        # Type: list
        crafty_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='crafty') }}/backups:/crafty/backups"
          - "{{ lookup('role_var', '_paths_location', role='crafty') }}/logs:/crafty/logs"
          - "{{ lookup('role_var', '_paths_location', role='crafty') }}/servers:/crafty/servers"
          - "{{ lookup('role_var', '_paths_location', role='crafty') }}/config:/crafty/app/config"
          - "{{ lookup('role_var', '_paths_location', role='crafty') }}/import:/crafty/import"
        ```

    ??? variable list "`crafty_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        crafty_role_docker_volumes_custom: []
        ```

    <h5>Labels</h5>

    ??? variable list "`crafty_role_docker_labels_default`"

        ```yaml
        # Type: list
        crafty_role_docker_labels_default:
          - '{ "traefik.http.routers.{{ crafty_name }}-map-http.entrypoints": "web" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map-http.service": "{{ crafty_name }}-map" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map-http.rule": "Host(`{{ lookup("role_var", "_dynmap_web_host", role="crafty") }}`)" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map-http.middlewares": "{{ traefik_default_middleware_http }}" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map-http.priority": "20" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.entrypoints": "websecure" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.service": "{{ crafty_name }}-map" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.rule": "Host(`{{ lookup("role_var", "_dynmap_web_host", role="crafty") }}`)" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.tls.options": "securetls@file" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.tls.certresolver": "{{ crafty_role_docker_labels_dynmap_certificate_plan_lookup.certresolver }}" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.middlewares": "{{ traefik_default_middleware }}" }'
          - '{ "traefik.http.routers.{{ crafty_name }}-map.priority": "20" }'
          - '{ "traefik.http.services.{{ crafty_name }}-map.loadbalancer.server.port": "{{ lookup("role_var", "_dynmap_web_port", role="crafty") }}" }'
        ```

    ??? variable string "`crafty_role_docker_labels_dynmap_certificate_domains`"

        ```yaml
        # Type: string
        crafty_role_docker_labels_dynmap_certificate_domains: "{{ crafty_role_docker_labels_dynmap_certificate_plan_lookup.domains }}"
        ```

    ??? variable dict "`crafty_role_docker_labels_dynmap_certificates`"

        ```yaml
        # Type: dict
        crafty_role_docker_labels_dynmap_certificates: "{{ crafty_role_docker_labels_dynmap_certificate_domains
                                                           | traefik_certificate_labels(crafty_name + '-map') }}"
        ```

    ??? variable dict "`crafty_role_docker_labels_custom`"

        ```yaml
        # Type: dict
        crafty_role_docker_labels_custom: {}
        ```

    <h5>Hostname</h5>

    ??? variable string "`crafty_role_docker_hostname`"

        ```yaml
        # Type: string
        crafty_role_docker_hostname: "{{ crafty_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`crafty_role_docker_networks_alias`"

        ```yaml
        # Type: string
        crafty_role_docker_networks_alias: "{{ crafty_name }}"
        ```

    ??? variable list "`crafty_role_docker_networks_default`"

        ```yaml
        # Type: list
        crafty_role_docker_networks_default: []
        ```

    ??? variable list "`crafty_role_docker_networks_custom`"

        ```yaml
        # Type: list
        crafty_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`crafty_role_docker_restart_policy`"

        ```yaml
        # Type: string
        crafty_role_docker_restart_policy: unless-stopped
        ```

    <h5>Stop Timeout</h5>

    ??? variable int "`crafty_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        crafty_role_docker_stop_timeout: 900
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`crafty_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        crafty_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`crafty_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        crafty_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`crafty_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        crafty_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`crafty_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        crafty_role_docker_blkio_weight:
        ```

    ??? variable int "`crafty_role_docker_cpu_period`"

        ```yaml
        # Type: int
        crafty_role_docker_cpu_period:
        ```

    ??? variable int "`crafty_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        crafty_role_docker_cpu_quota:
        ```

    ??? variable int "`crafty_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        crafty_role_docker_cpu_shares:
        ```

    ??? variable string "`crafty_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        crafty_role_docker_cpus:
        ```

    ??? variable string "`crafty_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        crafty_role_docker_cpuset_cpus:
        ```

    ??? variable string "`crafty_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        crafty_role_docker_cpuset_mems:
        ```

    ??? variable string "`crafty_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        crafty_role_docker_kernel_memory:
        ```

    ??? variable string "`crafty_role_docker_memory`"

        ```yaml
        # Type: string
        crafty_role_docker_memory:
        ```

    ??? variable string "`crafty_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        crafty_role_docker_memory_reservation:
        ```

    ??? variable string "`crafty_role_docker_memory_swap`"

        ```yaml
        # Type: string
        crafty_role_docker_memory_swap:
        ```

    ??? variable int "`crafty_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        crafty_role_docker_memory_swappiness:
        ```

    ??? variable string "`crafty_role_docker_shm_size`"

        ```yaml
        # Type: string
        crafty_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`crafty_role_docker_cap_drop`"

        ```yaml
        # Type: list
        crafty_role_docker_cap_drop:
        ```

    ??? variable string "`crafty_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        crafty_role_docker_cgroupns_mode:
        ```

    ??? variable list "`crafty_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        crafty_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`crafty_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        crafty_role_docker_device_read_bps:
        ```

    ??? variable list "`crafty_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        crafty_role_docker_device_read_iops:
        ```

    ??? variable list "`crafty_role_docker_device_requests`"

        ```yaml
        # Type: list
        crafty_role_docker_device_requests:
        ```

    ??? variable list "`crafty_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        crafty_role_docker_device_write_bps:
        ```

    ??? variable list "`crafty_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        crafty_role_docker_device_write_iops:
        ```

    ??? variable list "`crafty_role_docker_devices`"

        ```yaml
        # Type: list
        crafty_role_docker_devices:
        ```

    ??? variable list "`crafty_role_docker_groups`"

        ```yaml
        # Type: list
        crafty_role_docker_groups:
        ```

    ??? variable bool "`crafty_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_privileged:
        ```

    ??? variable list "`crafty_role_docker_security_opts`"

        ```yaml
        # Type: list
        crafty_role_docker_security_opts:
        ```

    ??? variable string "`crafty_role_docker_user`"

        ```yaml
        # Type: string
        crafty_role_docker_user:
        ```

    ??? variable string "`crafty_role_docker_userns_mode`"

        ```yaml
        # Type: string
        crafty_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`crafty_role_docker_dns_opts`"

        ```yaml
        # Type: list
        crafty_role_docker_dns_opts:
        ```

    ??? variable list "`crafty_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        crafty_role_docker_dns_search_domains:
        ```

    ??? variable list "`crafty_role_docker_dns_servers`"

        ```yaml
        # Type: list
        crafty_role_docker_dns_servers:
        ```

    ??? variable string "`crafty_role_docker_domainname`"

        ```yaml
        # Type: string
        crafty_role_docker_domainname:
        ```

    ??? variable list "`crafty_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        crafty_role_docker_exposed_ports:
        ```

    ??? variable dict "`crafty_role_docker_hosts`"

        ```yaml
        # Type: dict
        crafty_role_docker_hosts:
        ```

    ??? variable bool "`crafty_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_hosts_use_common:
        ```

    ??? variable string "`crafty_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        crafty_role_docker_ipc_mode:
        ```

    ??? variable list "`crafty_role_docker_links`"

        ```yaml
        # Type: list
        crafty_role_docker_links:
        ```

    ??? variable string "`crafty_role_docker_network_mode`"

        ```yaml
        # Type: string
        crafty_role_docker_network_mode:
        ```

    ??? variable string "`crafty_role_docker_pid_mode`"

        ```yaml
        # Type: string
        crafty_role_docker_pid_mode:
        ```

    ??? variable string "`crafty_role_docker_uts`"

        ```yaml
        # Type: string
        crafty_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`crafty_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_keep_volumes:
        ```

    ??? variable list "`crafty_role_docker_mounts`"

        ```yaml
        # Type: list
        crafty_role_docker_mounts:
        ```

    ??? variable dict "`crafty_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        crafty_role_docker_storage_opts:
        ```

    ??? variable list "`crafty_role_docker_tmpfs`"

        ```yaml
        # Type: list
        crafty_role_docker_tmpfs:
        ```

    ??? variable string "`crafty_role_docker_volume_driver`"

        ```yaml
        # Type: string
        crafty_role_docker_volume_driver:
        ```

    ??? variable list "`crafty_role_docker_volumes_from`"

        ```yaml
        # Type: list
        crafty_role_docker_volumes_from:
        ```

    ??? variable bool "`crafty_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_volumes_global:
        ```

    ??? variable string "`crafty_role_docker_working_dir`"

        ```yaml
        # Type: string
        crafty_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`crafty_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_auto_remove:
        ```

    ??? variable bool "`crafty_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_cleanup:
        ```

    ??? variable bool "`crafty_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_force_kill:
        ```

    ??? variable dict "`crafty_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        crafty_role_docker_healthcheck:
        ```

    ??? variable int "`crafty_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        crafty_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`crafty_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_init:
        ```

    ??? variable string "`crafty_role_docker_kill_signal`"

        ```yaml
        # Type: string
        crafty_role_docker_kill_signal:
        ```

    ??? variable string "`crafty_role_docker_log_driver`"

        ```yaml
        # Type: string
        crafty_role_docker_log_driver:
        ```

    ??? variable dict "`crafty_role_docker_log_options`"

        ```yaml
        # Type: dict
        crafty_role_docker_log_options:
        ```

    ??? variable bool "`crafty_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_oom_killer:
        ```

    ??? variable int "`crafty_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        crafty_role_docker_oom_score_adj:
        ```

    ??? variable bool "`crafty_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_output_logs:
        ```

    ??? variable bool "`crafty_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_paused:
        ```

    ??? variable bool "`crafty_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_recreate:
        ```

    ??? variable int "`crafty_role_docker_restart_retries`"

        ```yaml
        # Type: int
        crafty_role_docker_restart_retries:
        ```

    ??? variable string "`crafty_role_docker_stop_signal`"

        ```yaml
        # Type: string
        crafty_role_docker_stop_signal:
        ```

    <h5>Other Options</h5>

    ??? variable list "`crafty_role_docker_capabilities`"

        ```yaml
        # Type: list
        crafty_role_docker_capabilities:
        ```

    ??? variable string "`crafty_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        crafty_role_docker_cgroup_parent:
        ```

    ??? variable list "`crafty_role_docker_commands`"

        ```yaml
        # Type: list
        crafty_role_docker_commands:
        ```

    ??? variable int "`crafty_role_docker_create_timeout`"

        ```yaml
        # Type: int
        crafty_role_docker_create_timeout:
        ```

    ??? variable list "`crafty_role_docker_entrypoint`"

        ```yaml
        # Type: list
        crafty_role_docker_entrypoint:
        ```

    ??? variable string "`crafty_role_docker_env_file`"

        ```yaml
        # Type: string
        crafty_role_docker_env_file:
        ```

    ??? variable bool "`crafty_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_labels_use_common:
        ```

    ??? variable bool "`crafty_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_read_only:
        ```

    ??? variable string "`crafty_role_docker_runtime`"

        ```yaml
        # Type: string
        crafty_role_docker_runtime:
        ```

    ??? variable dict "`crafty_role_docker_sysctls`"

        ```yaml
        # Type: dict
        crafty_role_docker_sysctls:
        ```

    ??? variable list "`crafty_role_docker_ulimits`"

        ```yaml
        # Type: list
        crafty_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`crafty_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        crafty_role_autoheal_enabled: true
        ```

    ??? variable string "`crafty_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        crafty_role_depends_on: ""
        ```

    ??? variable string "`crafty_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        crafty_role_depends_on_delay: "0"
        ```

    ??? variable string "`crafty_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        crafty_role_depends_on_healthchecks:
        ```

    ??? variable bool "`crafty_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        crafty_role_diun_enabled: true
        ```

    ??? variable bool "`crafty_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        crafty_role_dns_enabled: true
        ```

    ??? variable bool "`crafty_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        crafty_role_docker_controller: true
        ```

    ??? variable list "`crafty_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        crafty_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`crafty_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_docker_volumes_download:
        ```

    ??? variable list "`crafty_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        crafty_role_paths_folders_list_custom:
        ```

    ??? variable string "`crafty_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        crafty_role_paths_group:
        ```

    ??? variable string "`crafty_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        crafty_role_paths_owner:
        ```

    ??? variable string "`crafty_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        crafty_role_paths_permissions:
        ```

    ??? variable bool "`crafty_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        crafty_role_paths_recursive:
        ```

    ??? variable list "`crafty_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        crafty_role_themepark_addons:
        ```

    ??? variable string "`crafty_role_themepark_app`"

        ```yaml
        # Type: string
        crafty_role_themepark_app:
        ```

    ??? variable string "`crafty_role_themepark_theme`"

        ```yaml
        # Type: string
        crafty_role_themepark_theme:
        ```

    ??? variable string "`crafty_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        crafty_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`crafty_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        crafty_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`crafty_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`crafty_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`crafty_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        crafty_role_traefik_basicauth_password:
        ```

    ??? variable string "`crafty_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        crafty_role_traefik_basicauth_username:
        ```

    ??? variable bool "`crafty_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        crafty_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`crafty_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        crafty_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`crafty_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        crafty_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`crafty_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        crafty_role_traefik_middleware_http:
        ```

    ??? variable bool "`crafty_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`crafty_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        crafty_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`crafty_role_traefik_priority`"

        ```yaml
        # Type: string
        crafty_role_traefik_priority:
        ```

    ??? variable bool "`crafty_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        crafty_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`crafty_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        crafty_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`crafty_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        crafty_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`crafty_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        crafty_role_web_api_http_port:
        ```

    ??? variable string "`crafty_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        crafty_role_web_api_http_scheme:
        ```

    ??? variable dict "`crafty_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        crafty_role_web_api_http_serverstransport:
        ```

    ??? variable string "`crafty_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        crafty_role_web_api_port:
        ```

    ??? variable string "`crafty_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        crafty_role_web_api_scheme:
        ```

    ??? variable dict "`crafty_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        crafty_role_web_api_serverstransport:
        ```

    ??? variable list "`crafty_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        crafty_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            crafty_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "crafty2.{{ user.domain }}"
              - "crafty.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`crafty_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        crafty_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            crafty_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'crafty2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`crafty_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        crafty_role_web_http_port:
        ```

    ??? variable string "`crafty_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        crafty_role_web_http_scheme:
        ```

    ??? variable dict "`crafty_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        crafty_role_web_http_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
