---
hide:
  - tags
tags:
  - dependencies
  - install
---

# Dependencies

!!! warning
    This is a reference discussing an aspect of the [install process](../saltbox/install/install.md#step-1-dependencies).
    If you are looking for the steps to follow to install, they are [here](../saltbox/install/install.md).

If you want to examine the install script before running it:

```shell
curl -sL https://install.saltbox.dev | more
```

The script is [`install/install.sh`](https://github.com/saltyorg/sb-rust/blob/main/install/install.sh) in the sb repository. It runs as root on a fresh Ubuntu 24.04 or 26.04 server and stops if `/srv/git/saltbox` already exists.

This script will:

1. check that it runs as root on a supported Ubuntu release and x86_64
2. look up the latest sb release
3. download the `sb` binary and check it against the release's SHA-256 digest, its size and type, and the version it reports
4. install it as `/usr/local/bin/sb`
5. run `sb setup`, which:
    1. resets apt's repository list to Ubuntu's own: every other entry in `/etc/apt/sources.list.d` (Docker's, a GPU vendor's) is removed, after a backup under `/var/backups/sb`
    2. installs the system packages Saltbox needs (`git`, `curl`, Python build tools and others)
    3. sets the system locale to `en_US.UTF-8`
    4. clones the Saltbox repo to `/srv/git/saltbox` and copies its default configuration files
    5. installs the Python runtime and Ansible that Saltbox uses

At the end of this you will have a local copy of the Saltbox repo, and all the things that Saltbox relies on to install will be available.

To use a different Saltbox branch, add `-b <branch>`:

```shell
curl -sL https://install.saltbox.dev | sudo -H bash -s -- -b develop
```

Go [back to the install process](../saltbox/install/install.md#step-1-dependencies).
