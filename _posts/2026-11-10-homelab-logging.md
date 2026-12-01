---
layout: post
title: "Getting the homelab into Splunk"
summary: "Every host, the router and Cloudflare in one place, and two things I learned on the way."
tags: [splunk, homelab]
---
I finally pointed everything at one Splunk instance: the Proxmox containers, the Unraid
box, the router and Cloudflare's logs for the public sites.

Two lessons so far:

1. **Check the timestamps.** Splunk tried to find a time inside each log message, so a line
   that quoted an old time got filed hours in the past. Telling it to trust the journal's
   own time fixed it.
2. **Alert on the collector, not just the data.** A poller that silently stops looks exactly
   like a quiet week. Every collector now has an alert for when it stops reporting.

## Getting the alerts to my phone

_Edit: swapped out a token I should not have pasted._

Splunk's email alerts were never going to get read, so every alert now posts to a small
[ntfy](https://ntfy.sh) server I run, and the ntfy app on my phone does the rest. Splunk's
webhook action is enough, with the access token passed in the URL:

```ini
[Unraid - container down]
search = index=unraid sourcetype=unraid:docker state!=running
cron_schedule = */5 * * * *
action.webhook = 1
action.webhook.param.url = https://ntfy.home.arpa/alerts?auth=<token>
```

Urgent things (a container down, a disk failing) go out at high priority so they make a
sound. Everything else is quiet and waits until I look.
