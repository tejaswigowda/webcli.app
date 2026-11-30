---
slug: tool-video-webCLI
title: "video webCLI"
status: published
noindex: true
kind: tool
id: "video-webCLI"
version: "0.2.0"
live: "https://video.webcli.app/"
repo: "https://github.com/tejaswigowda/video-webCLI"
licence: "GPL-3.0-only"
agent: true
boundary: "A local-first iMovie-style editor that records, trims, captions and exports video without uploading it."
measured: partial
details: |
  {
    "thumb": {
      "src": "shots/thumbs/video.jpg",
      "alt": "video-webCLI: media library, preview, timeline and export controls."
    },
    "group": "video-audio",
    "line": {
      "in": "screen, camera, microphone or existing video clips",
      "out": "an edited MP4 with mixed audio and optional burned or selectable captions",
      "not": {
        "tool": "ffmpeg",
        "why": "records and assembles an editing timeline; ffmpeg transforms media files you already have"
      }
    },
    "state": "early",
    "limits": "Capture is an explicit browser permission. Export determinism is not guaranteed across browser builds or hardware. The URL run exports the current OTIO project only and never starts capture.",
    "gates": null,
    "egress": "none",
    "fetches": [],
    "fetches_optional": [],
    "deterministic": "unverified",
    "params": [
      {"name": "run", "kind": "enum", "required": true, "description": "Use project to return the current in-browser OTIO timeline. Unsupported operations return an explicit error."}
    ],
    "result": {
      "handle": "timeline.otio",
      "shape": "application/json OTIO project artifact; media sources are references rather than embedded bytes"
    },
    "testids": ["media-input", "start-button", "stop-button", "preview", "timeline-clips", "export-mp4", "URL run exports project without capture"],
    "source_status": "public",
    "kind": "artifact"
  }
---

Index source for video.
