---
layout: post
title: "Building NexusTrace"
---
Triage usually starts with the same question: is this IP, domain or hash known to be bad?
Answering it meant opening five tabs and pasting the same value into each one.

[NexusTrace](https://github.com/zswizzle00/NexusTrace) does that in one place. Paste an
indicator and it works out what it is, checks it against threat intelligence and network
sources, and shows which ones answered. It also has a URL scanner, file and e-mail triage,
and a copy of CyberChef.

It's a Flask app behind nginx and Cloudflare. Most of the work has gone into the boring
parts: rate limits, caching, and making sure a source that didn't answer isn't shown as
"clean".
