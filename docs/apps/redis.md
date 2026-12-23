---
icon: material/docker
hide:
  - tags
tags:
  - redis
  - database
  - cache
  - key-value
saltbox_automation:
  app_links:
    - name: Manual
      url: https://redis.io/docs
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/_/redis/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: Redis
    summary: |-
      an open-source, in-memory data structure store used as a database, cache, message broker, and streaming engine. It supports various data structures such as strings, hashes, lists, sets, and sorted sets, making it extremely versatile and fast.
    link: https://redis.io/open-source
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Redis

## Overview

[Redis](https://redis.io/open-source) is an open-source, in-memory data structure store used as a database, cache, message broker, and streaming engine. It supports various data structures such as strings, hashes, lists, sets, and sorted sets, making it extremely versatile and fast.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://redis.io/docs){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/_/redis/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install redis
```

## Usage

Redis is deployed using the official Alpine image with data persisting to `/opt/redis/`. Connect from other containers using `redis://redis:6379`.

For custom configuration, create `redis.conf` in `/opt/redis/` and configure custom volumes in your inventory. Note: No authentication is configured by default.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults<label class="sb-toggle--override-scope md-annotation__index" title="Supports multiple instances! Click to toggle override scope"><input type="checkbox" name="scope" hidden/></label>

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  **This role supports multiple instances via `redis_instances`.**

    !!! example "Example override"

        === "Role-scoped"

            ```yaml
            redis_role_web_subdomain: "custom"
            ```

            :material-arrow-right-bottom-bold: Applies to all instances of redis

        === "Instance-scoped"

            ```yaml
            redis2_web_subdomain: "custom2"
            ```

            :material-arrow-right-bottom-bold: Applies to the instance named redis2

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `redis_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `redis_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable list "`redis_instances`"

        ```yaml
        # Type: list
        redis_instances: ["redis"]
        ```

        !!! example "Example Override"

            ```yaml
            # Type: list
            redis_instances: ["redis", "redis2"]
            ```

=== "Paths"

    ??? variable string "`redis_role_paths_folder`{ .sb-show-on-unchecked }`redis_role_paths_folder`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Applies to every instance. To move one instance, set its paths_location.
        # Type: string
        redis_role_paths_folder: "{{ redis_name }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Applies to every instance. To move one instance, set its paths_location.
        # Type: string
        redis_role_paths_folder: "{{ redis_name }}"
        ```

    ??? variable string "`redis_role_paths_location`{ .sb-show-on-unchecked }`redis2_paths_location`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_paths_location: "{{ server_appdata_path }}/{{ redis_role_paths_folder }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_paths_location: "{{ server_appdata_path }}/{{ redis_role_paths_folder }}"
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`redis_role_docker_container`{ .sb-show-on-unchecked }`redis2_docker_container`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_container: "{{ redis_name }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_container: "{{ redis_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`redis_role_docker_image_pull`{ .sb-show-on-unchecked }`redis2_docker_image_pull`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_image_pull: true
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_image_pull: true
        ```

    ??? variable string "`redis_role_docker_image_tag`{ .sb-show-on-unchecked }`redis2_docker_image_tag`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_image_tag: "alpine"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_image_tag: "alpine"
        ```

    ??? variable string "`redis_role_docker_image_repo`{ .sb-show-on-unchecked }`redis2_docker_image_repo`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_image_repo: "redis"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_image_repo: "redis"
        ```

    ??? variable string "`redis_role_docker_image`{ .sb-show-on-unchecked }`redis2_docker_image`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='redis') }}:{{ lookup('role_var', '_docker_image_tag', role='redis') }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='redis') }}:{{ lookup('role_var', '_docker_image_tag', role='redis') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`redis_role_docker_envs_default`{ .sb-show-on-unchecked }`redis2_docker_envs_default`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_envs_default:
          TZ: "{{ tz }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_envs_default:
          TZ: "{{ tz }}"
        ```

    ??? variable dict "`redis_role_docker_envs_custom`{ .sb-show-on-unchecked }`redis2_docker_envs_custom`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_envs_custom: {}
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`redis_role_docker_volumes_default`{ .sb-show-on-unchecked }`redis2_docker_volumes_default`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='redis') }}:/data"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='redis') }}:/data"
        ```

    ??? variable list "`redis_role_docker_volumes_custom`{ .sb-show-on-unchecked }`redis2_docker_volumes_custom`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_volumes_custom: []
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`redis_role_docker_hostname`{ .sb-show-on-unchecked }`redis2_docker_hostname`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_hostname: "{{ redis_name }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_hostname: "{{ redis_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`redis_role_docker_networks_alias`{ .sb-show-on-unchecked }`redis2_docker_networks_alias`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_networks_alias: "{{ redis_name }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_networks_alias: "{{ redis_name }}"
        ```

    ??? variable list "`redis_role_docker_networks_default`{ .sb-show-on-unchecked }`redis2_docker_networks_default`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_networks_default: []
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_networks_default: []
        ```

    ??? variable list "`redis_role_docker_networks_custom`{ .sb-show-on-unchecked }`redis2_docker_networks_custom`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_networks_custom: []
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`redis_role_docker_restart_policy`{ .sb-show-on-unchecked }`redis2_docker_restart_policy`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_restart_policy: unless-stopped
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_restart_policy: unless-stopped
        ```

    <h5>User</h5>

    ??? variable string "`redis_role_docker_user`{ .sb-show-on-unchecked }`redis2_docker_user`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_user: "{{ uid }}:{{ gid }}"
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_user: "{{ uid }}:{{ gid }}"
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`redis_role_docker_gpu_enabled`{ .sb-show-on-unchecked }`redis2_docker_gpu_enabled`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        redis_role_docker_gpu_enabled: false
        ```

        ```yaml { .sb-show-on-checked }
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        redis2_docker_gpu_enabled: false
        ```

    ??? variable bool "`redis_role_docker_nvidia_disabled`{ .sb-show-on-unchecked }`redis2_docker_nvidia_disabled`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        redis_role_docker_nvidia_disabled: false
        ```

        ```yaml { .sb-show-on-checked }
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        redis2_docker_nvidia_disabled: false
        ```

    ??? variable bool "`redis_role_docker_dev_dri_disabled`{ .sb-show-on-unchecked }`redis2_docker_dev_dri_disabled`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        redis_role_docker_dev_dri_disabled: false
        ```

        ```yaml { .sb-show-on-checked }
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        redis2_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`redis_role_docker_blkio_weight`{ .sb-show-on-unchecked }`redis2_docker_blkio_weight`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_blkio_weight:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_blkio_weight:
        ```

    ??? variable int "`redis_role_docker_cpu_period`{ .sb-show-on-unchecked }`redis2_docker_cpu_period`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_cpu_period:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_cpu_period:
        ```

    ??? variable int "`redis_role_docker_cpu_quota`{ .sb-show-on-unchecked }`redis2_docker_cpu_quota`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_cpu_quota:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_cpu_quota:
        ```

    ??? variable int "`redis_role_docker_cpu_shares`{ .sb-show-on-unchecked }`redis2_docker_cpu_shares`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_cpu_shares:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_cpu_shares:
        ```

    ??? variable string "`redis_role_docker_cpus`{ .sb-show-on-unchecked }`redis2_docker_cpus`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        redis_role_docker_cpus:
        ```

        ```yaml { .sb-show-on-checked }
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        redis2_docker_cpus:
        ```

    ??? variable string "`redis_role_docker_cpuset_cpus`{ .sb-show-on-unchecked }`redis2_docker_cpuset_cpus`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_cpuset_cpus:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_cpuset_cpus:
        ```

    ??? variable string "`redis_role_docker_cpuset_mems`{ .sb-show-on-unchecked }`redis2_docker_cpuset_mems`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_cpuset_mems:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_cpuset_mems:
        ```

    ??? variable string "`redis_role_docker_kernel_memory`{ .sb-show-on-unchecked }`redis2_docker_kernel_memory`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_kernel_memory:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_kernel_memory:
        ```

    ??? variable string "`redis_role_docker_memory`{ .sb-show-on-unchecked }`redis2_docker_memory`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_memory:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_memory:
        ```

    ??? variable string "`redis_role_docker_memory_reservation`{ .sb-show-on-unchecked }`redis2_docker_memory_reservation`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_memory_reservation:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_memory_reservation:
        ```

    ??? variable string "`redis_role_docker_memory_swap`{ .sb-show-on-unchecked }`redis2_docker_memory_swap`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_memory_swap:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_memory_swap:
        ```

    ??? variable int "`redis_role_docker_memory_swappiness`{ .sb-show-on-unchecked }`redis2_docker_memory_swappiness`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_memory_swappiness:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_memory_swappiness:
        ```

    ??? variable string "`redis_role_docker_shm_size`{ .sb-show-on-unchecked }`redis2_docker_shm_size`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_shm_size:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`redis_role_docker_cap_drop`{ .sb-show-on-unchecked }`redis2_docker_cap_drop`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_cap_drop:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_cap_drop:
        ```

    ??? variable string "`redis_role_docker_cgroupns_mode`{ .sb-show-on-unchecked }`redis2_docker_cgroupns_mode`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_cgroupns_mode:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_cgroupns_mode:
        ```

    ??? variable list "`redis_role_docker_device_cgroup_rules`{ .sb-show-on-unchecked }`redis2_docker_device_cgroup_rules`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_device_cgroup_rules:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_device_cgroup_rules:
        ```

    ??? variable list "`redis_role_docker_device_read_bps`{ .sb-show-on-unchecked }`redis2_docker_device_read_bps`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_device_read_bps:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_device_read_bps:
        ```

    ??? variable list "`redis_role_docker_device_read_iops`{ .sb-show-on-unchecked }`redis2_docker_device_read_iops`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_device_read_iops:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_device_read_iops:
        ```

    ??? variable list "`redis_role_docker_device_requests`{ .sb-show-on-unchecked }`redis2_docker_device_requests`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_device_requests:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_device_requests:
        ```

    ??? variable list "`redis_role_docker_device_write_bps`{ .sb-show-on-unchecked }`redis2_docker_device_write_bps`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_device_write_bps:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_device_write_bps:
        ```

    ??? variable list "`redis_role_docker_device_write_iops`{ .sb-show-on-unchecked }`redis2_docker_device_write_iops`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_device_write_iops:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_device_write_iops:
        ```

    ??? variable list "`redis_role_docker_devices`{ .sb-show-on-unchecked }`redis2_docker_devices`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_devices:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_devices:
        ```

    ??? variable list "`redis_role_docker_groups`{ .sb-show-on-unchecked }`redis2_docker_groups`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_groups:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_groups:
        ```

    ??? variable bool "`redis_role_docker_privileged`{ .sb-show-on-unchecked }`redis2_docker_privileged`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_privileged:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_privileged:
        ```

    ??? variable list "`redis_role_docker_security_opts`{ .sb-show-on-unchecked }`redis2_docker_security_opts`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_security_opts:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_security_opts:
        ```

    ??? variable string "`redis_role_docker_userns_mode`{ .sb-show-on-unchecked }`redis2_docker_userns_mode`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_userns_mode:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`redis_role_docker_dns_opts`{ .sb-show-on-unchecked }`redis2_docker_dns_opts`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_dns_opts:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_dns_opts:
        ```

    ??? variable list "`redis_role_docker_dns_search_domains`{ .sb-show-on-unchecked }`redis2_docker_dns_search_domains`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_dns_search_domains:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_dns_search_domains:
        ```

    ??? variable list "`redis_role_docker_dns_servers`{ .sb-show-on-unchecked }`redis2_docker_dns_servers`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_dns_servers:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_dns_servers:
        ```

    ??? variable string "`redis_role_docker_domainname`{ .sb-show-on-unchecked }`redis2_docker_domainname`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_domainname:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_domainname:
        ```

    ??? variable list "`redis_role_docker_exposed_ports`{ .sb-show-on-unchecked }`redis2_docker_exposed_ports`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_exposed_ports:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_exposed_ports:
        ```

    ??? variable dict "`redis_role_docker_hosts`{ .sb-show-on-unchecked }`redis2_docker_hosts`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_hosts:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_hosts:
        ```

    ??? variable bool "`redis_role_docker_hosts_use_common`{ .sb-show-on-unchecked }`redis2_docker_hosts_use_common`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_hosts_use_common:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_hosts_use_common:
        ```

    ??? variable string "`redis_role_docker_ipc_mode`{ .sb-show-on-unchecked }`redis2_docker_ipc_mode`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_ipc_mode:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_ipc_mode:
        ```

    ??? variable list "`redis_role_docker_links`{ .sb-show-on-unchecked }`redis2_docker_links`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_links:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_links:
        ```

    ??? variable string "`redis_role_docker_network_mode`{ .sb-show-on-unchecked }`redis2_docker_network_mode`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_network_mode:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_network_mode:
        ```

    ??? variable string "`redis_role_docker_pid_mode`{ .sb-show-on-unchecked }`redis2_docker_pid_mode`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_pid_mode:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_pid_mode:
        ```

    ??? variable list "`redis_role_docker_ports`{ .sb-show-on-unchecked }`redis2_docker_ports`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_ports:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_ports:
        ```

    ??? variable string "`redis_role_docker_uts`{ .sb-show-on-unchecked }`redis2_docker_uts`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_uts:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`redis_role_docker_keep_volumes`{ .sb-show-on-unchecked }`redis2_docker_keep_volumes`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_keep_volumes:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_keep_volumes:
        ```

    ??? variable list "`redis_role_docker_mounts`{ .sb-show-on-unchecked }`redis2_docker_mounts`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_mounts:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_mounts:
        ```

    ??? variable dict "`redis_role_docker_storage_opts`{ .sb-show-on-unchecked }`redis2_docker_storage_opts`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_storage_opts:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_storage_opts:
        ```

    ??? variable list "`redis_role_docker_tmpfs`{ .sb-show-on-unchecked }`redis2_docker_tmpfs`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_tmpfs:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_tmpfs:
        ```

    ??? variable string "`redis_role_docker_volume_driver`{ .sb-show-on-unchecked }`redis2_docker_volume_driver`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_volume_driver:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_volume_driver:
        ```

    ??? variable list "`redis_role_docker_volumes_from`{ .sb-show-on-unchecked }`redis2_docker_volumes_from`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_volumes_from:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_volumes_from:
        ```

    ??? variable bool "`redis_role_docker_volumes_global`{ .sb-show-on-unchecked }`redis2_docker_volumes_global`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_volumes_global:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_volumes_global:
        ```

    ??? variable string "`redis_role_docker_working_dir`{ .sb-show-on-unchecked }`redis2_docker_working_dir`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_working_dir:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`redis_role_docker_auto_remove`{ .sb-show-on-unchecked }`redis2_docker_auto_remove`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_auto_remove:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_auto_remove:
        ```

    ??? variable bool "`redis_role_docker_cleanup`{ .sb-show-on-unchecked }`redis2_docker_cleanup`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_cleanup:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_cleanup:
        ```

    ??? variable bool "`redis_role_docker_force_kill`{ .sb-show-on-unchecked }`redis2_docker_force_kill`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_force_kill:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_force_kill:
        ```

    ??? variable dict "`redis_role_docker_healthcheck`{ .sb-show-on-unchecked }`redis2_docker_healthcheck`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_healthcheck:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_healthcheck:
        ```

    ??? variable int "`redis_role_docker_healthy_wait_timeout`{ .sb-show-on-unchecked }`redis2_docker_healthy_wait_timeout`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Healthy-state wait timeout in seconds
        # Type: int
        redis_role_docker_healthy_wait_timeout:
        ```

        ```yaml { .sb-show-on-checked }
        # Healthy-state wait timeout in seconds
        # Type: int
        redis2_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`redis_role_docker_init`{ .sb-show-on-unchecked }`redis2_docker_init`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_init:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_init:
        ```

    ??? variable string "`redis_role_docker_kill_signal`{ .sb-show-on-unchecked }`redis2_docker_kill_signal`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_kill_signal:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_kill_signal:
        ```

    ??? variable string "`redis_role_docker_log_driver`{ .sb-show-on-unchecked }`redis2_docker_log_driver`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_log_driver:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_log_driver:
        ```

    ??? variable dict "`redis_role_docker_log_options`{ .sb-show-on-unchecked }`redis2_docker_log_options`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_log_options:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_log_options:
        ```

    ??? variable bool "`redis_role_docker_oom_killer`{ .sb-show-on-unchecked }`redis2_docker_oom_killer`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_oom_killer:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_oom_killer:
        ```

    ??? variable int "`redis_role_docker_oom_score_adj`{ .sb-show-on-unchecked }`redis2_docker_oom_score_adj`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_oom_score_adj:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_oom_score_adj:
        ```

    ??? variable bool "`redis_role_docker_output_logs`{ .sb-show-on-unchecked }`redis2_docker_output_logs`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_output_logs:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_output_logs:
        ```

    ??? variable bool "`redis_role_docker_paused`{ .sb-show-on-unchecked }`redis2_docker_paused`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_paused:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_paused:
        ```

    ??? variable bool "`redis_role_docker_recreate`{ .sb-show-on-unchecked }`redis2_docker_recreate`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_recreate:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_recreate:
        ```

    ??? variable int "`redis_role_docker_restart_retries`{ .sb-show-on-unchecked }`redis2_docker_restart_retries`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_restart_retries:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_restart_retries:
        ```

    ??? variable string "`redis_role_docker_stop_signal`{ .sb-show-on-unchecked }`redis2_docker_stop_signal`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_stop_signal:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_stop_signal:
        ```

    ??? variable int "`redis_role_docker_stop_timeout`{ .sb-show-on-unchecked }`redis2_docker_stop_timeout`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_stop_timeout:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`redis_role_docker_capabilities`{ .sb-show-on-unchecked }`redis2_docker_capabilities`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_capabilities:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_capabilities:
        ```

    ??? variable string "`redis_role_docker_cgroup_parent`{ .sb-show-on-unchecked }`redis2_docker_cgroup_parent`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_cgroup_parent:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_cgroup_parent:
        ```

    ??? variable list "`redis_role_docker_commands`{ .sb-show-on-unchecked }`redis2_docker_commands`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_commands:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_commands:
        ```

    ??? variable int "`redis_role_docker_create_timeout`{ .sb-show-on-unchecked }`redis2_docker_create_timeout`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: int
        redis_role_docker_create_timeout:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: int
        redis2_docker_create_timeout:
        ```

    ??? variable list "`redis_role_docker_entrypoint`{ .sb-show-on-unchecked }`redis2_docker_entrypoint`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_entrypoint:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_entrypoint:
        ```

    ??? variable string "`redis_role_docker_env_file`{ .sb-show-on-unchecked }`redis2_docker_env_file`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_env_file:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_env_file:
        ```

    ??? variable dict "`redis_role_docker_labels`{ .sb-show-on-unchecked }`redis2_docker_labels`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_labels:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_labels:
        ```

    ??? variable bool "`redis_role_docker_labels_use_common`{ .sb-show-on-unchecked }`redis2_docker_labels_use_common`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_labels_use_common:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_labels_use_common:
        ```

    ??? variable bool "`redis_role_docker_read_only`{ .sb-show-on-unchecked }`redis2_docker_read_only`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_read_only:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_read_only:
        ```

    ??? variable string "`redis_role_docker_runtime`{ .sb-show-on-unchecked }`redis2_docker_runtime`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: string
        redis_role_docker_runtime:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: string
        redis2_docker_runtime:
        ```

    ??? variable dict "`redis_role_docker_sysctls`{ .sb-show-on-unchecked }`redis2_docker_sysctls`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: dict
        redis_role_docker_sysctls:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: dict
        redis2_docker_sysctls:
        ```

    ??? variable list "`redis_role_docker_ulimits`{ .sb-show-on-unchecked }`redis2_docker_ulimits`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_ulimits:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`redis_role_autoheal_enabled`{ .sb-show-on-unchecked }`redis2_autoheal_enabled`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Enable or disable Autoheal monitoring for containers created when deploying
        # Type: bool (true/false)
        redis_role_autoheal_enabled: true
        ```

        ```yaml { .sb-show-on-checked }
        # Enable or disable Autoheal monitoring for containers created when deploying
        # Type: bool (true/false)
        redis2_autoheal_enabled: true
        ```

    ??? variable string "`redis_role_depends_on`{ .sb-show-on-unchecked }`redis2_depends_on`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # List of container dependencies that must be running before containers start
        # Type: string
        redis_role_depends_on: ""
        ```

        ```yaml { .sb-show-on-checked }
        # List of container dependencies that must be running before containers start
        # Type: string
        redis2_depends_on: ""
        ```

    ??? variable string "`redis_role_depends_on_delay`{ .sb-show-on-unchecked }`redis2_depends_on_delay`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Delay in seconds before starting containers after dependencies are ready
        # Type: string (quoted number)
        redis_role_depends_on_delay: "0"
        ```

        ```yaml { .sb-show-on-checked }
        # Delay in seconds before starting containers after dependencies are ready
        # Type: string (quoted number)
        redis2_depends_on_delay: "0"
        ```

    ??? variable string "`redis_role_depends_on_healthchecks`{ .sb-show-on-unchecked }`redis2_depends_on_healthchecks`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        redis_role_depends_on_healthchecks:
        ```

        ```yaml { .sb-show-on-checked }
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        redis2_depends_on_healthchecks:
        ```

    ??? variable bool "`redis_role_diun_enabled`{ .sb-show-on-unchecked }`redis2_diun_enabled`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Enable or disable Diun update notifications for containers created when deploying
        # Type: bool (true/false)
        redis_role_diun_enabled: true
        ```

        ```yaml { .sb-show-on-checked }
        # Enable or disable Diun update notifications for containers created when deploying
        # Type: bool (true/false)
        redis2_diun_enabled: true
        ```

    ??? variable bool "`redis_role_docker_controller`{ .sb-show-on-unchecked }`redis2_docker_controller`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Enable or disable Saltbox Docker Controller management for containers
        # Type: bool (true/false)
        redis_role_docker_controller: true
        ```

        ```yaml { .sb-show-on-checked }
        # Enable or disable Saltbox Docker Controller management for containers
        # Type: bool (true/false)
        redis2_docker_controller: true
        ```

    ??? variable list "`redis_role_docker_networks_alias_custom`{ .sb-show-on-unchecked }`redis2_docker_networks_alias_custom`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: list
        redis_role_docker_networks_alias_custom:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: list
        redis2_docker_networks_alias_custom:
        ```

    ??? variable bool "`redis_role_docker_volumes_download`{ .sb-show-on-unchecked }`redis2_docker_volumes_download`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Type: bool (true/false)
        redis_role_docker_volumes_download:
        ```

        ```yaml { .sb-show-on-checked }
        # Type: bool (true/false)
        redis2_docker_volumes_download:
        ```

    ??? variable list "`redis_role_paths_folders_list_custom`{ .sb-show-on-unchecked }`redis2_paths_folders_list_custom`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Extra directories to create
        # Type: list
        redis_role_paths_folders_list_custom:
        ```

        ```yaml { .sb-show-on-checked }
        # Extra directories to create
        # Type: list
        redis2_paths_folders_list_custom:
        ```

    ??? variable string "`redis_role_paths_group`{ .sb-show-on-unchecked }`redis2_paths_group`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Group for directories created by the role
        # Type: string
        redis_role_paths_group:
        ```

        ```yaml { .sb-show-on-checked }
        # Group for directories created by the role
        # Type: string
        redis2_paths_group:
        ```

    ??? variable string "`redis_role_paths_owner`{ .sb-show-on-unchecked }`redis2_paths_owner`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Owner for directories created by the role
        # Type: string
        redis_role_paths_owner:
        ```

        ```yaml { .sb-show-on-checked }
        # Owner for directories created by the role
        # Type: string
        redis2_paths_owner:
        ```

    ??? variable string "`redis_role_paths_permissions`{ .sb-show-on-unchecked }`redis2_paths_permissions`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Permissions for directories created by the role
        # Type: string
        redis_role_paths_permissions:
        ```

        ```yaml { .sb-show-on-checked }
        # Permissions for directories created by the role
        # Type: string
        redis2_paths_permissions:
        ```

    ??? variable bool "`redis_role_paths_recursive`{ .sb-show-on-unchecked }`redis2_paths_recursive`{ .sb-show-on-checked }"

        ```yaml { .sb-show-on-unchecked }
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        redis_role_paths_recursive:
        ```

        ```yaml { .sb-show-on-checked }
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        redis2_paths_recursive:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
