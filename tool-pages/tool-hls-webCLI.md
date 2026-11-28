---
slug: tool-hls-webCLI
title: "hls webCLI"
status: published
noindex: true
kind: tool
id: "hls-webCLI"
version: "unversioned"
live: "https://hls.webcli.app/"
repo: "https://github.com/tejaswigowda/hls-webCLI"
licence: "GPL-3.0"
agent: true
boundary: "Your video is processed locally. GitHub reads reveal only the repository; media is sent only after explicit Publish."
measured: partial
details: |
  {
    "group": "video-audio",
    "line": {
      "in": "an MP4 and the git repository it should live in",
      "out": "a versioned adaptive-streaming release (ladder, segments, playlists) committed and tagged name/vN",
      "not": {
        "tool": "ffmpeg",
        "why": "does general transforms and keeps nothing; this one does exactly one thing"
      }
    },
    "state": "working",
    "limits": "URL runs only list repositories with GET requests. Preparing remains local; publishing still requires explicit confirmation. Upload preparation accepts H.264 and refuses variable-frame-rate or rotated files.",
    "gates": "https://github.com/tejaswigowda/hls-webCLI#tests-and-gates",
    "egress": "user-initiated",
    "fetches": null,
    "fetches_optional": [],
    "deterministic": "unverified",
    "params": [
      {
        "name": "run",
        "required": true,
        "repeatable": false,
        "values": ["library"],
        "description": "List the repository's HLS streams without writing."
      },
      {
        "name": "repo",
        "required": true,
        "repeatable": false,
        "description": "GitHub repository URL or owner/name shorthand."
      }
    ],
    "result": {
      "handle": "window.__webcli_result",
      "shape": "{ ok, op: 'library', artifact: { mime: 'application/json', name, size, dataUrl } | null, error: string | null, meta: { tool, repo, branch, commit, streamCount, truncated } }"
    },
    "testids": ["library-status", "library-result", "ledger"],
    "source_status": "public",
    "kind": "artifact"
  }
---

Index source for hls.
