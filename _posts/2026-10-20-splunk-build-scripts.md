---
layout: post
title: "Scripts for building Splunk from scratch"
summary: "Re-runnable scripts for indexers, clusters and Universal Forwarders on Linux and Windows."
tags: [splunk, automation]
---
I've built enough Splunk environments by hand to know I'll forget a step next time. So I
wrote it down as scripts: [splunk-infra](https://github.com/zswizzle00/splunk-infra).

- `indexer/setup-indexer.sh` builds a standalone indexer, a cluster manager or a cluster peer.
- `forwarder/deploy-universal-forwarder.sh` installs a Universal Forwarder on Linux.
- `forwarder/Deploy-UniversalForwarder.ps1` does the same on Windows.

Two rules made them much nicer to live with:

1. **Re-runnable.** Running a script twice gives the same result as running it once, so
   fixing a typo means editing the command and running it again.
2. **Settings go in their own app.** Everything is written to a dedicated `org_*` app
   instead of `etc/system/local`, so it's obvious what the scripts changed and easy to
   remove.

Build order is indexers first (one standalone, or a manager followed by its peers), then
forwarders pointed at them.
