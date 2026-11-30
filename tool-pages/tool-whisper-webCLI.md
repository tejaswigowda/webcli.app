---
slug: tool-whisper-webCLI
title: "whisper webCLI"
status: published
noindex: true
kind: tool
id: "whisper-webCLI"
version: "0.1.0"
live: "https://tejaswigowda.com/whisper-webCLI/"
repo: "https://github.com/tejaswigowda/whisper-webCLI"
licence: "GPL-3.0"
agent: true
boundary: "No uploads, no servers. All processing happens locally in your browser using Transformers.js and ONNX models."
measured: partial
details: |
  {
    "thumb": {
      "src": "shots/thumbs/whisper.jpg",
      "alt": "whisper-webCLI: audio transcription and subtitle controls."
    },
    "group": "video-audio",
    "line": {
      "in": "an audio or video file from your device",
      "out": "a transcript as text, SRT or WebVTT",
      "not": {
        "tool": "dub",
        "why": "goes the other way, from subtitles to speech"
      }
    },
    "state": "early",
    "limits": "No gate table yet. URL runs require a separately selected local file and may download the Whisper model on first use.",
    "gates": null,
    "egress": "media stays local; model and static assets may be downloaded",
    "fetches": [
      "code:cdnjs",
      "code:jsdelivr",
      "weights:huggingface"
    ],
    "fetches_optional": [],
    "deterministic": "unverified",
    "params": [
      {"name": "run", "kind": "enum", "required": true, "description": "Use transcribe to wait for a separately selected local file and publish a transcript artifact."},
      {"name": "model", "kind": "enum", "required": false, "description": "tiny, base, small, or medium; defaults to tiny."},
      {"name": "language", "kind": "enum", "required": false, "description": "auto or a supported language code; defaults to auto."},
      {"name": "translate", "kind": "boolean", "required": false, "description": "Set 1 or true to translate to English."},
      {"name": "format", "kind": "enum", "required": false, "description": "txt, srt, or vtt; defaults to txt."}
    ],
    "result": {
      "handle": "transcript.txt",
      "shape": "text, SRT or WebVTT artifact; window.__webcli_result with local-file metadata"
    },
    "testids": ["URL run waits for local file", "URL run publishes text/SRT/VTT result", "Unsupported URL operations fail explicitly"],
    "source_status": "public",
    "kind": "artifact"
  }
---

Index source for whisper.
