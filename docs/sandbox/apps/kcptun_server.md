---
icon: material/docker
title: kcptun Server
status: draft2
hide:
  - tags
tags:
  - kcptun-server
  - tunnel
  - networking
saltbox_automation:
  sections:
    inventory: false
  app_links:
    - name: Manual
      url: https://github.com/xtaci/kcptun
      type: documentation
      purpose: manual
    - name: Versions
      url: https://hub.docker.com/r/horjulf/kcptun/tags
      type: docker
      purpose: release
    - name: Community
      url:
      type: community
      purpose: community
  project_description:
    name: kcptun Server
    summary: |-
      a Stable & Secure Tunnel based on KCP with N:M multiplexing and FEC.
    link: https://github.com/xtaci/kcptun
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# kcptun Server

## Overview

[kcptun Server](https://github.com/xtaci/kcptun) is a Stable & Secure Tunnel based on KCP with N:M multiplexing and FEC.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://github.com/xtaci/kcptun){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://hub.docker.com/r/horjulf/kcptun/tags){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-kcptun-server
```

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- END SALTBOX MANAGED VARIABLES SECTION -->
