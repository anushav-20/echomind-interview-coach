# Architecture

This document explains how EchoMind is put together. The [README](../README.md) gives the overview.

## 1. Goals

- Make delivery quality measurable from a single recording.
- Keep everything local and key-free.
- Keep scoring logic transparent.

## 2. Modules

```
echomind-interview-coach/
├── backend/
│   ├── utils/
│   │   └── analyzer.py           # Fillers, hedging, pace, confidence
│   ├── app.py                    # Flask app, routes, Whisper call
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── App.jsx               # Recorder and feedback UI
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    └── vite.config.js
```

## 3. Flow

```mermaid
flowchart LR
    R([Record answer in browser]) --> U[Upload webm blob]
    U --> W[Whisper base model<br/>transcript]
    W --> A[analyzer.py<br/>fillers, hedges, pace]
    A --> S[Confidence score]
    S --> F([Plain-language feedback])
```

1. The React frontend records the answer and uploads it as a webm audio blob.
2. The Flask backend runs the audio through Whisper's `base` model to get a transcript.
3. `utils/analyzer.py` scans the transcript for filler words and hedging phrases with word-boundary regexes and computes speaking pace from word count and duration.
4. A confidence score is derived by penalising a high filler rate, excessive hedging and answers that are too short.

## 4. Design notes

- Filler and hedge counting uses word-boundary regexes so "like" inside another word is not counted.
- The confidence score is a penalty formula over filler rate, hedging and answer length, not a learned model.

## 5. Known limitations

- English only (Whisper `base`).
- Pace uses the uploaded audio duration, so long silences lower it.
- The score is a heuristic, not validated against human coaches.
