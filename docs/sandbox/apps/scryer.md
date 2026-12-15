---
icon: material/docker
hide:
  - tags
tags:
  - scryer
  - media
  - automation
saltbox_automation:
  app_links:
    - name: Manual
      url: https://www.scryer.media/scryer/docs/
      type: documentation
      purpose: manual
    - name: Versions
      url: https://github.com/scryer-media/scryer/pkgs/container/scryer
      type: docker
      purpose: release
    - name: Community
      url: https://discord.gg/SQmtZTanqm
      type: discord
      purpose: community
  project_description:
    name: Scryer
    summary: |-
      a self-hosted media management application for movies, TV series, and anime.
    link: https://www.scryer.media/scryer
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# Scryer

## Overview

[Scryer](https://www.scryer.media/scryer) is a self-hosted media management application for movies, TV series, and anime.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://www.scryer.media/scryer/docs/){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://github.com/scryer-media/scryer/pkgs/container/scryer){ .md-button .md-button--stretch }

[:fontawesome-brands-discord:**Community**](https://discord.gg/SQmtZTanqm){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-scryer
```

## Usage

Visit <https://scryer.iYOUR_DOMAIN_NAMEi>.

The role places Scryer behind Authelia by default. Scryer's own login is off on a fresh install; see the upstream [first-run setup](https://www.scryer.media/scryer/docs/installation/) if you want to enable it as well.

Saltbox mounts `/mnt` into the container, so libraries and download folders use the same `/mnt/unionfs/...` paths as the other Saltbox apps and imports can hardlink.
