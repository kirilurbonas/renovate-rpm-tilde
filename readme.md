# Renovate: RPM versions with a tilde are compared as equal

## Current behavior

`manifest.json` pins `avahi` to `0.9~rc2-2.el10`.
CentOS Stream 10 BaseOS has `0.9~rc2-2.el10` through `0.9~rc2-7.el10`.
Renovate's `rpm` versioning treats all of them as equal, so no update is proposed (`"updates": []`).

Reported in https://github.com/renovatebot/renovate/discussions/48388.

## Expected behavior

`rpmdev-vercmp 0.9~rc2-7.el10 0.9~rc2-2.el10` says the first is newer, so Renovate should propose `0.9~rc2-7.el10`.

## Link to the Renovate fix

<!-- PR link to be added -->
