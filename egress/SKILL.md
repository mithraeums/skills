---
name: egress
description: >
  Find every place a project talks to the network and say which ones happen on their own:
  update checks, analytics, crash reports, fonts or scripts from a CDN, a default endpoint
  nobody chose. Reports each call with where it goes, what it sends, when it fires and how to
  turn it off, so a "no telemetry" claim is checked, not hoped. Use before a release, when a
  README or site promises privacy, or when the user asks "does this phone home / any
  telemetry / what does it send". Host-agnostic.
  Trigger: /egress, "telemetry", "phone home", "what does it send", "network calls", "privacy check".
---

# egress: every call out, accounted for

## What this is
An audit, not a fix. It lists each way the program reaches another machine and sorts them by
who asked for it. The result backs or breaks a privacy claim with file:line, never a vibe.

## 1. Find the calls
Search the source, build files and shipped pages for every way out:
- URLs and hosts: `https?://`, `wss?://`, bare domains in strings and config defaults
- clients: `curl`, `wget`, `fetch(`, `XMLHttpRequest`, `sendBeacon`, `EventSource`, `WebSocket`,
  `requests`, `urllib`, `http.client`, `net/http`, `reqwest`, `socket(`, `connect(`, `getaddrinfo`
- known trackers: analytics, gtag, segment, sentry, posthog, plausible, mixpanel, amplitude,
  datadog, bugsnag, crashlytics
- pages: `<script src>`, `<link href>`, `@import`, web fonts, images from other hosts, the CSP
- processes the program starts that go online (a package manager, a git fetch, an installer)
- the server side too, if there is one: what it logs (IPs, user agents, access logs), how long

## 2. Classify each one
- **asked**: the user did something that needs it (a model they picked, a sign-in, a download)
- **automatic**: fires with no action (update check, heartbeat, prefetch, crash upload)
- **third party**: lands on a host the project does not run (CDN, analytics, font service)
For each: destination, what it carries (ids, versions, paths, content), when it fires, the
switch that stops it (flag, env var, config key), and whether the docs say so.

## 3. Verdict
```
EGRESS: <project> <version>
asked      api.provider.com    the model the user picked        docs: yes
automatic  api.github.com      daily release check, no id       off: update_check=0   docs: yes
third      fonts.example.com   page font on every load          off: none             docs: no   <- finding
claim "no telemetry": holds | breaks at <file:line>
```

## Rules
- An automatic call the docs do not mention is a finding, however harmless it looks.
- Read what is sent, not just where: a version string, a machine id or a path is data.
- Say plainly what could not be checked (a minified bundle, a binary dependency).
- Report only; changing the code or the claim is the user's call.

## Notes
Pairs with `ship` (run it as a gate before a tag) and `sync` (fix every copy of the claim).
