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
