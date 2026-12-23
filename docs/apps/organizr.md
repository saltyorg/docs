---
icon: material/docker
status: outdated
hide:
  - tags
tags:
  - organizr
saltbox_automation:
  app_links:
    - name: Manual
      url: https://docs.organizr.app
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/organizr/organizr/tags
      type: docker
      purpose: release
    - name: Community
      url: https://organizr.app/discord
      type: discord
      purpose: community
  project_description:
    name: Organizr
    summary: |-
      a free, open-source, web-based dashboard designed to organize and manage multiple server services, particularly for home theater PCs (HTPCs) and homelabs.
    link: https://organizr.app
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Organizr

## Overview

[Organizr](https://organizr.app) is a free, open-source, web-based dashboard designed to organize and manage multiple server services, particularly for home theater PCs (HTPCs) and homelabs.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://docs.organizr.app){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/organizr/organizr/tags){ .md-button .md-button--stretch }

[:fontawesome-brands-discord:**Community**](https://organizr.app/discord){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install organizr
```

## Usage

Visit <https://organizr.iYOUR_DOMAIN_NAMEi>.

### Initial Setup

1. The first time you go to the Organizr page, you will be presented with `Install Type`, `Admin Info`, `Security`, `Database` and `Verify` sections.
In the `Install Type` section select `Personal`

    ![Main Setup-Install-Type](https://i.imgur.com/IgStX3L.png)

1. In the `Admin Info` section enter your details such as the preferred password to log in and personal email.
Note: it is suggested to enter your `plex username and password`

    ![Main Setup-Admin-Info](https://i.imgur.com/clOLSdn.png)

1. In the `Security` section enter your fill in the `Hash Key` and `Registration Password` any type of password will do but if you want a secure one then follow these steps;

- First for the `Hash Key` you can head over to [Base64 Encode](https://www.cleancss.com/base64-encode/) and convert a string to Base64. Keep in mind the `Hash Key` can be anywhere between 3 to 30 which mean you can enter string up to 21 characters in Base64

- For the password just use any strong password you prefer, if you want a strong one then [Password Generator](https://passwordsgenerator.net/), there is no limit on the password section go crazy ;)
- The API key should be auto-generated so no need to worry about this if the API key is throwing an error such as shorter than it suppose to be or longer it's most likely due to the web browser auto-fill, make sure it's disabled or just use another browser that doesn't have auto-fill or you don't use much e.g Internet Explorer 👀.
<br> <br>You should have something like this:

   ![Main Setup-Admin-Info](https://i.imgur.com/o7yp3YQ.png)

4. In the `Database` section enter your preferred database name (there is 30 character limit), then after that for the "Database Location" set it as `/config/www` then click test path it should be a success.
<br> <br>You should have something like this:

   ![Main Setup-Database](https://i.imgur.com/kJlIRpY.png)

5. In the `Verify` section you will just need to confirm everything but feel free to take note of your **API** key and save it somewhere safe. After clicking finish you will be taken to a log in the page just enter the `username` and `password` you have inserted in the `Admin info` section.
<br> <br>You should have something like this:

   ![Main Setup-Database](https://i.imgur.com/wbOhf12.png)

### Settings

1. You will now be taken to the main Organizr Page and asked to login with the credentials you created in the previous steps.

    ![Organizr](https://i.imgur.com/J1rVQQk.png)

#### Tabs

1. Click "Settings" on the left menu, to be taken to the "Organizr Settings" page.

    ![Settings Tab](https://i.imgur.com/M7wfb1z.png)
    ![Tabs Editor](https://i.imgur.com/DJIvrh2.png)

1. Things to note on this page, the Homepage is disabled by default and note the "Type" is set to "Internal". Your normal Apps with Saltbox will all need to have a Type: "iFrame" unless you have a particular app you wish to open in another window which is also a Type option. Go ahead and click "+ on the right". You will be prompted for information regarding the tab.

    ![](https://i.imgur.com/KiXsQUI.png)

1. Before hitting the Edit Tab button in the bottom right, please hit the "Test Tab" button, sometimes the Tab will check for you if iFrame is possible. This will test if the information you inputted can be open in an iFrame. Which is the secret sauce in Organizr's tabbed browsing.

    ![New Tab](https://i.imgur.com/7UyBDAA.png)

1. You will need to create multiple tabs with the information below. These are merely a suggestion and examples to get you up and going. Any changes made, won't be reflected until Organizr is reloaded. You can also drag and drop to change the order of the apps (don't forget to reload)

    | Tab Name    | Tab URL                                  | Icon URL                      | Category | Group |  Type  | Active |
    |-------------|------------------------------------------|-------------------------------|:--------:|:-----:|:------:|:------:|
    | Portainer   | <https://portainer.iYOUR_DOMAIN_NAMEi>   | images/organizr.png (default) | Unsorted | Admin | iFrame |   Y    |
    | Sonarr      | <https://sonarr.iYOUR_DOMAIN_NAMEi>      | images/sonarr.png             | Unsorted | Admin | iFrame |   Y    |
    | Radarr      | <https://radarr.iYOUR_DOMAIN_NAMEi>      | images/radarr.png             | Unsorted | Admin | iFrame |   Y    |
    | NZBGet      | <https://nzbget.iYOUR_DOMAIN_NAMEi>      | images/nzbget.png             | Unsorted | Admin | iFrame |   Y    |
    | qbittorrent | <https://qbittorrent.iYOUR_DOMAIN_NAMEi> | images/qbittorrent.png        | Unsorted | Admin | iFrame |   Y    |
    | NZBHydra2   | <https://nzbhydra2.iYOUR_DOMAIN_NAMEi>   | images/hydra.png              | Unsorted | Admin | iFrame |   Y    |
    | Jackett     | <https://jackett.iYOUR_DOMAIN_NAMEi>     | images/jackett.png            | Unsorted | Admin | iFrame |   Y    |
    | Plex        | <https://plex.iYOUR_DOMAIN_NAMEi>        | images/plex.png               | Unsorted | User  | iFrame |   Y    |
    | Tautulli    | <https://tautulli.iYOUR_DOMAIN_NAMEi>    | images/tautulli.png           | Unsorted | User  | iFrame |   Y    |
    | Ombi        | <https://ombi.iYOUR_DOMAIN_NAMEi>        | images/ombi.png               | Unsorted | User  | iFrame |   Y    |
    | Overseerr   | <https://overseerr.iYOUR_DOMAIN_NAMEi>   | images/overseerr.png          | Unsorted | User  | iFrame |   Y    |

    ![Tab Editor](https://i.imgur.com/aXwGxpx.png)

- Note: If Sonarr or Radarr are lagging a lot, you may set it to a specific page in each. (e.g. Sonarr: <https://sonarr.iYOUR_DOMAIN_NAMEi/calendar> ; Radarr: <https://radarr.iYOUR_DOMAIN_NAMEi/activity/history>)

#### Homepage (Make you have Homepage ACTIVE in Tabs section)

1. Click "Homepage Items" under the Tab Editor section, to be taken to the "Homepage Items" page.

    ![Edit Homepage](https://i.imgur.com/v0rz7Ap.png)

1. Click the Plex icon at the top.

    - You'll have to Enable it and verify the Minimum Authentication

    - Click on the Connection Tab and set "Plex URL": `http://plex:32400`

    - Click "Retrieve" under Get Plex Token
    - Click "Save" icon at the top right
    - Set your preferred options on the remaining tabs

    - Click "SAVE".

    ![  ](https://i.imgur.com/c84B5td.png)

1. Click the Sonarr icon at the top.

    - Enable it.

    - On the Connections Tab, Set "Sonarr URL": `http://sonarr:8989`

    - Set "Sonarr API Key": [Your Sonarr API Key|Install: Sonarr#9-retrieving-the-api-key]

    - Go over any other Miscellaneous Options on the next Tab and set your preferences.

    - Click "SAVE".

    ![  ](https://i.imgur.com/04b5Xmb.png)

1. Click the Radarr icon at the top.

    - Enable it.

    - Set "Radarr URL": `http://radarr:7878`

    - Set "Radarr API Key": [Your Radarr API Key|Install: Radarr#9-retrieving-the-api-key]

    - Go over any other Miscellaneous Options on the next Tab and set your preferences.

    - Click "SAVE".

    ![  ](https://i.imgur.com/0S1erVG.png)

1. Click the NZBGet icon at the top.

    - Enable it.

    - Set "NZBGet URL": `http://nzbget:6789`

    - For "Username" / "Password": fill in your NZBGet login (see [NZBGet|Install: NZBGet#2-setup])

    - Click "SAVE".

    ![  ](https://i.imgur.com/MRzv0Sa.png)

#### Homepage Order

1. This is where you organize the apps and other items and how they will appear on your Homepage. There's no right or wrong order so simply move things around and find out what works for you.

    ![Homepage Order](https://i.imgur.com/A2FPosN.png)

Any additional question please reach out to the [Organizr](https://organizr.app/) team, either via their [Discord Server](https://organizr.app/discord) or their [subreddit](https://www.reddit.com/r/organizr/)

## Next

<div class="sb-cta" markdown>

Are you setting Saltbox up for the first time?

You're ready to explore Saltbox! You can start checking out community apps if you wish.

<div markdown>

[**Continue to Sandbox**:material-forward:](../reference/modules/sandbox.md){ .md-button }

</div>

</div>

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        organizr_name: "custom_value"
        ```

    !!! warning "Avoid overriding variables ending in `_default`"

        When overriding variables that end in `_default` (like `organizr_docker_envs_default`), you replace the entire default configuration. Future updates that add new default values will not be applied to your setup, potentially breaking functionality.

        Instead, use the corresponding `_custom` variable (like `organizr_docker_envs_custom`) to add your changes. Custom values are merged with defaults, ensuring you receive updates.

=== "Basics"

    ??? variable string "`organizr_name`"

        ```yaml
        # Type: string
        organizr_name: organizr
        ```

=== "Paths"

    ??? variable string "`organizr_role_paths_folder`"

        ```yaml
        # Type: string
        organizr_role_paths_folder: "{{ organizr_name }}"
        ```

    ??? variable string "`organizr_role_paths_location`"

        ```yaml
        # Type: string
        organizr_role_paths_location: "{{ server_appdata_path }}/{{ organizr_role_paths_folder }}"
        ```

=== "Settings"

    ??? variable string "`organizr_branch`"

        ```yaml
        # Type: string
        organizr_branch: "v2-master"
        ```

=== "Web"

    ??? variable string "`organizr_role_web_subdomain`"

        ```yaml
        # Type: string
        organizr_role_web_subdomain: "{{ organizr_name }}"
        ```

    ??? variable string "`organizr_role_web_domain`"

        ```yaml
        # Type: string
        organizr_role_web_domain: "{{ user.domain }}"
        ```

    ??? variable string "`organizr_role_web_port`"

        ```yaml
        # Type: string
        organizr_role_web_port: "80"
        ```

    ??? variable string "`organizr_role_web_url`"

        ```yaml
        # Type: string
        organizr_role_web_url: "{{ lookup('role_web', role='organizr', scheme='https') }}"
        ```

=== "DNS"

    ??? variable string "`organizr_role_dns_record`"

        ```yaml
        # Type: string
        organizr_role_dns_record: "{{ lookup('role_var', '_web_subdomain', role='organizr') }}"
        ```

    ??? variable string "`organizr_role_dns_zone`"

        ```yaml
        # Type: string
        organizr_role_dns_zone: "{{ lookup('role_var', '_web_domain', role='organizr') }}"
        ```

    ??? variable bool "`organizr_role_dns_proxy`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_dns_proxy: "{{ dns_proxied }}"
        ```

=== "Traefik"

    ??? variable string "`organizr_role_traefik_sso_middleware`"

        ```yaml
        # Type: string
        organizr_role_traefik_sso_middleware: ""
        ```

    ??? variable string "`organizr_role_traefik_middleware_default`"

        ```yaml
        # Type: string
        organizr_role_traefik_middleware_default: "{{ traefik_default_middleware }}"
        ```

    ??? variable string "`organizr_role_traefik_middleware_custom`"

        ```yaml
        # Type: string
        organizr_role_traefik_middleware_custom: ""
        ```

    ??? variable string "`organizr_role_traefik_middleware_default_api`"

        ```yaml
        # Type: string
        organizr_role_traefik_middleware_default_api: "{{ traefik_default_middleware_api }}"
        ```

    ??? variable string "`organizr_role_traefik_middleware_custom_api`"

        ```yaml
        # Type: string
        organizr_role_traefik_middleware_custom_api: ""
        ```

    ??? variable string "`organizr_role_traefik_certresolver`"

        ```yaml
        # Type: string
        organizr_role_traefik_certresolver: "{{ traefik_default_certresolver }}"
        ```

    ??? variable bool "`organizr_role_traefik_enabled`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_traefik_enabled: true
        ```

    ??? variable bool "`organizr_role_traefik_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_traefik_api_enabled: false
        ```

    ??? variable string "`organizr_role_traefik_api_endpoint`"

        ```yaml
        # Type: string
        organizr_role_traefik_api_endpoint: ""
        ```

=== "Docker"

    <h5>Container</h5>

    ??? variable string "`organizr_role_docker_container`"

        ```yaml
        # Type: string
        organizr_role_docker_container: "{{ organizr_name }}"
        ```

    <h5>Image</h5>

    ??? variable bool "`organizr_role_docker_image_pull`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_image_pull: true
        ```

    ??? variable string "`organizr_role_docker_image_repo`"

        ```yaml
        # Type: string
        organizr_role_docker_image_repo: "organizr/organizr"
        ```

    ??? variable string "`organizr_role_docker_image_tag`"

        ```yaml
        # Type: string
        organizr_role_docker_image_tag: "latest"
        ```

    ??? variable string "`organizr_role_docker_image`"

        ```yaml
        # Type: string
        organizr_role_docker_image: "{{ lookup('role_var', '_docker_image_repo', role='organizr') }}:{{ lookup('role_var', '_docker_image_tag', role='organizr') }}"
        ```

    <h5>Envs</h5>

    ??? variable dict "`organizr_role_docker_envs_default`"

        ```yaml
        # Type: dict
        organizr_role_docker_envs_default:
          PUID: "{{ uid }}"
          PGID: "{{ gid }}"
          TZ: "{{ tz }}"
          branch: "{{ organizr_branch }}"
        ```

    ??? variable dict "`organizr_role_docker_envs_custom`"

        ```yaml
        # Type: dict
        organizr_role_docker_envs_custom: {}
        ```

    <h5>Volumes</h5>

    ??? variable list "`organizr_role_docker_volumes_default`"

        ```yaml
        # Type: list
        organizr_role_docker_volumes_default:
          - "{{ lookup('role_var', '_paths_location', role='organizr') }}:/config"
        ```

    ??? variable list "`organizr_role_docker_volumes_custom`"

        ```yaml
        # Type: list
        organizr_role_docker_volumes_custom: []
        ```

    <h5>Hostname</h5>

    ??? variable string "`organizr_role_docker_hostname`"

        ```yaml
        # Type: string
        organizr_role_docker_hostname: "{{ organizr_name }}"
        ```

    <h5>Networks</h5>

    ??? variable string "`organizr_role_docker_networks_alias`"

        ```yaml
        # Type: string
        organizr_role_docker_networks_alias: "{{ organizr_name }}"
        ```

    ??? variable list "`organizr_role_docker_networks_default`"

        ```yaml
        # Type: list
        organizr_role_docker_networks_default: []
        ```

    ??? variable list "`organizr_role_docker_networks_custom`"

        ```yaml
        # Type: list
        organizr_role_docker_networks_custom: []
        ```

    <h5>Restart Policy</h5>

    ??? variable string "`organizr_role_docker_restart_policy`"

        ```yaml
        # Type: string
        organizr_role_docker_restart_policy: unless-stopped
        ```

=== "Docker+"

    The following advanced options are available via create_docker_container but are not defined in the role. See: [docker_container module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html)

    A blank value is YAML null and inherits any lower-precedence role or shared default. Explicit Ansible omit is accepted only for optional Docker settings; default-backed and required settings reject it. Use the documented typed empty value, such as `""`, `[]`, or `{}`, when disabling a guaranteed setting.

    <h5>GPU</h5>

    ??? variable bool "`organizr_role_docker_gpu_enabled`"

        ```yaml
        # Set this to true to let the app use a GPU.
        # Intel access also requires gpu.intel: true.
        # NVIDIA access also requires nvidia_enabled: true.
        # This setting does not install or enable GPU support on the server.
        # Type: bool (true/false)
        organizr_role_docker_gpu_enabled: false
        ```

    ??? variable bool "`organizr_role_docker_nvidia_disabled`"

        ```yaml
        # Set this to true to turn off automatic NVIDIA access for this app.
        # It only has an effect when the app's _docker_gpu_enabled option and
        # nvidia_enabled are both true.
        # Automatic /dev/dri access may remain.
        # Type: bool (true/false)
        organizr_role_docker_nvidia_disabled: false
        ```

    ??? variable bool "`organizr_role_docker_dev_dri_disabled`"

        ```yaml
        # Set this to true to stop Saltbox from automatically sharing the
        # server's /dev/dri video devices with this app.
        # It only has an effect when the app's _docker_gpu_enabled option is true
        # and either gpu.intel or nvidia_enabled is true.
        # NVIDIA-specific access may remain.
        # Type: bool (true/false)
        organizr_role_docker_dev_dri_disabled: false
        ```

    <h5>Resource Limits</h5>

    ??? variable int "`organizr_role_docker_blkio_weight`"

        ```yaml
        # Type: int
        organizr_role_docker_blkio_weight:
        ```

    ??? variable int "`organizr_role_docker_cpu_period`"

        ```yaml
        # Type: int
        organizr_role_docker_cpu_period:
        ```

    ??? variable int "`organizr_role_docker_cpu_quota`"

        ```yaml
        # Type: int
        organizr_role_docker_cpu_quota:
        ```

    ??? variable int "`organizr_role_docker_cpu_shares`"

        ```yaml
        # Type: int
        organizr_role_docker_cpu_shares:
        ```

    ??? variable string "`organizr_role_docker_cpus`"

        ```yaml
        # CPU allocation accepted as a numeric string, such as 1.5
        # Type: string (quoted number)
        organizr_role_docker_cpus:
        ```

    ??? variable string "`organizr_role_docker_cpuset_cpus`"

        ```yaml
        # Type: string
        organizr_role_docker_cpuset_cpus:
        ```

    ??? variable string "`organizr_role_docker_cpuset_mems`"

        ```yaml
        # Type: string
        organizr_role_docker_cpuset_mems:
        ```

    ??? variable string "`organizr_role_docker_kernel_memory`"

        ```yaml
        # Type: string
        organizr_role_docker_kernel_memory:
        ```

    ??? variable string "`organizr_role_docker_memory`"

        ```yaml
        # Type: string
        organizr_role_docker_memory:
        ```

    ??? variable string "`organizr_role_docker_memory_reservation`"

        ```yaml
        # Type: string
        organizr_role_docker_memory_reservation:
        ```

    ??? variable string "`organizr_role_docker_memory_swap`"

        ```yaml
        # Type: string
        organizr_role_docker_memory_swap:
        ```

    ??? variable int "`organizr_role_docker_memory_swappiness`"

        ```yaml
        # Type: int
        organizr_role_docker_memory_swappiness:
        ```

    ??? variable string "`organizr_role_docker_shm_size`"

        ```yaml
        # Type: string
        organizr_role_docker_shm_size:
        ```

    <h5>Security & Devices</h5>

    ??? variable list "`organizr_role_docker_cap_drop`"

        ```yaml
        # Type: list
        organizr_role_docker_cap_drop:
        ```

    ??? variable string "`organizr_role_docker_cgroupns_mode`"

        ```yaml
        # Type: string
        organizr_role_docker_cgroupns_mode:
        ```

    ??? variable list "`organizr_role_docker_device_cgroup_rules`"

        ```yaml
        # Type: list
        organizr_role_docker_device_cgroup_rules:
        ```

    ??? variable list "`organizr_role_docker_device_read_bps`"

        ```yaml
        # Type: list
        organizr_role_docker_device_read_bps:
        ```

    ??? variable list "`organizr_role_docker_device_read_iops`"

        ```yaml
        # Type: list
        organizr_role_docker_device_read_iops:
        ```

    ??? variable list "`organizr_role_docker_device_requests`"

        ```yaml
        # Type: list
        organizr_role_docker_device_requests:
        ```

    ??? variable list "`organizr_role_docker_device_write_bps`"

        ```yaml
        # Type: list
        organizr_role_docker_device_write_bps:
        ```

    ??? variable list "`organizr_role_docker_device_write_iops`"

        ```yaml
        # Type: list
        organizr_role_docker_device_write_iops:
        ```

    ??? variable list "`organizr_role_docker_devices`"

        ```yaml
        # Type: list
        organizr_role_docker_devices:
        ```

    ??? variable list "`organizr_role_docker_groups`"

        ```yaml
        # Type: list
        organizr_role_docker_groups:
        ```

    ??? variable bool "`organizr_role_docker_privileged`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_privileged:
        ```

    ??? variable list "`organizr_role_docker_security_opts`"

        ```yaml
        # Type: list
        organizr_role_docker_security_opts:
        ```

    ??? variable string "`organizr_role_docker_user`"

        ```yaml
        # Type: string
        organizr_role_docker_user:
        ```

    ??? variable string "`organizr_role_docker_userns_mode`"

        ```yaml
        # Type: string
        organizr_role_docker_userns_mode:
        ```

    <h5>Networking</h5>

    ??? variable list "`organizr_role_docker_dns_opts`"

        ```yaml
        # Type: list
        organizr_role_docker_dns_opts:
        ```

    ??? variable list "`organizr_role_docker_dns_search_domains`"

        ```yaml
        # Type: list
        organizr_role_docker_dns_search_domains:
        ```

    ??? variable list "`organizr_role_docker_dns_servers`"

        ```yaml
        # Type: list
        organizr_role_docker_dns_servers:
        ```

    ??? variable string "`organizr_role_docker_domainname`"

        ```yaml
        # Type: string
        organizr_role_docker_domainname:
        ```

    ??? variable list "`organizr_role_docker_exposed_ports`"

        ```yaml
        # Type: list
        organizr_role_docker_exposed_ports:
        ```

    ??? variable dict "`organizr_role_docker_hosts`"

        ```yaml
        # Type: dict
        organizr_role_docker_hosts:
        ```

    ??? variable bool "`organizr_role_docker_hosts_use_common`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_hosts_use_common:
        ```

    ??? variable string "`organizr_role_docker_ipc_mode`"

        ```yaml
        # Type: string
        organizr_role_docker_ipc_mode:
        ```

    ??? variable list "`organizr_role_docker_links`"

        ```yaml
        # Type: list
        organizr_role_docker_links:
        ```

    ??? variable string "`organizr_role_docker_network_mode`"

        ```yaml
        # Type: string
        organizr_role_docker_network_mode:
        ```

    ??? variable string "`organizr_role_docker_pid_mode`"

        ```yaml
        # Type: string
        organizr_role_docker_pid_mode:
        ```

    ??? variable list "`organizr_role_docker_ports`"

        ```yaml
        # Type: list
        organizr_role_docker_ports:
        ```

    ??? variable string "`organizr_role_docker_uts`"

        ```yaml
        # Type: string
        organizr_role_docker_uts:
        ```

    <h5>Storage</h5>

    ??? variable bool "`organizr_role_docker_keep_volumes`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_keep_volumes:
        ```

    ??? variable list "`organizr_role_docker_mounts`"

        ```yaml
        # Type: list
        organizr_role_docker_mounts:
        ```

    ??? variable dict "`organizr_role_docker_storage_opts`"

        ```yaml
        # Type: dict
        organizr_role_docker_storage_opts:
        ```

    ??? variable list "`organizr_role_docker_tmpfs`"

        ```yaml
        # Type: list
        organizr_role_docker_tmpfs:
        ```

    ??? variable string "`organizr_role_docker_volume_driver`"

        ```yaml
        # Type: string
        organizr_role_docker_volume_driver:
        ```

    ??? variable list "`organizr_role_docker_volumes_from`"

        ```yaml
        # Type: list
        organizr_role_docker_volumes_from:
        ```

    ??? variable bool "`organizr_role_docker_volumes_global`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_volumes_global:
        ```

    ??? variable string "`organizr_role_docker_working_dir`"

        ```yaml
        # Type: string
        organizr_role_docker_working_dir:
        ```

    <h5>Monitoring & Lifecycle</h5>

    ??? variable bool "`organizr_role_docker_auto_remove`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_auto_remove:
        ```

    ??? variable bool "`organizr_role_docker_cleanup`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_cleanup:
        ```

    ??? variable bool "`organizr_role_docker_force_kill`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_force_kill:
        ```

    ??? variable dict "`organizr_role_docker_healthcheck`"

        ```yaml
        # Type: dict
        organizr_role_docker_healthcheck:
        ```

    ??? variable int "`organizr_role_docker_healthy_wait_timeout`"

        ```yaml
        # Healthy-state wait timeout in seconds
        # Type: int
        organizr_role_docker_healthy_wait_timeout:
        ```

    ??? variable bool "`organizr_role_docker_init`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_init:
        ```

    ??? variable string "`organizr_role_docker_kill_signal`"

        ```yaml
        # Type: string
        organizr_role_docker_kill_signal:
        ```

    ??? variable string "`organizr_role_docker_log_driver`"

        ```yaml
        # Type: string
        organizr_role_docker_log_driver:
        ```

    ??? variable dict "`organizr_role_docker_log_options`"

        ```yaml
        # Type: dict
        organizr_role_docker_log_options:
        ```

    ??? variable bool "`organizr_role_docker_oom_killer`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_oom_killer:
        ```

    ??? variable int "`organizr_role_docker_oom_score_adj`"

        ```yaml
        # Type: int
        organizr_role_docker_oom_score_adj:
        ```

    ??? variable bool "`organizr_role_docker_output_logs`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_output_logs:
        ```

    ??? variable bool "`organizr_role_docker_paused`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_paused:
        ```

    ??? variable bool "`organizr_role_docker_recreate`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_recreate:
        ```

    ??? variable int "`organizr_role_docker_restart_retries`"

        ```yaml
        # Type: int
        organizr_role_docker_restart_retries:
        ```

    ??? variable string "`organizr_role_docker_stop_signal`"

        ```yaml
        # Type: string
        organizr_role_docker_stop_signal:
        ```

    ??? variable int "`organizr_role_docker_stop_timeout`"

        ```yaml
        # Type: int
        organizr_role_docker_stop_timeout:
        ```

    <h5>Other Options</h5>

    ??? variable list "`organizr_role_docker_capabilities`"

        ```yaml
        # Type: list
        organizr_role_docker_capabilities:
        ```

    ??? variable string "`organizr_role_docker_cgroup_parent`"

        ```yaml
        # Type: string
        organizr_role_docker_cgroup_parent:
        ```

    ??? variable list "`organizr_role_docker_commands`"

        ```yaml
        # Type: list
        organizr_role_docker_commands:
        ```

    ??? variable int "`organizr_role_docker_create_timeout`"

        ```yaml
        # Type: int
        organizr_role_docker_create_timeout:
        ```

    ??? variable list "`organizr_role_docker_entrypoint`"

        ```yaml
        # Type: list
        organizr_role_docker_entrypoint:
        ```

    ??? variable string "`organizr_role_docker_env_file`"

        ```yaml
        # Type: string
        organizr_role_docker_env_file:
        ```

    ??? variable dict "`organizr_role_docker_labels`"

        ```yaml
        # Type: dict
        organizr_role_docker_labels:
        ```

    ??? variable bool "`organizr_role_docker_labels_use_common`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_labels_use_common:
        ```

    ??? variable bool "`organizr_role_docker_read_only`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_read_only:
        ```

    ??? variable string "`organizr_role_docker_runtime`"

        ```yaml
        # Type: string
        organizr_role_docker_runtime:
        ```

    ??? variable dict "`organizr_role_docker_sysctls`"

        ```yaml
        # Type: dict
        organizr_role_docker_sysctls:
        ```

    ??? variable list "`organizr_role_docker_ulimits`"

        ```yaml
        # Type: list
        organizr_role_docker_ulimits:
        ```

=== "Global Override Options"

    ??? variable bool "`organizr_role_autoheal_enabled`"

        ```yaml
        # Enable or disable Autoheal monitoring for the container created when deploying
        # Type: bool (true/false)
        organizr_role_autoheal_enabled: true
        ```

    ??? variable string "`organizr_role_depends_on`"

        ```yaml
        # List of container dependencies that must be running before the container start
        # Type: string
        organizr_role_depends_on: ""
        ```

    ??? variable string "`organizr_role_depends_on_delay`"

        ```yaml
        # Delay in seconds before starting the container after dependencies are ready
        # Type: string (quoted number)
        organizr_role_depends_on_delay: "0"
        ```

    ??? variable string "`organizr_role_depends_on_healthchecks`"

        ```yaml
        # Enable healthcheck waiting for container dependencies
        # Type: string ("true"/"false")
        organizr_role_depends_on_healthchecks:
        ```

    ??? variable bool "`organizr_role_diun_enabled`"

        ```yaml
        # Enable or disable Diun update notifications for the container created when deploying
        # Type: bool (true/false)
        organizr_role_diun_enabled: true
        ```

    ??? variable bool "`organizr_role_dns_enabled`"

        ```yaml
        # Enable or disable automatic DNS record creation for the container
        # Type: bool (true/false)
        organizr_role_dns_enabled: true
        ```

    ??? variable bool "`organizr_role_docker_controller`"

        ```yaml
        # Enable or disable Saltbox Docker Controller management for the container
        # Type: bool (true/false)
        organizr_role_docker_controller: true
        ```

    ??? variable list "`organizr_role_docker_networks_alias_custom`"

        ```yaml
        # Type: list
        organizr_role_docker_networks_alias_custom:
        ```

    ??? variable bool "`organizr_role_docker_volumes_download`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_docker_volumes_download:
        ```

    ??? variable list "`organizr_role_paths_folders_list_custom`"

        ```yaml
        # Extra directories to create
        # Type: list
        organizr_role_paths_folders_list_custom:
        ```

    ??? variable string "`organizr_role_paths_group`"

        ```yaml
        # Group for directories created by the role
        # Type: string
        organizr_role_paths_group:
        ```

    ??? variable string "`organizr_role_paths_owner`"

        ```yaml
        # Owner for directories created by the role
        # Type: string
        organizr_role_paths_owner:
        ```

    ??? variable string "`organizr_role_paths_permissions`"

        ```yaml
        # Permissions for directories created by the role
        # Type: string
        organizr_role_paths_permissions:
        ```

    ??? variable bool "`organizr_role_paths_recursive`"

        ```yaml
        # Apply owner and group recursively without changing child modes
        # Type: bool (true/false)
        organizr_role_paths_recursive:
        ```

    ??? variable list "`organizr_role_themepark_addons`"

        ```yaml
        # ThemePark addon names to enable
        # Type: list
        organizr_role_themepark_addons:
        ```

    ??? variable string "`organizr_role_themepark_app`"

        ```yaml
        # Type: string
        organizr_role_themepark_app:
        ```

    ??? variable string "`organizr_role_themepark_theme`"

        ```yaml
        # Type: string
        organizr_role_themepark_theme:
        ```

    ??? variable string "`organizr_role_traefik_api_middleware_http`"

        ```yaml
        # Type: string
        organizr_role_traefik_api_middleware_http:
        ```

    ??? variable bool "`organizr_role_traefik_autodetect_enabled`"

        ```yaml
        # Enable Traefik autodetect middleware for the container
        # Type: bool (true/false)
        organizr_role_traefik_autodetect_enabled: false
        ```

    ??? variable bool "`organizr_role_traefik_basicauth_api_enabled`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_traefik_basicauth_api_enabled:
        ```

    ??? variable bool "`organizr_role_traefik_basicauth_enabled`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_traefik_basicauth_enabled:
        ```

    ??? variable string "`organizr_role_traefik_basicauth_password`"

        ```yaml
        # Type: string
        organizr_role_traefik_basicauth_password:
        ```

    ??? variable string "`organizr_role_traefik_basicauth_username`"

        ```yaml
        # Type: string
        organizr_role_traefik_basicauth_username:
        ```

    ??? variable bool "`organizr_role_traefik_crowdsec_enabled`"

        ```yaml
        # Enable CrowdSec middleware for the container
        # Type: bool (true/false)
        organizr_role_traefik_crowdsec_enabled: false
        ```

    ??? variable bool "`organizr_role_traefik_error_pages_enabled`"

        ```yaml
        # Enable custom error pages middleware for the container
        # Type: bool (true/false)
        organizr_role_traefik_error_pages_enabled: false
        ```

    ??? variable bool "`organizr_role_traefik_gzip_enabled`"

        ```yaml
        # Enable gzip compression middleware for the container
        # Type: bool (true/false)
        organizr_role_traefik_gzip_enabled: false
        ```

    ??? variable string "`organizr_role_traefik_middleware_http`"

        ```yaml
        # Type: string
        organizr_role_traefik_middleware_http:
        ```

    ??? variable bool "`organizr_role_traefik_middleware_http_api_insecure`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_traefik_middleware_http_api_insecure:
        ```

    ??? variable bool "`organizr_role_traefik_middleware_http_insecure`"

        ```yaml
        # Type: bool (true/false)
        organizr_role_traefik_middleware_http_insecure:
        ```

    ??? variable string "`organizr_role_traefik_priority`"

        ```yaml
        # Type: string
        organizr_role_traefik_priority:
        ```

    ??? variable bool "`organizr_role_traefik_robot_enabled`"

        ```yaml
        # Enable robots.txt middleware for the container
        # Type: bool (true/false)
        organizr_role_traefik_robot_enabled: true
        ```

    ??? variable bool "`organizr_role_traefik_tailscale_enabled`"

        ```yaml
        # Enable Tailscale-specific Traefik configuration for the container
        # Type: bool (true/false)
        organizr_role_traefik_tailscale_enabled: false
        ```

    ??? variable bool "`organizr_role_traefik_wildcard_enabled`"

        ```yaml
        # Enable wildcard certificate for the container
        # Type: bool (true/false)
        organizr_role_traefik_wildcard_enabled: true
        ```

    ??? variable string "`organizr_role_web_api_http_port`"

        ```yaml
        # Type: string (quoted number)
        organizr_role_web_api_http_port:
        ```

    ??? variable string "`organizr_role_web_api_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        organizr_role_web_api_http_scheme:
        ```

    ??? variable dict "`organizr_role_web_api_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        organizr_role_web_api_http_serverstransport:
        ```

    ??? variable string "`organizr_role_web_api_port`"

        ```yaml
        # Type: string (quoted number)
        organizr_role_web_api_port:
        ```

    ??? variable string "`organizr_role_web_api_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        organizr_role_web_api_scheme:
        ```

    ??? variable dict "`organizr_role_web_api_serverstransport`"

        ```yaml
        # Type: dict/omit
        organizr_role_web_api_serverstransport:
        ```

    ??? variable list "`organizr_role_web_fqdn_override`"

        ```yaml
        # Override the Traefik fully qualified domain name (FQDN) for the container
        # Type: list
        organizr_role_web_fqdn_override:
        ```

        !!! example "Example Override"

            ```yaml
            organizr_role_web_fqdn_override:
              - "{{ traefik_host }}"
              - "organizr2.{{ user.domain }}"
              - "organizr.otherdomain.tld"
            ```

            Note: Include `{{ traefik_host }}` to preserve the default FQDN alongside your custom entries


    ??? variable string "`organizr_role_web_host_override`"

        ```yaml
        # Override the Traefik web host configuration for the container
        # Type: string
        organizr_role_web_host_override:
        ```

        !!! example "Example Override"

            ```yaml
            organizr_role_web_host_override: "Host(`{{ traefik_host }}`) || Host(`{{ 'organizr2.' + user.domain }}`)"
            ```

            Note: Use `{{ traefik_host }}` to include the default host configuration in your custom rule


    ??? variable string "`organizr_role_web_http_port`"

        ```yaml
        # Type: string (quoted number)
        organizr_role_web_http_port:
        ```

    ??? variable string "`organizr_role_web_http_scheme`"

        ```yaml
        # Type: string ("http"/"https")
        organizr_role_web_http_scheme:
        ```

    ??? variable dict "`organizr_role_web_http_serverstransport`"

        ```yaml
        # Type: dict/omit
        organizr_role_web_http_serverstransport:
        ```

    ??? variable string "`organizr_role_web_scheme`"

        ```yaml
        # URL scheme to use for web access to the container
        # Type: string ("http"/"https")
        organizr_role_web_scheme:
        ```

    ??? variable dict "`organizr_role_web_serverstransport`"

        ```yaml
        # Type: dict/omit
        organizr_role_web_serverstransport:
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
