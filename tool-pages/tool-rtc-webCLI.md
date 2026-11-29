---
slug: tool-rtc-webCLI
title: "rtc webCLI"
status: published
noindex: true
kind: tool
id: "rtc-webCLI"
version: "0.3.1"
live: "https://tejaswigowda.com/rtc-webCLI/"
repo: "https://github.com/tejaswigowda/rtc-webCLI"
licence: "GPL-3.0-only"
agent: true
boundary: "A call has to send. The URL run creates an invite only: it does not join, acquire media, or contact relays or STUN."
measured: partial
details: |
  {
    "name": "rtc",
    "group": "calls",
    "line": {
      "in": "an invite link, plus camera, microphone or screen when you choose to share them",
      "out": "a live peer-to-peer call; no file or artifact",
      "not": {
        "tool": "chess",
        "why": "exchanges signed game moves and offers; rtc sends live media between participants"
      }
    },
    "state": "early",
    "limits": "v0.3.1 (protocol 3) has not yet been run on real devices. The latest recorded device run was on v0.2.0: two runs passed and one failed on one home Wi-Fi network.",
    "gates": null,
    "egress": "user-initiated media to peers; signaling through relays and STUN",
    "fetches": [
      "relays:public-nostr",
      "stun:stun.cloudflare.com"
    ],
    "fetches_optional": [],
    "deterministic": "unverified",
    "params": [
      {"name": "run", "kind": "enum", "required": true, "description": "Use invite to create a creator invite locally. Unsupported operations return an explicit error."}
    ],
    "result": {
      "handle": "rtc-invite.txt",
      "shape": "text/plain invite URL artifact; window.__webcli_result with roomJoined=false and mediaAcquired=false"
    },
    "testids": ["RTC URL run creates a text invite artifact", "RTC URL run makes no relay or STUN connection", "Unsupported RTC URL runs fail without joining"],
    "source_status": "public"
  }
---

Index source for rtc.
