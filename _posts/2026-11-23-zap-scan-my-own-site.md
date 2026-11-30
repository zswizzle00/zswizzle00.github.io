---
layout: post
title: "Pointing OWASP ZAP at my own site"
summary: "A wildcard CORS header, a CSP with gaps and an outdated library hiding inside CyberChef."
tags: [nexustrace, appsec]
---
NexusTrace is public, so I ran an OWASP ZAP scan against it, the same way I'd test
anyone else's app. It found three things worth fixing.

## 1. A wildcard CORS header

nginx was adding `Access-Control-Allow-Origin: *` to static files. Nothing needed it, and
it meant any website could read those responses from a visitor's browser. I removed the
headers instead of trying to scope them.

## 2. A Content Security Policy with gaps

The CSP was missing `object-src 'none'` and `base-uri 'self'`. Both are cheap to add and
close off plugin content and `<base>` tag tricks.

The catch was CyberChef, which I host inside NexusTrace. It needs `unsafe-eval` and web
workers from `blob:` URLs to work at all. Rather than weaken the policy for the whole
site, those routes get their own policy, and a test makes sure the rest of the site never
gets `unsafe-eval`.

## 3. An outdated library inside CyberChef

The bundled CyberChef shipped an old version of moment.js with known issues. Upgrading
CyberChef pulled in a fixed version.

## The part that tripped me up

After deploying, the rescan still flagged the old file. Cloudflare had cached it, and the
filename didn't change between versions. Purging those URLs from the cache fixed it, and
"purge after upgrading CyberChef" is now in my notes.
