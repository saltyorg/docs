---
icon: material/docker
hide:
  - tags
tags:
  - silo
  - media
  - streaming
  - transcoding
saltbox_automation:
  app_links:
    - name: Manual
      url: https://siloserver.org/docs
      type: documentation
      purpose: manual
    - name: Releases
      url: https://github.com/Silo-Server/silo-server/pkgs/container/silo-server
      type: github
      purpose: release
    - name: Community
      url: https://discord.gg/4RxuUQAEnW
      type: discord
      purpose: community
  project_description:
    name: Silo
    summary: |-
      a self-hosted media server for movies, shows, music, and books with direct play, transcoding, and optional Jellyfin-compatible client support.
    link: https://siloserver.org
    categories:
      - Content Delivery Apps > Media Server
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Silo

## Overview

[Silo](https://siloserver.org) is a self-hosted media server for movies, shows, music, and books with direct play, transcoding, and optional Jellyfin-compatible client support.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://siloserver.org/docs){ .md-button .md-button--stretch }

[:fontawesome-brands-github:**Releases**](https://github.com/Silo-Server/silo-server/pkgs/container/silo-server){ .md-button .md-button--stretch }

[:fontawesome-brands-discord:**Community**](https://discord.gg/4RxuUQAEnW){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Pre-deployment

??? warning "Migrating from the multi-container role"

    Earlier versions of this role ran PostgreSQL and Redis in separate `silo-postgres` and `silo-redis` containers. The role now deploys Silo's single-container image, which bundles both and keeps its data in `/opt/silo/config`. `sb install sandbox-silo` refuses to run on an install that still uses the old layout.

    1. Check `silo_role_database_url` in your inventory.

        - If it points at the old `silo-postgres` container, remove it. Silo now uses the database bundled in the image.

        - If it points at an external PostgreSQL database, keep it. The migration then links only the `plugins`, `artwork` and `compat` folders into `/opt/silo/config`, and Silo keeps using that database.

    1. Run the migration.

        ```shell
        sb install sandbox-silo-migrate
        ```

        This stops Silo, copies the PostgreSQL cluster into `/opt/silo/config` using Silo's own migration script, links the `plugins`, `artwork` and `compat` folders, deploys Silo and compares the number of users, media items and watch history entries with the old database. The `silo-postgres` and `silo-redis` containers are removed once this succeeds. With an external database, it only links the folders and removes `silo-redis`.

    1. Once Silo works, delete the old `postgres`, `redis`, `plugins`, `artwork` and `compat` folders in `/opt/silo`. The migration leaves them untouched.

## Deployment

```shell
sb install sandbox-silo
```

```shell
sb install sandbox-silo-migrate # (1)!
```

1.  This optional tag migrates an install from the multi-container role and deploys Silo. See [Pre-deployment](#pre-deployment).

## Usage

Visit <https://silo.iYOUR_DOMAIN_NAMEi>.

Configure libraries against the usual `/mnt/unionfs/...` paths in the admin UI.

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
