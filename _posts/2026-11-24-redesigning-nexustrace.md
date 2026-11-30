---
layout: post
title: "Redesigning NexusTrace"
summary: "The UI worked, but it didn't look like something you'd trust. Here's what changed."
tags: [nexustrace, design]
---
NexusTrace had grown one feature at a time, and it showed. Twelve links in the header, a
three-level menu, pages that each started at a slightly different left edge, and a blue
stripe on every panel.

I looked at how tools like VirusTotal, urlscan.io and Shodan lay things out and settled on
a few rules:

- **One column.** Header, content and footer share the same edges on every page and every
  screen size. I checked it by measuring element positions in a headless browser, not by
  eye.
- **Search everywhere.** There's a search box in the header on every page, and `/` jumps
  to it.
- **One menu.** Every tool sits in a single grouped Tools menu instead of a row of links.
- **Results first.** The result page lost its extra heading and second search box. For IP
  addresses, location and network details now sit in a column next to the findings.
- **Quieter styling.** No all-caps labels, no stripes, normal-sized inputs and buttons.

Before merging I tagged the old layout in git, so going back is one command if I ever
change my mind.
