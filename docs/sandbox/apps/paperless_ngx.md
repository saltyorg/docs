---
icon: material/docker
title: Paperless NGX
hide:
  - tags
tags:
  - paperless-ngx
  - productivity
  - documents
saltbox_automation:
  app_links:
    - name: Manual
      url: https://paperless-ngx.readthedocs.io/en/latest/index.html
      type: documentation
      purpose: manual
    - name: Versions
      url: https://ghcr.io/paperless-ngx/paperless-ngx
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: Paperless NGX
    summary: |-
      a simple Django application running in two parts: a Consumer (the thing that does the indexing) and the Web server (the part that lets you search & download already-indexed documents).
    link: https://github.com/paperless-ngx/paperless-ngx#paperless-ngx
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Paperless NGX

## Overview

[Paperless NGX](https://github.com/paperless-ngx/paperless-ngx#paperless-ngx) is a simple Django application running in two parts: a Consumer (the thing that does the indexing) and the Web server (the part that lets you search & download already-indexed documents).

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://paperless-ngx.readthedocs.io/en/latest/index.html){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://ghcr.io/paperless-ngx/paperless-ngx){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-paperless-ngx
```

## Usage

Visit <https://paperless.iYOUR_DOMAIN_NAMEi>.

!!! info
    Please refer to [this](https://github.com/saltyorg/docs/issues/116#issuecomment-1278733921) comment on the initial PR for questions about google storage!

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        paperless_ngx_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `paperless_ngx_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `paperless_ngx_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`paperless_ngx_name`"

        ```yaml
        # Type: string
        paperless_ngx_name: paperless
        ```

=== "Paths"

    ??? variable string "`paperless_ngx_role_paths_folder`"

        ```yaml
        # Type: string
        paperless_ngx_role_paths_folder: "{{ paperless_ngx_name }}"
        ```

    ??? variable string "`paperless_ngx_role_paths_location`"

        ```yaml
        # Type: string
        paperless_ngx_role_paths_location: "{{ server_appdata_path }}/{{ paperless_ngx_role_paths_folder }}/app"
        ```

=== "Settings"

    ??? variable string "`paperless_ngx_role_admin_username`"

        ```yaml
        # Login for the superuser created when Paperless-ngx first starts without
        # one. Changing these later doesn't change the existing account.
        # Type: string
        paperless_ngx_role_admin_username: "{{ user.name }}"
        ```

    ??? variable string "`paperless_ngx_role_admin_password`"

        ```yaml
        # Type: string
        paperless_ngx_role_admin_password: "{{ user.pass }}"
        ```

    ??? variable bool "`paperless_ngx_role_postgres_deploy`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_postgres_deploy: true
        ```

=== "Postgres"

    ??? variable string "`paperless_ngx_role_postgres_name`"

        ```yaml
        # Type: string
        paperless_ngx_role_postgres_name: "{{ paperless_ngx_name }}-postgres"
        ```

    ??? variable string "`paperless_ngx_role_postgres_user`"

        ```yaml
        # If empty it will fallback to postgres role default
        # Type: string
        paperless_ngx_role_postgres_user: ""
        ```

    ??? variable string "`paperless_ngx_role_postgres_password`"

        ```yaml
        # If empty it will fallback to postgres role default
        # Type: string
        paperless_ngx_role_postgres_password: ""
        ```

    ??? variable string "`paperless_ngx_role_postgres_docker_env_db`"

        ```yaml
        # Type: string
        paperless_ngx_role_postgres_docker_env_db: "{{ paperless_ngx_name }}"
        ```

    ??? variable string "`paperless_ngx_role_postgres_docker_image_tag`"

        ```yaml
        # Type: string
        paperless_ngx_role_postgres_docker_image_tag: "18"
        ```

    ??? variable string "`paperless_ngx_role_postgres_docker_image_repo`"

        ```yaml
        # Type: string
        paperless_ngx_role_postgres_docker_image_repo: "postgres"
        ```

    ??? variable dict "`paperless_ngx_role_postgres_docker_healthcheck`"

        ```yaml
        # Type: dict
        paperless_ngx_role_postgres_docker_healthcheck:
          test:
            - "CMD"
            - "pg_isready"
            - "-d"
            - "{{ lookup('role_var', '_postgres_docker_env_db', role='paperless_ngx') }}"
            - "-U"
            - "{{ lookup('role_var', '_postgres_user', role='paperless_ngx', default=lookup('role_var', '_docker_env_user', role='postgres'), default_if_empty=true) }}"
          start_period: 20s
          interval: 30s
          retries: 5
          timeout: 5s
        ```

    ??? variable string "`paperless_ngx_role_postgres_paths_folder`"

        ```yaml
        # Type: string
        paperless_ngx_role_postgres_paths_folder: "{{ paperless_ngx_name }}"
        ```

    ??? variable string "`paperless_ngx_role_postgres_paths_location`"

        ```yaml
        # Type: string
        paperless_ngx_role_postgres_paths_location: "{{ server_appdata_path }}/{{ paperless_ngx_role_postgres_paths_folder }}/postgres"
        ```

=== "Web"

    ??? variable string "`paperless_ngx_role_web_subdomain`"

        ```yaml
        # Type: string
        paperless_ngx_role_web_subdomain: "{{ paperless_ngx_name }}"
        ```

    ??? variable string "`paperless_ngx_role_web_domain`"

        ```yaml
        # Type: string
        paperless_ngx_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`paperless_ngx_role_web_port`"

        ```yaml
        # Type: string
        paperless_ngx_role_web_port: "8000"
        ```

    ??? variable string "`paperless_ngx_role_web_url`"

        ```yaml
        # Type: string
        paperless_ngx_role_web_url: "{{ lookup('role_web', role='paperless_ngx', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`paperless_ngx_role_dns_record`"

        ```yaml
        # Type: string
        paperless_ngx_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='paperless_ngx') }}"
        ```

    ??? variable string "`paperless_ngx_role_dns_zone`"

        ```yaml
        # Type: string
        paperless_ngx_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='paperless_ngx') }}"
        ```

    ??? variable bool "`paperless_ngx_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`paperless_ngx_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_sso_middleware: "{{ traefik_default_sso_middleware }}"
        ```

    ??? variable string "`paperless_ngx_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`paperless_ngx_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`paperless_ngx_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`paperless_ngx_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`paperless_ngx_role_traefik_certresolver`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`paperless_ngx_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_traefik_enabled: true
        ```

    ??? variable bool "`paperless_ngx_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_traefik_api_enabled: true
        ```

    ??? variable string "`paperless_ngx_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_api_endpoint: "PathPrefix(`/api`) || PathPrefix(`/static`)"
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`paperless_ngx_role_docker_container`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_container: "{{ paperless_ngx_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`paperless_ngx_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_image_pull: true
        ```

    ??? variable string "`paperless_ngx_role_docker_image_tag`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_image_tag: "latest"
        ```

    ??? variable string "`paperless_ngx_role_docker_image_repo`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_image_repo: "ghcr.io/paperless-ngx/paperless-ngx"
        ```

    ??? variable string "`paperless_ngx_role_docker_image`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='paperless_ngx') }}:{{ lookup('role_var', '_docker_image_tag', role='paperless_ngx') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`paperless_ngx_role_docker_envs_default`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_envs_default:
          PAPERLESS_TIME_ZONE: "{{ tz }}"
          USERMAP_UID: "{{ uid }}"
          USERMAP_GID: "{{ gid }}"
          PAPERLESS_REDIS: "redis://{{ paperless_ngx_name }}-redis:6379"
          PAPERLESS_DBHOST: "{{ lookup('role_var', '_postgres_name', role='paperless_ngx') }}"
          PAPERLESS_DBPORT: "5432"
          PAPERLESS_DBNAME: "{{ lookup('role_var', '_postgres_docker_env_db', role='paperless_ngx') }}"
          PAPERLESS_DBPASS: "{{ lookup('role_var', '_postgres_password', role='paperless_ngx', default=lookup('role_var', '_docker_env_password', role='postgres'), default_if_empty=true) }}"
          PAPERLESS_DBUSER: "{{ lookup('role_var', '_postgres_user', role='paperless_ngx', default=lookup('role_var', '_docker_env_user', role='postgres'), default_if_empty=true) }}"
          PAPERLESS_URL: "{{ lookup('role_var', '_web_url', role='paperless_ngx') }}"
          PAPERLESS_ENABLE_UPDATE_CHECK: "true"
          PAPERLESS_TRASH_DIR: "../trash/"
          PAPERLESS_TIKA_ENABLED: "1"
          PAPERLESS_TIKA_GOTENBERG_ENDPOINT: http://{{ paperless_ngx_name }}-gotenberg:3000
          PAPERLESS_TIKA_ENDPOINT: "http://{{ paperless_ngx_name }}-tika:9998"
          PAPERLESS_ENABLE_HTTP_REMOTE_USER: "true"
          PAPERLESS_ADMIN_USER: "{{ lookup('role_var', '_admin_username', role='paperless_ngx') | string }}"
          PAPERLESS_ADMIN_PASSWORD: "{{ lookup('role_var', '_admin_password', role='paperless_ngx') | string }}"
          PAPERLESS_SECRET_KEY: "{{ paperless_ngx_secret_key.stdout }}"
          PAPERLESS_ALLOWED_HOSTS: "*"
          PAPERLESS_CORS_ALLOWED_HOSTS: "http://127.0.0.1,http://::1,http://traefik,http://{{ paperless_ngx_name }},{{ lookup('role_var', '_web_url', role='paperless_ngx') }}"
          PAPERLESS_CSRF_TRUSTED_ORIGINS: "http://127.0.0.1,http://::1,http://traefik,http://{{ paperless_ngx_name }},{{ lookup('role_var', '_web_url', role='paperless_ngx') }}"
        ```

    ??? variable dict "`paperless_ngx_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`paperless_ngx_role_docker_volumes_default`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='paperless_ngx') }}/data:/usr/src/paperless/data"
          - "{{ lookup('role_var', '_paths_location', role='paperless_ngx') }}/config:/usr/src/paperless/config"
          - "{{ lookup('role_var', '_paths_location', role='paperless_ngx') }}/consume:/usr/src/paperless/consume"
          - "{{ lookup('role_var', '_paths_location', role='paperless_ngx') }}/media:/usr/src/paperless/media"
          - "{{ lookup('role_var', '_paths_location', role='paperless_ngx') }}/trash:/usr/src/paperless/trash"
        ```

    ??? variable list "`paperless_ngx_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`paperless_ngx_role_docker_hostname`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_hostname: "{{ paperless_ngx_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`paperless_ngx_role_docker_networks_alias`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_networks_alias: "{{ paperless_ngx_name }}"
        ```

    ??? variable list "`paperless_ngx_role_docker_networks_default`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_networks_default: []
        ```

    ??? variable list "`paperless_ngx_role_docker_networks_custom`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`paperless_ngx_role_docker_restart_policy`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_restart_policy: unless-stopped
        ```

    <h5>Dependencies</h5>

    ??? variable string "`paperless_ngx_role_depends_on`"

        ```yaml
        # Type: string
        paperless_ngx_role_depends_on: "{{ paperless_ngx_role_postgres_name }},{{ paperless_ngx_name }}-redis"
        ```

    ??? variable string "`paperless_ngx_role_depends_on_delay`"

        ```yaml
        # Type: string (quoted number)
        paperless_ngx_role_depends_on_delay: "0"
        ```

    ??? variable string "`paperless_ngx_role_depends_on_healthchecks`"

        ```yaml
        # Type: string ("true"/"false")
        paperless_ngx_role_depends_on_healthchecks: "false"
        ```

    <h5>Create Docker Container Timeout</h5>

    ??? variable int "`paperless_ngx_docker_create_timeout`"

        ```yaml
        # Type: int
        paperless_ngx_docker_create_timeout: 300
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`paperless_ngx_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        paperless_ngx_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`paperless_ngx_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        paperless_ngx_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`paperless_ngx_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        paperless_ngx_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`paperless_ngx_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_blkio_weight:
        ```

    ??? variable int "`paperless_ngx_role_docker_cpu_period`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_cpu_period:
        ```

    ??? variable int "`paperless_ngx_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_cpu_quota:
        ```

    ??? variable int "`paperless_ngx_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_cpu_shares:
        ```

    ??? variable string "`paperless_ngx_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        paperless_ngx_role_docker_cpus:
        ```

    ??? variable string "`paperless_ngx_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_cpuset_cpus:
        ```

    ??? variable string "`paperless_ngx_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_cpuset_mems:
        ```

    ??? variable string "`paperless_ngx_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_kernel_memory:
        ```

    ??? variable string "`paperless_ngx_role_docker_memory`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_memory:
        ```

    ??? variable string "`paperless_ngx_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_memory_reservation:
        ```

    ??? variable string "`paperless_ngx_role_docker_memory_swap`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_memory_swap:
        ```

    ??? variable int "`paperless_ngx_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_memory_swappiness:
        ```

    ??? variable string "`paperless_ngx_role_docker_shm_size`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`paperless_ngx_role_docker_cap_drop`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_cap_drop:
        ```

    ??? variable string "`paperless_ngx_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_cgroupns_mode:
        ```

    ??? variable list "`paperless_ngx_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`paperless_ngx_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_device_read_bps:
        ```

    ??? variable list "`paperless_ngx_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_device_read_iops:
        ```

    ??? variable list "`paperless_ngx_role_docker_device_requests`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_device_requests:
        ```

    ??? variable list "`paperless_ngx_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_device_write_bps:
        ```

    ??? variable list "`paperless_ngx_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_device_write_iops:
        ```

    ??? variable list "`paperless_ngx_role_docker_devices`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_devices:
        ```

    ??? variable list "`paperless_ngx_role_docker_groups`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_groups:
        ```

    ??? variable bool "`paperless_ngx_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_privileged:
        ```

    ??? variable list "`paperless_ngx_role_docker_security_opts`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_security_opts:
        ```

    ??? variable string "`paperless_ngx_role_docker_user`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_user:
        ```

    ??? variable string "`paperless_ngx_role_docker_userns_mode`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`paperless_ngx_role_docker_dns_opts`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_dns_opts:
        ```

    ??? variable list "`paperless_ngx_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_dns_search_domains:
        ```

    ??? variable list "`paperless_ngx_role_docker_dns_servers`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_dns_servers:
        ```

    ??? variable string "`paperless_ngx_role_docker_domainname`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_domainname:
        ```

    ??? variable list "`paperless_ngx_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_exposed_ports:
        ```

    ??? variable dict "`paperless_ngx_role_docker_hosts`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_hosts:
        ```

    ??? variable bool "`paperless_ngx_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_hosts_use_common:
        ```

    ??? variable string "`paperless_ngx_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_ipc_mode:
        ```

    ??? variable list "`paperless_ngx_role_docker_links`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_links:
        ```

    ??? variable string "`paperless_ngx_role_docker_network_mode`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_network_mode:
        ```

    ??? variable string "`paperless_ngx_role_docker_pid_mode`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_pid_mode:
        ```

    ??? variable list "`paperless_ngx_role_docker_ports`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_ports:
        ```

    ??? variable string "`paperless_ngx_role_docker_uts`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`paperless_ngx_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_keep_volumes:
        ```

    ??? variable list "`paperless_ngx_role_docker_mounts`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_mounts:
        ```

    ??? variable dict "`paperless_ngx_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_storage_opts:
        ```

    ??? variable list "`paperless_ngx_role_docker_tmpfs`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_tmpfs:
        ```

    ??? variable string "`paperless_ngx_role_docker_volume_driver`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_volume_driver:
        ```

    ??? variable list "`paperless_ngx_role_docker_volumes_from`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_volumes_from:
        ```

    ??? variable bool "`paperless_ngx_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_volumes_global:
        ```

    ??? variable string "`paperless_ngx_role_docker_working_dir`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`paperless_ngx_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_auto_remove:
        ```

    ??? variable bool "`paperless_ngx_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_cleanup:
        ```

    ??? variable bool "`paperless_ngx_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_force_kill:
        ```

    ??? variable dict "`paperless_ngx_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_healthcheck:
        ```

    ??? variable int "`paperless_ngx_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        paperless_ngx_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`paperless_ngx_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_init:
        ```

    ??? variable string "`paperless_ngx_role_docker_kill_signal`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_kill_signal:
        ```

    ??? variable string "`paperless_ngx_role_docker_log_driver`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_log_driver:
        ```

    ??? variable dict "`paperless_ngx_role_docker_log_options`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_log_options:
        ```

    ??? variable bool "`paperless_ngx_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_oom_killer:
        ```

    ??? variable int "`paperless_ngx_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_oom_score_adj:
        ```

    ??? variable bool "`paperless_ngx_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_output_logs:
        ```

    ??? variable bool "`paperless_ngx_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_paused:
        ```

    ??? variable bool "`paperless_ngx_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_recreate:
        ```

    ??? variable int "`paperless_ngx_role_docker_restart_retries`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_restart_retries:
        ```

    ??? variable string "`paperless_ngx_role_docker_stop_signal`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_stop_signal:
        ```

    ??? variable int "`paperless_ngx_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`paperless_ngx_role_docker_capabilities`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_capabilities:
        ```

    ??? variable string "`paperless_ngx_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_cgroup_parent:
        ```

    ??? variable list "`paperless_ngx_role_docker_commands`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_commands:
        ```

    ??? variable int "`paperless_ngx_role_docker_create_timeout`"

        ```yaml
        # Type: int
        paperless_ngx_role_docker_create_timeout:
        ```

    ??? variable list "`paperless_ngx_role_docker_entrypoint`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_entrypoint:
        ```

    ??? variable string "`paperless_ngx_role_docker_env_file`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_env_file:
        ```

    ??? variable dict "`paperless_ngx_role_docker_labels`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_labels:
        ```

    ??? variable bool "`paperless_ngx_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_labels_use_common:
        ```

    ??? variable bool "`paperless_ngx_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_read_only:
        ```

    ??? variable string "`paperless_ngx_role_docker_runtime`"

        ```yaml
        # Type: string
        paperless_ngx_role_docker_runtime:
        ```

    ??? variable dict "`paperless_ngx_role_docker_sysctls`"

        ```yaml
        # Type: dict
        paperless_ngx_role_docker_sysctls:
        ```

    ??? variable list "`paperless_ngx_role_docker_ulimits`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`paperless_ngx_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        paperless_ngx_role_autoheal_enabled: true
        ```

    ??? variable bool "`paperless_ngx_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        paperless_ngx_role_diun_enabled: true
        ```

    ??? variable bool "`paperless_ngx_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        paperless_ngx_role_dns_enabled: true
        ```

    ??? variable bool "`paperless_ngx_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        paperless_ngx_role_docker_controller: true
        ```

    ??? variable list "`paperless_ngx_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        paperless_ngx_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`paperless_ngx_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_docker_volumes_download:
        ```

    ??? variable list "`paperless_ngx_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        paperless_ngx_role_paths_folders_list_custom:
        ```

    ??? variable string "`paperless_ngx_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        paperless_ngx_role_paths_group:
        ```

    ??? variable string "`paperless_ngx_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        paperless_ngx_role_paths_owner:
        ```

    ??? variable string "`paperless_ngx_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        paperless_ngx_role_paths_permissions:
        ```

    ??? variable bool "`paperless_ngx_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        paperless_ngx_role_paths_recursive:
        ```

    ??? variable list "`paperless_ngx_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        paperless_ngx_role_themepark_addons:
        ```

    ??? variable string "`paperless_ngx_role_themepark_app`"

        ```yaml
        # Type: string
        paperless_ngx_role_themepark_app:
        ```

    ??? variable string "`paperless_ngx_role_themepark_theme`"

        ```yaml
        # Type: string
        paperless_ngx_role_themepark_theme:
        ```

    ??? variable string "`paperless_ngx_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`paperless_ngx_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`paperless_ngx_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`paperless_ngx_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`paperless_ngx_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_basicauth_password:
        ```

    ??? variable string "`paperless_ngx_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_basicauth_username:
        ```

    ??? variable bool "`paperless_ngx_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`paperless_ngx_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`paperless_ngx_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`paperless_ngx_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_middleware_http:
        ```

    ??? variable bool "`paperless_ngx_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`paperless_ngx_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        paperless_ngx_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`paperless_ngx_role_traefik_priority`"

        ```yaml
        # Type: string
        paperless_ngx_role_traefik_priority:
        ```

    ??? variable bool "`paperless_ngx_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`paperless_ngx_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`paperless_ngx_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        paperless_ngx_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`paperless_ngx_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        paperless_ngx_role_web_api_http_port:
        ```

    ??? variable string "`paperless_ngx_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        paperless_ngx_role_web_api_http_scheme:
        ```

    ??? variable dict "`paperless_ngx_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        paperless_ngx_role_web_api_http_serverstransport:
        ```

    ??? variable string "`paperless_ngx_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        paperless_ngx_role_web_api_port:
        ```

    ??? variable string "`paperless_ngx_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        paperless_ngx_role_web_api_scheme:
        ```

    ??? variable dict "`paperless_ngx_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        paperless_ngx_role_web_api_serverstransport:
        ```

    ??? variable list "`paperless_ngx_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        paperless_ngx_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            paperless_ngx_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "paperless_ngx2.{{ user.domain }}"
              - "paperless_ngx.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`paperless_ngx_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        paperless_ngx_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            paperless_ngx_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'paperless_ngx2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`paperless_ngx_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        paperless_ngx_role_web_http_port:
        ```

    ??? variable string "`paperless_ngx_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        paperless_ngx_role_web_http_scheme:
        ```

    ??? variable dict "`paperless_ngx_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        paperless_ngx_role_web_http_serverstransport:
        ```

    ??? variable string "`paperless_ngx_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        paperless_ngx_role_web_scheme:
        ```

    ??? variable dict "`paperless_ngx_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        paperless_ngx_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
