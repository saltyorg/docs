---
icon: material/docker
hide:
  - tags
tags:
  - dozzle
saltbox_automation:
  app_links:
    - name: Manual
      url: https://dozzle.dev/guide/what-is-dozzle
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/amir20/dozzle/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: Dozzle
    summary: |-
      a small lightweight application with a web based interface to monitor Docker logs. It doesn’t store any log files. It is for live monitoring of your container logs only. Dozzle can only access logs written to stdout or stderr which is the same functionality as the `docker logs` command. See below for more info on that.
    link: https://dozzle.dev/
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Dozzle

## Overview

[Dozzle](https://dozzle.dev/) is a small lightweight application with a web based interface to monitor Docker logs. It doesn’t store any log files. It is for live monitoring of your container logs only. Dozzle can only access logs written to stdout or stderr which is the same functionality as the `docker logs` command. See below for more info on that.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://dozzle.dev/guide/what-is-dozzle){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/amir20/dozzle/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install dozzle
```

## Usage

Visit <https://dozzle.iYOUR_DOMAIN_NAMEi>.

To view log files that are NOT written to stdout or stderr, use the following to setup a basic Alpine Linux container via Docker Compose that just tails a mounted log file (in this case, Cloudplow) which then exposes it to Dozzle. Adjust as needed for your circumstances.

```yaml
services:
  tail-cloudplow: # (1)!
    container_name: tail-cloudplow # (2)!
    image: alpine
    volumes:
      - /opt/cloudplow/cloudplow.log:/opt/cloudplow/cloudplow.log:ro # (3)!
    command:
      - tail
      - -F
      - /opt/cloudplow/cloudplow.log # (4)!
    network_mode: none
    restart: unless-stopped
    user: 1000:1000 # (5)!
```

1. You can pick any name for the container, but it is recommended to pick a memorable name that you will recognize in the Dozzle menu.
2. You can pick any name for the container, but it is recommended to pick a memorable name that you will recognize in the Dozzle menu.
3. The volume mount for the log file. This takes the format of `/host/path/to.log:/container/path/to.log:ro`. The `:ro` suffix is optional but recommended to give this container only read-only access to the log file.
4. The path inside of the container where the log file is accessible. This must be the same in the `volumes` section above and this `command` section. Matching the annotation example, this would be `/container/path/to.log`.
5. Provide your `uid:gid` if they are different. You can check these values by running the `id` command.

???+note
    To get the container running, follow our docs on starting a docker container here; [Your Own Containers](../advanced/your-own-containers.md#docker-compose).

### Adding Additional Hosts

You can add additional hosts to Dozzle using the below inventory variable. This will append the additional host(s) to the default entry. You can review the upstream documentation [here](https://dozzle.dev/guide/remote-hosts) for the proper syntax. The initiai `,` will be added after the default entry, you must comma separate the hosts if you are adding multiple entries such as:

```yaml
dozzle_role_additional_hosts: "tcp://otherserver:2375|otherserver,tcp://thirdserver:2375|thirdserver"
```

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        dozzle_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `dozzle_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `dozzle_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`dozzle_name`"

        ```yaml
        # Type: string
        dozzle_name: dozzle
        ```

=== "Paths"

    ??? variable string "`dozzle_role_paths_folder`"

        ```yaml
        # Type: string
        dozzle_role_paths_folder: "{{ dozzle_name }}"
        ```

    ??? variable string "`dozzle_role_paths_location`"

        ```yaml
        # Type: string
        dozzle_role_paths_location: "{{ server_appdata_path }}/{{ dozzle_role_paths_folder }}"
        ```

=== "Docker Socket Proxy"

    ??? variable dict "`dozzle_docker_socket_proxy_envs`"

        ```yaml
        # Type: dict
        dozzle_docker_socket_proxy_envs:
          ALLOW_LOGS: "1"
          CONTAINERS: "1"
          IMAGES: "1"
          INFO: "1"
        ```

=== "Settings"

    ??? variable string "`dozzle_role_additional_hosts`"

        ```yaml
        # Type: string
        dozzle_role_additional_hosts: ""
        ```

=== "Web"

    ??? variable string "`dozzle_role_web_subdomain`"

        ```yaml
        # Type: string
        dozzle_role_web_subdomain: "{{ dozzle_name }}"
        ```

    ??? variable string "`dozzle_role_web_domain`"

        ```yaml
        # Type: string
        dozzle_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`dozzle_role_web_port`"

        ```yaml
        # Type: string
        dozzle_role_web_port: "8080"
        ```

    ??? variable string "`dozzle_role_web_url`"

        ```yaml
        # Type: string
        dozzle_role_web_url: "{{ lookup('role_web', role='dozzle', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`dozzle_role_dns_record`"

        ```yaml
        # Type: string
        dozzle_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='dozzle') }}"
        ```

    ??? variable string "`dozzle_role_dns_zone`"

        ```yaml
        # Type: string
        dozzle_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='dozzle') }}"
        ```

    ??? variable bool "`dozzle_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`dozzle_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        dozzle_role_traefik_sso_middleware: "{{ traefik_default_sso_middleware }}"
        ```

    ??? variable string "`dozzle_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        dozzle_role_traefik_middleware_default: "{{ traefik_default_middleware
                                                    + (',dropsecurityheaders@file,themepark-' + dozzle_name
                                                       if (lookup('role_var', '_themepark_enabled', role='dozzle') and global_themepark_plugin_enabled)
                                                       else '') }}"
        ```

    ??? variable string "`dozzle_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        dozzle_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`dozzle_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        dozzle_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`dozzle_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        dozzle_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`dozzle_role_traefik_certresolver`"

        ```yaml
        # Type: string
        dozzle_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`dozzle_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_traefik_enabled: true
        ```

    ??? variable bool "`dozzle_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_traefik_api_enabled: false
        ```

    ??? variable string "`dozzle_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        dozzle_role_traefik_api_endpoint: ""
        ```

=== "Theme"

    ??? variable bool "`dozzle_role_themepark_enabled`"

        ```yaml
        # Options can be found at https://github.com/themepark-dev/theme.park
        # Type: bool (true/false)
        dozzle_role_themepark_enabled: false
        ```

    ??? variable string "`dozzle_role_themepark_app`"

        ```yaml
        # Type: string
        dozzle_role_themepark_app: "dozzle"
        ```

    ??? variable string "`dozzle_role_themepark_theme`"

        ```yaml
        # Type: string
        dozzle_role_themepark_theme: "{{ global_themepark_theme }}"
        ```

    ??? variable string "`dozzle_role_themepark_domain`"

        ```yaml
        # Type: string
        dozzle_role_themepark_domain: "{{ global_themepark_domain }}"
        ```

    ??? variable list "`dozzle_role_themepark_addons`"

        ```yaml
        # Type: list
        dozzle_role_themepark_addons: []
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`dozzle_role_docker_container`"

        ```yaml
        # Type: string
        dozzle_role_docker_container: "{{ dozzle_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`dozzle_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_image_pull: true
        ```

    ??? variable string "`dozzle_role_docker_image_repo`"

        ```yaml
        # Type: string
        dozzle_role_docker_image_repo: "amir20/dozzle"
        ```

    ??? variable string "`dozzle_role_docker_image_tag`"

        ```yaml
        # Type: string
        dozzle_role_docker_image_tag: "latest"
        ```

    ??? variable string "`dozzle_role_docker_image`"

        ```yaml
        # Type: string
        dozzle_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='dozzle') }}:{{ lookup('role_var', '_docker_image_tag', role='dozzle') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`dozzle_role_docker_envs_default`"

        ```yaml
        # Type: dict
        dozzle_role_docker_envs_default:
          DOZZLE_AUTH_PROVIDER: "{{ 'forward-proxy' if (lookup('role_var', '_traefik_sso_middleware', role='dozzle') | length > 0) else omit }}"
          DOZZLE_REMOTE_HOST: "{{ 'tcp://' + dozzle_name + '-docker-socket-proxy:2375|' + traefik_host + ',' + lookup('role_var', '_additional_hosts', role='dozzle')
                               if (lookup('role_var', '_additional_hosts', role='dozzle') | length > 0)
                               else 'tcp://' + dozzle_name + '-docker-socket-proxy:2375|' + traefik_host }}"
          DOZZLE_AUTH_HEADER_USER: "{{ 'X-authentik-username' if 'authentik' in lookup('role_var', '_traefik_sso_middleware', role='dozzle') else omit }}"
          DOZZLE_AUTH_HEADER_EMAIL: "{{ 'X-authentik-email' if 'authentik' in lookup('role_var', '_traefik_sso_middleware', role='dozzle') else omit }}"
          DOZZLE_AUTH_HEADER_NAME: "{{ 'X-authentik-name' if 'authentik' in lookup('role_var', '_traefik_sso_middleware', role='dozzle') else omit }}"
        ```

    ??? variable dict "`dozzle_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        dozzle_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`dozzle_role_docker_volumes_default`"

        ```yaml
        # Type: list
        dozzle_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='dozzle') }}:/data"
        ```

    ??? variable list "`dozzle_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        dozzle_role_docker_volumes_custom: []
        ```

    <h5>Labels</h5>

    ??? variable dict "`dozzle_role_docker_labels_default`"

        ```yaml
        # Type: dict
        dozzle_role_docker_labels_default: {}
        ```

    ??? variable dict "`dozzle_role_docker_labels_custom`"

        ```yaml
        # Type: dict
        dozzle_role_docker_labels_custom: {}
        ```

    <h5>Hostname</h5>

    ??? variable string "`dozzle_role_docker_hostname`"

        ```yaml
        # Type: string
        dozzle_role_docker_hostname: "{{ dozzle_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`dozzle_role_docker_networks_alias`"

        ```yaml
        # Type: string
        dozzle_role_docker_networks_alias: "{{ dozzle_name }}"
        ```

    ??? variable list "`dozzle_role_docker_networks_default`"

        ```yaml
        # Type: list
        dozzle_role_docker_networks_default: []
        ```

    ??? variable list "`dozzle_role_docker_networks_custom`"

        ```yaml
        # Type: list
        dozzle_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`dozzle_role_docker_restart_policy`"

        ```yaml
        # Type: string
        dozzle_role_docker_restart_policy: unless-stopped
        ```

    <h5>Dependencies</h5>

    ??? variable string "`dozzle_role_depends_on`"

        ```yaml
        # Type: string
        dozzle_role_depends_on: "{{ dozzle_name }}-docker-socket-proxy"
        ```

    ??? variable string "`dozzle_role_depends_on_delay`"

        ```yaml
        # Type: string (quoted number)
        dozzle_role_depends_on_delay: "0"
        ```

    ??? variable string "`dozzle_role_depends_on_healthchecks`"

        ```yaml
        # Type: string ("true"/"false")
        dozzle_role_depends_on_healthchecks: "false"
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`dozzle_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        dozzle_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`dozzle_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        dozzle_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`dozzle_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        dozzle_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`dozzle_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        dozzle_role_docker_blkio_weight:
        ```

    ??? variable int "`dozzle_role_docker_cpu_period`"

        ```yaml
        # Type: int
        dozzle_role_docker_cpu_period:
        ```

    ??? variable int "`dozzle_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        dozzle_role_docker_cpu_quota:
        ```

    ??? variable int "`dozzle_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        dozzle_role_docker_cpu_shares:
        ```

    ??? variable string "`dozzle_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        dozzle_role_docker_cpus:
        ```

    ??? variable string "`dozzle_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        dozzle_role_docker_cpuset_cpus:
        ```

    ??? variable string "`dozzle_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        dozzle_role_docker_cpuset_mems:
        ```

    ??? variable string "`dozzle_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        dozzle_role_docker_kernel_memory:
        ```

    ??? variable string "`dozzle_role_docker_memory`"

        ```yaml
        # Type: string
        dozzle_role_docker_memory:
        ```

    ??? variable string "`dozzle_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        dozzle_role_docker_memory_reservation:
        ```

    ??? variable string "`dozzle_role_docker_memory_swap`"

        ```yaml
        # Type: string
        dozzle_role_docker_memory_swap:
        ```

    ??? variable int "`dozzle_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        dozzle_role_docker_memory_swappiness:
        ```

    ??? variable string "`dozzle_role_docker_shm_size`"

        ```yaml
        # Type: string
        dozzle_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`dozzle_role_docker_cap_drop`"

        ```yaml
        # Type: list
        dozzle_role_docker_cap_drop:
        ```

    ??? variable string "`dozzle_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        dozzle_role_docker_cgroupns_mode:
        ```

    ??? variable list "`dozzle_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        dozzle_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`dozzle_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        dozzle_role_docker_device_read_bps:
        ```

    ??? variable list "`dozzle_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        dozzle_role_docker_device_read_iops:
        ```

    ??? variable list "`dozzle_role_docker_device_requests`"

        ```yaml
        # Type: list
        dozzle_role_docker_device_requests:
        ```

    ??? variable list "`dozzle_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        dozzle_role_docker_device_write_bps:
        ```

    ??? variable list "`dozzle_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        dozzle_role_docker_device_write_iops:
        ```

    ??? variable list "`dozzle_role_docker_devices`"

        ```yaml
        # Type: list
        dozzle_role_docker_devices:
        ```

    ??? variable list "`dozzle_role_docker_groups`"

        ```yaml
        # Type: list
        dozzle_role_docker_groups:
        ```

    ??? variable bool "`dozzle_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_privileged:
        ```

    ??? variable list "`dozzle_role_docker_security_opts`"

        ```yaml
        # Type: list
        dozzle_role_docker_security_opts:
        ```

    ??? variable string "`dozzle_role_docker_user`"

        ```yaml
        # Type: string
        dozzle_role_docker_user:
        ```

    ??? variable string "`dozzle_role_docker_userns_mode`"

        ```yaml
        # Type: string
        dozzle_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`dozzle_role_docker_dns_opts`"

        ```yaml
        # Type: list
        dozzle_role_docker_dns_opts:
        ```

    ??? variable list "`dozzle_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        dozzle_role_docker_dns_search_domains:
        ```

    ??? variable list "`dozzle_role_docker_dns_servers`"

        ```yaml
        # Type: list
        dozzle_role_docker_dns_servers:
        ```

    ??? variable string "`dozzle_role_docker_domainname`"

        ```yaml
        # Type: string
        dozzle_role_docker_domainname:
        ```

    ??? variable list "`dozzle_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        dozzle_role_docker_exposed_ports:
        ```

    ??? variable dict "`dozzle_role_docker_hosts`"

        ```yaml
        # Type: dict
        dozzle_role_docker_hosts:
        ```

    ??? variable bool "`dozzle_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_hosts_use_common:
        ```

    ??? variable string "`dozzle_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        dozzle_role_docker_ipc_mode:
        ```

    ??? variable list "`dozzle_role_docker_links`"

        ```yaml
        # Type: list
        dozzle_role_docker_links:
        ```

    ??? variable string "`dozzle_role_docker_network_mode`"

        ```yaml
        # Type: string
        dozzle_role_docker_network_mode:
        ```

    ??? variable string "`dozzle_role_docker_pid_mode`"

        ```yaml
        # Type: string
        dozzle_role_docker_pid_mode:
        ```

    ??? variable list "`dozzle_role_docker_ports`"

        ```yaml
        # Type: list
        dozzle_role_docker_ports:
        ```

    ??? variable string "`dozzle_role_docker_uts`"

        ```yaml
        # Type: string
        dozzle_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`dozzle_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_keep_volumes:
        ```

    ??? variable list "`dozzle_role_docker_mounts`"

        ```yaml
        # Type: list
        dozzle_role_docker_mounts:
        ```

    ??? variable dict "`dozzle_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        dozzle_role_docker_storage_opts:
        ```

    ??? variable list "`dozzle_role_docker_tmpfs`"

        ```yaml
        # Type: list
        dozzle_role_docker_tmpfs:
        ```

    ??? variable string "`dozzle_role_docker_volume_driver`"

        ```yaml
        # Type: string
        dozzle_role_docker_volume_driver:
        ```

    ??? variable list "`dozzle_role_docker_volumes_from`"

        ```yaml
        # Type: list
        dozzle_role_docker_volumes_from:
        ```

    ??? variable bool "`dozzle_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_volumes_global:
        ```

    ??? variable string "`dozzle_role_docker_working_dir`"

        ```yaml
        # Type: string
        dozzle_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`dozzle_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_auto_remove:
        ```

    ??? variable bool "`dozzle_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_cleanup:
        ```

    ??? variable bool "`dozzle_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_force_kill:
        ```

    ??? variable dict "`dozzle_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        dozzle_role_docker_healthcheck:
        ```

    ??? variable int "`dozzle_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        dozzle_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`dozzle_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_init:
        ```

    ??? variable string "`dozzle_role_docker_kill_signal`"

        ```yaml
        # Type: string
        dozzle_role_docker_kill_signal:
        ```

    ??? variable string "`dozzle_role_docker_log_driver`"

        ```yaml
        # Type: string
        dozzle_role_docker_log_driver:
        ```

    ??? variable dict "`dozzle_role_docker_log_options`"

        ```yaml
        # Type: dict
        dozzle_role_docker_log_options:
        ```

    ??? variable bool "`dozzle_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_oom_killer:
        ```

    ??? variable int "`dozzle_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        dozzle_role_docker_oom_score_adj:
        ```

    ??? variable bool "`dozzle_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_output_logs:
        ```

    ??? variable bool "`dozzle_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_paused:
        ```

    ??? variable bool "`dozzle_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_recreate:
        ```

    ??? variable int "`dozzle_role_docker_restart_retries`"

        ```yaml
        # Type: int
        dozzle_role_docker_restart_retries:
        ```

    ??? variable string "`dozzle_role_docker_stop_signal`"

        ```yaml
        # Type: string
        dozzle_role_docker_stop_signal:
        ```

    ??? variable int "`dozzle_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        dozzle_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`dozzle_role_docker_capabilities`"

        ```yaml
        # Type: list
        dozzle_role_docker_capabilities:
        ```

    ??? variable string "`dozzle_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        dozzle_role_docker_cgroup_parent:
        ```

    ??? variable list "`dozzle_role_docker_commands`"

        ```yaml
        # Type: list
        dozzle_role_docker_commands:
        ```

    ??? variable int "`dozzle_role_docker_create_timeout`"

        ```yaml
        # Type: int
        dozzle_role_docker_create_timeout:
        ```

    ??? variable list "`dozzle_role_docker_entrypoint`"

        ```yaml
        # Type: list
        dozzle_role_docker_entrypoint:
        ```

    ??? variable string "`dozzle_role_docker_env_file`"

        ```yaml
        # Type: string
        dozzle_role_docker_env_file:
        ```

    ??? variable bool "`dozzle_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_labels_use_common:
        ```

    ??? variable bool "`dozzle_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_read_only:
        ```

    ??? variable string "`dozzle_role_docker_runtime`"

        ```yaml
        # Type: string
        dozzle_role_docker_runtime:
        ```

    ??? variable dict "`dozzle_role_docker_sysctls`"

        ```yaml
        # Type: dict
        dozzle_role_docker_sysctls:
        ```

    ??? variable list "`dozzle_role_docker_ulimits`"

        ```yaml
        # Type: list
        dozzle_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`dozzle_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        dozzle_role_autoheal_enabled: true
        ```

    ??? variable bool "`dozzle_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        dozzle_role_diun_enabled: true
        ```

    ??? variable bool "`dozzle_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        dozzle_role_dns_enabled: true
        ```

    ??? variable bool "`dozzle_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        dozzle_role_docker_controller: true
        ```

    ??? variable list "`dozzle_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        dozzle_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`dozzle_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_docker_volumes_download:
        ```

    ??? variable list "`dozzle_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        dozzle_role_paths_folders_list_custom:
        ```

    ??? variable string "`dozzle_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        dozzle_role_paths_group:
        ```

    ??? variable string "`dozzle_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        dozzle_role_paths_owner:
        ```

    ??? variable string "`dozzle_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        dozzle_role_paths_permissions:
        ```

    ??? variable bool "`dozzle_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        dozzle_role_paths_recursive:
        ```

    ??? variable string "`dozzle_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        dozzle_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`dozzle_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        dozzle_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`dozzle_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`dozzle_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`dozzle_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        dozzle_role_traefik_basicauth_password:
        ```

    ??? variable string "`dozzle_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        dozzle_role_traefik_basicauth_username:
        ```

    ??? variable bool "`dozzle_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        dozzle_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`dozzle_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        dozzle_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`dozzle_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        dozzle_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`dozzle_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        dozzle_role_traefik_middleware_http:
        ```

    ??? variable bool "`dozzle_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`dozzle_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        dozzle_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`dozzle_role_traefik_priority`"

        ```yaml
        # Type: string
        dozzle_role_traefik_priority:
        ```

    ??? variable bool "`dozzle_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        dozzle_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`dozzle_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        dozzle_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`dozzle_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        dozzle_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`dozzle_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        dozzle_role_web_api_http_port:
        ```

    ??? variable string "`dozzle_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        dozzle_role_web_api_http_scheme:
        ```

    ??? variable dict "`dozzle_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        dozzle_role_web_api_http_serverstransport:
        ```

    ??? variable string "`dozzle_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        dozzle_role_web_api_port:
        ```

    ??? variable string "`dozzle_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        dozzle_role_web_api_scheme:
        ```

    ??? variable dict "`dozzle_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        dozzle_role_web_api_serverstransport:
        ```

    ??? variable list "`dozzle_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        dozzle_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            dozzle_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "dozzle2.{{ user.domain }}"
              - "dozzle.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`dozzle_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        dozzle_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            dozzle_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'dozzle2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`dozzle_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        dozzle_role_web_http_port:
        ```

    ??? variable string "`dozzle_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        dozzle_role_web_http_scheme:
        ```

    ??? variable dict "`dozzle_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        dozzle_role_web_http_serverstransport:
        ```

    ??? variable string "`dozzle_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        dozzle_role_web_scheme:
        ```

    ??? variable dict "`dozzle_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        dozzle_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
