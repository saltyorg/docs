---
icon: material/docker
hide:
  - tags
tags:
  - varken
  - monitoring
  - analytics
saltbox_automation:
  app_links:
    - name: Manual
      url:
      type: documentation
      purpose: manual
    - name: Versions
      url: https://ghcr.io/thezak48/varken
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
     name: Varken
     summary: |-
        a standalone application to aggregate data from the Plex ecosystem into InfluxDB using Grafana for a frontend.
     link: https://github.com/thezak48/Varken
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Varken

## Overview

[Varken](https://github.com/thezak48/Varken) is a standalone application to aggregate data from the Plex ecosystem into InfluxDB using Grafana for a frontend.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://ghcr.io/thezak48/varken){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-varken
```

## Usage

Visit <https://grafana.iYOUR_DOMAIN_NAMEi>.

1. Run the Saltbox varken role to install varken/influxdb/telegraf/grafana:

    ```shell
    sb install sandbox-varken
    ```

2. Add your Maxmind API key to varken.ini:

    ```shell
    nano /opt/varken/varken.ini
    ```

3. Restart Varken:

    ```shell
    docker restart varken
    ```

4. Visit grafana <https://grafana.iYOUR_DOMAIN_NAMEi>

      - The configured username/password are taken from your Saltbox [`accounts.yml`](../../saltbox/install/install.md#step-2-configuration) file located in `/srv/git/saltbox/accounts.yml`

5. Add data source InfluxDB named InfluxDB:

      1. **HTTP**: URL = `http://influxdb:8086`

      2. **InfluxDB Details**: Database = varken

      3. Save & Test

6. Add data source InfluxDB named Telegraf:

      1. **HTTP**: URL = `http://influxdb:8086`

      2. **InfluxDB Details**: Database = telegraf

      3. Save & Test

7. You can find an example dashboard [here](https://raw.githubusercontent.com/thezak48/Varken/develop/dashboard_overseerr.json) which can be uploaded or pasted into Grafana to import.

- For app specific instructions refer to the [grafana role](../../apps/grafana.md) and the upstream documentation

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
## Role Defaults

Variables can be customized using the [Inventory](/saltbox/inventory/index.md#overriding-variables){ data-preview }. <span title="View override specifics for this role" markdown>(1)</span>
{ .annotate .sb-annotated }

1.  !!! example "Example override"

        ```yaml
        varken_name: "custom_value"
        ```

=== "General"

    ??? variable string "`varken_name`"

        ```yaml
        # Type: string
        varken_name: varken
        ```

    ??? variable string "`varken_role_paths_folder`"

        ```yaml
        # Type: string
        varken_role_paths_folder: "{{ varken_name }}"
        ```

    ??? variable string "`varken_role_paths_location`"

        ```yaml
        # Type: string
        varken_role_paths_location: "{{ server_appdata_path }}/{{ varken_role_paths_folder }}"
        ```

    ??? variable string "`varken_role_ombi_db`"

        ```yaml
        # Type: string
        varken_role_ombi_db: "{{ lookup('role_var', '_paths_location', role='ombi') }}/OmbiSettings.db"
        ```

    ??? variable string "`varken_role_radarr_config`"

        ```yaml
        # Type: string
        varken_role_radarr_config: "{{ lookup('role_var', '_paths_location', role='radarr') }}/config.xml"
        ```

    ??? variable string "`varken_role_sonarr_config`"

        ```yaml
        # Type: string
        varken_role_sonarr_config: "{{ lookup('role_var', '_paths_location', role='sonarr') }}/config.xml"
        ```

    ??? variable string "`varken_role_tautulli_config`"

        ```yaml
        # Type: string
        varken_role_tautulli_config: "{{ lookup('role_var', '_paths_location', role='tautulli') }}/config.ini"
        ```

    ??? variable string "`varken_role_tautulli_api_key`"

        ```yaml
        # Type: string
        varken_role_tautulli_api_key: "{{ lookup('ini', 'api_key section=General file=' ~ lookup('role_var', '_tautulli_config', role='varken'))
                                       if varken_tautulli_config_stat.stat.exists
                                       else '' }}"
        ```

    ??? variable string "`varken_role_maxmind_license_key`"

        ```yaml
        # Required to download the GeoLite2 database used by Varken's Tautulli integration.
        # Type: string
        varken_role_maxmind_license_key: ""
        ```
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
