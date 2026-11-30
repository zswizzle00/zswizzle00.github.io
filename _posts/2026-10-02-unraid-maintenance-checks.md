---
layout: post
title: "Report-only maintenance checks for Unraid"
summary: "Health, updates, backups, cleanup and a media-library scan, sent as one notification and never changing anything."
tags: [homelab, unraid]
---
Unraid does a lot well, but it doesn't tell you much until something has already gone
wrong. I wanted one notification a day that said "everything is fine" or listed exactly
what wasn't.

The result is [unraid](https://github.com/zswizzle00/unraid), a set of bash scripts run
by the User Scripts plugin:

| Check | Covers |
|---|---|
| Health | Array and disk status, SMART warnings, temperatures, fill levels, parity check age, unhealthy containers |
| Updates | Unraid OS, plugins and container images |
| Backups | Age of the newest appdata and flash backups |
| Cleanup | Dangling images, long-stopped containers, orphaned appdata folders |
| Media scan | Files that force a transcode, unreadable or zero-byte files, leftovers from downloads |

## Report only, on purpose

None of the checks change or delete anything. A script that "helpfully" cleans up appdata
is one bad match away from deleting a container's whole config. These scripts tell me what
they found and I decide.

The media scan reads every file, so it runs weekly instead of daily.
