# OSHA Vision Auditor: Architecture

I run a Next.js frontend, a FastAPI backend, a background audit worker, and Supabase for auth, Postgres, and file storage. Sampled frames go to an OpenAI vision model. Findings get OSHA citations, a risk score, and a written report.

## System Overview

```
                    +------------------------------+
                    |   Browser                    |
                    |   Next.js 14 + React Query   |
                    |   Supabase Auth session      |
                    +--------------+---------------+
                                   | HTTP + Bearer token
                    +--------------v---------------+
                    |   FastAPI                    |
                    |   Python 3.11 + Uvicorn      |
                    +------+---------------+-------+
                           |               |
              +------------v--+     +------v---------------+
              | Supabase      |     | Supabase Storage     |
              | Postgres      |     | - videos bucket      |
              | - videos      |     | - frames bucket      |
              | - violations  |     +----------------------+
              | - frames      |
              | Auth users    |
              +-------+-------+
                      |
           +----------v----------------------------------+
           | Worker pipeline (background task)           |
           |                                             |
           | 1. Download video to a temp file            |
           | 2. OpenCV samples one frame every 2 seconds |
           | 3. detector.py sends each frame to OpenAI   |
           |    vision through openai_client.py          |
           | 4. osha_citations.py fills missing OSHA     |
           |    citation fields                          |
           | 5. Upload evidence frames for findings      |
           | 6. risk_scorer.py computes the 0 to 100     |
           |    review priority                          |
           | 7. llm_report.py writes the safety report   |
           | 8. finish_audit saves findings and marks    |
           |    the video completed                      |
           +---------------------------------------------+
```

## Request Flow

### Video Upload
```
POST /api/upload-video
  -> require a signed-in user
  -> validate size, extension, and empty files
  -> hash the file bytes
  -> if this owner already uploaded the same bytes for the current
     analysis version and model, return the existing video_id
  -> otherwise upload bytes to Supabase Storage bucket: videos
  -> INSERT into videos table (status: uploaded, owner_id)
  -> return { video_id, status }
```

### Video Processing
```
POST /api/process-video/{id}
  -> require a signed-in user
  -> require OPENAI_API_KEY
  -> expire a stalled processing run if the worker stopped updating
  -> if the audit is already processing or completed, return that state
  -> set status=processing, assign run_id, queue process_video()
  -> return immediately

Background worker:
  -> download video bytes to a temp file
  -> reject clips longer than 2 minutes
  -> sample frames every 2 seconds
  -> for each sampled frame:
        -> detector.detect_violations() via OpenAI vision
        -> keep findings with visible evidence and confidence >= 0.90
        -> hydrate OSHA citations
        -> if the frame has findings, upload the JPEG to frames/
  -> compute_risk_score()
  -> generate_report()
  -> finish_audit RPC writes findings and status=completed
```

The frontend polls `GET /api/video/{id}` every 2 seconds while status is `processing`. A processing run can also be cancelled with `POST /api/video/{id}/cancel`.

### Dashboard Polling
```
Frontend:
  useQuery([video, id], refetchInterval=2000 while processing)
  -> GET /api/video/{id}
  -> when status=completed: fetch violations and the report
```

## Key Design Decisions

### Background audit jobs
Processing used to block the request. The API now queues `process_video()` as a FastAPI background task and tracks the run in `backend/services/audit_jobs.py`. Each write is tied to `run_id`, so a cancelled or replaced run cannot overwrite a later one. If `processing_updated_at` goes quiet for 3 minutes, the next status read marks the audit failed so the user can retry.

### Vision review
`worker/detector.py` resizes each sampled frame, sends it through `worker/openai_client.py`, and keeps only findings with direct visual evidence. `worker/osha_citations.py` fills `osha_citation` and `osha_reference_text` when the model omits them. `worker/rule_engine.py` is still in the tree, but the pipeline no longer calls it.

### Repeat uploads
The video id is derived from the analysis version, model name, owner id, and file hash. Uploading the same clip again returns the existing audit instead of starting a second run.

### Risk Score Formula
```
max_possible = sampled_frames * 9.0 * 4
actual       = sum of weights for each recorded finding
frequency    = (actual / max_possible) * 100
severity     = highest observed finding weight * 10
score        = min(100, max(frequency, severity))
```

Weights live in `worker/risk_scorer.py`. Fall and electrical hazards are 9.0. A missing hard hat is 6.0. A missing safety vest is 3.0. Unknown types use 3.0.

### Frame Sampling
I sample one frame every 2 seconds. For a 2-minute clip that is about 60 frames. The worker analyzes frames in batches of 8.

## Module Responsibilities

| Module | Responsibility |
|--------|----------------|
| `backend/main.py` | App setup, CORS, router mounting |
| `backend/routers/video.py` | Upload, process, cancel, demo, and fetch endpoints |
| `backend/routers/report.py` | Safety report endpoint |
| `backend/models/schemas.py` | Pydantic type validation |
| `backend/services/auth.py` | Require a signed-in user for upload and processing |
| `backend/services/audit_jobs.py` | Conditional run updates and stalled-run timeout |
| `backend/services/supabase_client.py` | DB client singleton |
| `backend/services/storage.py` | Supabase Storage operations |
| `worker/pipeline.py` | Orchestrates sampling, analysis, scoring, and report save |
| `worker/detector.py` | Sends sampled frames to the vision model and filters findings |
| `worker/openai_client.py` | Shared OpenAI client, model name, and failure messages |
| `worker/osha_citations.py` | OSHA 29 CFR citation text for each finding type |
| `worker/risk_scorer.py` | Weighted risk calculation |
| `worker/llm_report.py` | Safety report generation from recorded findings |
| `supabase/schema.sql` | Base tables |
| `supabase/migrations/` | Later columns, RLS lockdown, and `finish_audit` |
