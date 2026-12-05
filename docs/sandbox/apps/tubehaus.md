---
icon: material/docker
title: TubeHaus
hide:
  - tags
tags:
  - tubehaus
  - youtube
saltbox_automation:
  app_links:
    - name: Manual
      url: https://github.com/biolend83/tubehaus#readme
      type: documentation
      purpose: manual
    - name: Versions
      url: https://github.com/biolend83/tubehaus/pkgs/container/tubehaus
      type: docker
      purpose: release
    - name: Community
      url: https://discord.gg/GX88xUZMgm
      type: community
      purpose: community
  project_description:
    name: TubeHaus
    summary: a private, self-hosted YouTube client with a web UI and a server that talks to YouTube for you, with no Google account and no tracking.
    link: https://github.com/biolend83/tubehaus
---

<!-- BEGIN SALTBOX MANAGED OVERVIEW SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
# TubeHaus

## Overview

[TubeHaus](https://github.com/biolend83/tubehaus) is a private, self-hosted YouTube client with a web UI and a server that talks to YouTube for you, with no Google account and no tracking.

<div class="grid grid--buttons" markdown data-search-exclude>

[:fontawesome-solid-book-open:**Manual**](https://github.com/biolend83/tubehaus#readme){ .md-button .md-button--stretch }

[:fontawesome-brands-docker:**Versions**](https://github.com/biolend83/tubehaus/pkgs/container/tubehaus){ .md-button .md-button--stretch }

[:fontawesome-solid-comments:**Community**](https://discord.gg/GX88xUZMgm){ .md-button .md-button--stretch }

</div>

---
<!-- END SALTBOX MANAGED OVERVIEW SECTION -->

## Deployment

```shell
sb install sandbox-tubehaus
```

This deploys two containers: `tubehaus` (the web app, behind Traefik) and `tubehaus-server` (the API and YouTube access).

<!-- BEGIN SALTBOX MANAGED VARIABLES SECTION -->
<!-- This section is managed by sb-docs - DO NOT EDIT MANUALLY -->
<!-- END SALTBOX MANAGED VARIABLES SECTION -->

## Usage

Open `https://tubehaus.yourdomain.com`.

By default sign-in is left to the Saltbox SSO middleware (Authelia) and TubeHaus does not ask again, so everyone who passes SSO shares one library. TubeHaus does not use a Google account; subscriptions and history can be imported once under **Settings** -> **My data** -> **Import from file** (Google Takeout, Invidious, NewPipe, FreeTube and OPML are supported).

For a library per person, or to use the native apps, which cannot get through SSO, turn on TubeHaus accounts and remove the SSO middleware:

```yaml
tubehaus_role_auth: "accounts"
tubehaus_role_traefik_sso_middleware: ""
```

Valid values for `tubehaus_role_auth` are `none` (default), `auto`, `basic` and `accounts`. See the [TubeHaus documentation](https://github.com/biolend83/tubehaus#readme) for what each one does and for the settings page.
