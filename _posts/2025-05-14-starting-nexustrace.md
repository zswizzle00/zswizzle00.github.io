---
layout: post
title: "Starting NexusTrace"
summary: "Five tabs for every IP address was getting old, so I started building one tool to check them all."
tags: [nexustrace, threat-intel]
---
Most triage starts with the same question: is this IP, domain or hash known to be bad?
Answering it meant opening AbuseIPDB, VirusTotal, a WHOIS lookup, a geolocation site and
whatever else I remembered, then pasting the same value into each one.

So I started [NexusTrace](https://github.com/zswizzle00/NexusTrace). Paste an indicator
and it works out what it is, sends it to the sources that understand that kind of
indicator, and puts the answers side by side.

## What the first version does

- Detects whether the input is an IP address, domain, URL or file hash.
- Queries the matching threat intelligence and network sources at the same time.
- Shows each source's verdict, plus location and network owner for IP addresses.

## What I care about getting right

The hard part isn't calling APIs, it's being honest about the results. A source that timed
out or has no key configured must not look the same as a source that said "clean". Every
card says which source answered, and the ones that didn't are listed separately.

It's a Flask app, and it will get a proper write-up once it settles down.
