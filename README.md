# minimax-h3-server

Self-hosted remote prompt UI and type-routed SQLite job queue for multi-GPU [`minimax-h3-windows`](https://github.com/Osaka-Research/minimax-h3-windows) (video) and [`nano-banana-windows`](https://github.com/Osaka-Research/nano-banana-windows) (image) pipelines—two Python dependencies, zero external message brokers.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-SQLite-000000?logo=flask&logoColor=white)
![GitHub stars](https://img.shields.io/github/stars/Osaka-Research/minimax-h3-server?style=flat)
![GitHub last commit](https://img.shields.io/github/last-commit/Osaka-Research/minimax-h3-server)

```mermaid
flowchart LR
    User["Browser / API Client"] -->|"GET / & POST /jobs"| Server["minimax-h3-server (Flask + SQLite)"]
    Server -->|"GET /media/<job_id>"| User
    Server <-->|"GET /jobs/next?type=video\nPOST /jobs/<id>/result (.mp4)"| VideoWorkers["minimax-h3-windows\n(1+ GPU Workers)"]
    Server <-->|"GET /jobs/next?type=image\nPOST /jobs/<id>/result (.png)"| ImageWorkers["nano-banana-windows\n(1+ GPU Workers)"]
```

[Quick Start](#quick-start) · [Why This Exists](#why-this-exists) · [Features](#features) · [How It Works](#how-it-works) · [API & Configuration](#api--configuration) · [Deployment & Security](#deployment--security)

---

## Why This Exists

Running local GPU generation pipelines usually ties prompt entry and output viewing to the Windows desktop running the model. `minimax-h3-server` decouples prompt submission and result delivery into a lightweight HTTPS-ready Flask app so you can queue jobs from any device and let one or more GPU machines pull work over HTTP.

| Aspect | `minimax-h3-server` | Local Desktop / RDP | Redis + Celery + Object Store |
| :--- | :--- | :--- | :--- |
| **Dependencies** | 2 packages (`flask`, `gunicorn`) | Manual remote desktop | Broker, worker backend, bucket |
| **Multi-GPU Scaling** | Multiple workers poll `/jobs/next` concurrently | Manual prompt splitting per PC | Requires broker & worker config |
| **Crash Recovery** | Automatic stale-claim timeout + retry cap | Manual job tracking | Depends on ack & visibility setup |
| **Media Delivery** | Inline browser playback from `data/media/` | Manual file transfer | Separate storage service |
| **Hosting Footprint** | Single Python process on VPS, PaaS, or tunnel | Tied to GPU host LAN/VPN | Multi-service infrastructure |

---

## Features

- **Type-routed multi-pipeline queue** — Serves both `video` (`minimax-h3-windows`) and `image` (`nano-banana-windows`) jobs from one queue, returning only matching work per worker query (`?type=video|image`).
- **Race-safe concurrent job claiming** — Uses a compare-and-swap SQLite `UPDATE ... WHERE` loop (with a 30s connection timeout) so multiple GPUs polling simultaneously never claim the same job twice (verified under `gunicorn -w 4` with 20 simultaneous requests against 5 queued jobs).
- **Self-healing stale claim recovery** — If a worker hangs or loses power mid-job without calling `/fail`, claims older than `STALE_CLAIM_TIMEOUT_MINUTES` (default `30`) automatically become eligible for retry until `MAX_JOB_RETRIES` (default `3`) is exhausted.
- **Built-in web UI & inline media viewer** — Submit prompts via browser or JSON API, monitor the 50 most recent jobs, inspect worker ID (`X-Worker-Id`), attempt count, and truncated error logs, and play/view finished `.mp4` and `.png` outputs inline.
- **Zero-config worker contract** — Route paths and multipart upload fields (`video` / `image`) match `minimax-h3-windows` and `nano-banana-windows` defaults out of the box—just set `remote_ui_base_url`.
- **Automatic SQLite schema migration** — Stores state in `data/jobs.db` and media in `data/media/`, migrating legacy `video_filename` schemas in place on startup.

---

## Quick Start

### 1. Clone and install dependencies

```bash
git clone https://github.com/Osaka-Research/minimax-h3-server.git
cd minimax-h3-server
pip install -r requirements.txt
```

### 2. Start the server

For local testing (listens on `0.0.0.0:8000` by default):

```bash
python app.py
```

For production or multi-worker deployments, run under Gunicorn:

```bash
gunicorn -w 2 -b 0.0.0.0:8000 app:app
```

### 3. Verify and connect a pipeline

Check the health endpoint and queue a test job:

```bash
curl http://localhost:8000/healthz
# Expected output: ok

curl -X POST http://localhost:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A slow pan across a misty cedar forest at dawn", "type": "video"}'
# Expected output: {"job_id":"<32-char-hex>"}
```

Then point each pipeline machine's `config.json` at your server URL:

```jsonc
{
  "remote_ui_base_url": "https://your-deployed-url.example"
}
```

`fetch_prompt_endpoint` (`/jobs/next`), `upload_endpoint` (`/jobs/{job_id}/result`), and `fail_endpoint` (`/jobs/{job_id}/fail`) match this server's routes by default.

---

## How It Works

1. **Submit**: A user submits a prompt and type (`video` or `image`) via `GET /` or `POST /jobs`, creating a `queued` row in `data/jobs.db`.
2. **Claim**: Workers poll `GET /jobs/next?type=<type>` (optionally sending `X-Worker-Id`). The server sweeps expired claims, picks the oldest eligible job, and atomically transitions it to `in_progress` while incrementing `claim_count`.
3. **Complete or Retry**:
   - On success, the worker uploads the result file to `POST /jobs/<job_id>/result` (`video` -> `<job_id>.mp4`, `image` -> `<job_id>.png`), marking the job `done`.
   - On error, the worker posts `{"error": "..."}` to `POST /jobs/<job_id>/fail`, which re-queues the job if `claim_count < MAX_JOB_RETRIES`, or marks it `failed`.
   - If the worker crashes silently, `sweep_stale_claims` and `/jobs/next` reclaim or fail the job after `STALE_CLAIM_TIMEOUT_MINUTES`.

### Key Files

| Path | Role |
| :--- | :--- |
| [`app.py`](app.py) | Flask app, HTML UI template, SQLite init/migration, and job queue API |
| [`requirements.txt`](requirements.txt) | Runtime dependencies (`flask`, `gunicorn`) |
| `data/jobs.db` | Local SQLite database (auto-created at runtime, gitignored) |
| `data/media/` | Uploaded `.mp4` and `.png` job outputs (auto-created at runtime, gitignored) |

---

## API & Configuration

### HTTP Endpoints

| Method & Path | Purpose | Request / Response |
| :--- | :--- | :--- |
| `GET /` | Web UI | Prompt form + table of the latest 50 jobs with inline `<video>` / `<img>` previews |
| `POST /jobs` | Create job | Form (`prompt`, `type`) or JSON `{"prompt": str, "type": "video"\|"image"}` -> `201 {"job_id": str}` (or redirect for form) |
| `GET /jobs/next` | Claim next job | Query `?type=video\|image` (defaults to `video`), optional `X-Worker-Id` header -> `200 {"job_id": str, "prompt": str}` or `204` |
| `POST /jobs/<job_id>/result` | Upload output | Multipart field `video` (`.mp4`) or `image` (`.png`) matching job `type` -> `200 {"ok": true}` |
| `POST /jobs/<job_id>/fail` | Report failure | JSON `{"error": str}` -> `200 {"ok": true}` (re-queues until `MAX_JOB_RETRIES`) |
| `GET /jobs/<job_id>` | Job status | Returns full SQLite job row as JSON, or `404` |
| `GET /media/<job_id>` | Download/stream output | Serves stored `.mp4` or `.png` from `data/media/`, or `404` |
| `GET /healthz` | Health check | Always returns `200 ok` |

### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8000` | Listening port when running `python app.py` directly |
| `MAX_JOB_RETRIES` | `3` | Maximum claim attempts before a failed or stale job is marked permanently `failed` |
| `STALE_CLAIM_TIMEOUT_MINUTES` | `30` | Minutes before an `in_progress` claim with no result/failure is treated as stale |

---

## Deployment & Security

- **Hosting options**: Deploy behind HTTPS on a VPS, Render, Railway, Fly.io, or expose a local instance with ngrok / Cloudflare Tunnel so remote GPU machines can reach it.
- **Health check path**: Configure platform health checks to hit `/healthz` rather than `/`, so health probes always receive a lightweight `200 ok`.
- **Persistent storage (Render / PaaS)**: `DATA_DIR` (`data/`) is resolved relative to `app.py` (not configurable via env var). Without a persistent disk mounted at `data/`, platforms with ephemeral filesystems wipe `jobs.db` and `media/` on every redeploy.
- **Authentication**: By design, **no routes require authentication**. Anyone with the URL can submit jobs, poll `/jobs/next`, or upload results. If you expose this server beyond a trusted network, put it behind a reverse proxy with Basic Auth or network-level access controls.

---

If this project saved you setup time, consider starring the repository so others running local GPU pipelines can find it.
