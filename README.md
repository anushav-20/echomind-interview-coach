# EchoMind — AI Mock Interview Coach

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Whisper](https://img.shields.io/badge/Whisper-412991?logo=openai&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

EchoMind records a spoken answer to a behavioral interview question, transcribes it with OpenAI's Whisper speech-recognition model, and analyzes the delivery: filler-word frequency, speaking pace, hedging language and an overall confidence score. It then turns those signals into plain-language feedback.

> **Stack:** Python · OpenAI Whisper (runs locally) · Flask · React · Vite · MediaRecorder API

---

## Contents

- [Why I built this](#why-i-built-this)
- [Screenshots](#screenshots)
- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [API](#api)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [Testing](#testing)
- [Security](#security)
- [Deployment](#deployment)
- [Configuration](#configuration)
- [Extending the project](#extending-the-project)
- [Future improvements](#future-improvements)
- [Further documentation](#further-documentation)

---

## Why I built this

The problem this project addresses, and the approach it takes:

- **Local and private:** Whisper runs on your machine, so no audio goes to a third-party API and no key is needed.
- **Concrete signals:** filler words, words per minute and hedging phrases are counted, not guessed.
- **Explainable score:** the confidence score is a transparent penalty formula you can read in `utils/analyzer.py`.

## Screenshots

No screenshots have been added yet. The app needs microphone permission, so the quickest way to see it is [Quick start](#quick-start).

## Features

| Area | What it does |
| --- | --- |
| **Recording** | In-browser audio recording with the native MediaRecorder API, no plugins required |
| **Transcription** | Speech-to-text with Whisper's `base` model, running locally with no API key |
| **Filler words** | Detects um, uh, like, you know and more using word-boundary regex matching |
| **Pace** | Speaking pace in words per minute from word count and audio duration |
| **Hedging** | Detects hedging language (I think, maybe, I guess) that can undercut perceived confidence |
| **Feedback** | Plain-language feedback generated from the combined signals |

## How it works

One recorded answer becomes a transcript and a set of delivery metrics.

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

## Quick start

Requires **Python 3**, **Node.js** and **ffmpeg** (Whisper needs it).

```bash
# ffmpeg:  sudo apt install ffmpeg   |   brew install ffmpeg
```

### Backend

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Server runs on `http://localhost:5000`. The first request downloads the Whisper model.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

App runs on `http://localhost:5173` (the browser asks for microphone permission).

## API

Base URL `http://localhost:5000`.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/questions` | List of practice interview questions |
| POST | `/api/evaluate-answer` | Multipart form with an audio file. Returns the transcript and the delivery analysis |
| GET | `/api/health` | Health check |

## Scripts

| Command | Description |
| --- | --- |
| `python app.py` (in `backend/`) | Start the Flask API on port 5000 |
| `npm run dev` (in `frontend/`) | Start the Vite dev server with hot reload on port 5173 |
| `npm run build` (in `frontend/`) | Production build of the frontend into `frontend/dist/` |
| `npm run preview` (in `frontend/`) | Serve the production build locally |

## Project structure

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

## Architecture

- `utils/analyzer.py` is pure text analysis with no Flask or Whisper imports, so it can be tested with plain strings.
- `app.py` owns transcription and HTTP; it passes the transcript and duration to the analyzer.
- Uploads are limited to 25 MB (`MAX_CONTENT_LENGTH`).

More detail in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Testing

There are **no automated tests yet**. The project was checked by running it and exercising the endpoints by hand. `utils/analyzer.py` is kept free of Flask code so it can be unit tested directly with pytest; adding that test suite is the first item under [Future improvements](#future-improvements).

## Security

This project is a portfolio demo. What the code does and does not do:

- There is **no authentication**: every endpoint is open to anyone who can reach the server. It is a local demo, not a hardened service.
- `app.run(debug=True)` is used, which exposes the Werkzeug debugger. Never run it that way on a reachable host; use a production WSGI server instead.
- CORS is enabled for all origins (`CORS(app)`).
- Uploads are capped at **25 MB** with `MAX_CONTENT_LENGTH`.
- Audio is processed on the server running the app and is not sent to any third-party service.

## Deployment

Not deployed anywhere. It runs locally with the Flask development server and the Vite dev server (see [Quick start](#quick-start)). For a real deployment I would serve the API with a production WSGI server (for example gunicorn) behind a reverse proxy, build the frontend with `npm run build`, set an explicit CORS allow-list, turn off debug mode and add authentication. Whisper also needs `ffmpeg` and noticeable CPU or GPU time, so size the host accordingly.

## Configuration

There are no environment variables. The Whisper model size is chosen in `backend/app.py` (`base`), the upload limit is 25 MB and the API port is 5000.

## Extending the project

- **New filler or hedge phrases:** edit the lists in `utils/analyzer.py`.
- **Better transcription:** change the Whisper model name in `app.py` (larger models are slower but more accurate).
- **New questions:** edit the question list behind `/api/questions`.

## Future improvements

What I'd build next, roughly in priority order:

1. Unit tests for the analyzer using fixed transcripts.
2. Facial-expression analysis during recording for combined verbal and nonverbal feedback.
3. Question-specific answer scoring using the STAR method structure.
4. Session history so a candidate can track improvement over time.

## Further documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): modules, data flow and the reasoning behind the main pieces
- [`CONTRIBUTING.md`](CONTRIBUTING.md): workflow, conventions and the pull request checklist
- [`CHANGELOG.md`](CHANGELOG.md)

---

Built by Anusha V · https://www.linkedin.com/in/anushav20
