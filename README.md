# OSHA Vision Auditor

I built this app to review worksite videos for construction safety. You upload a clip, I sample frames, a vision model flags visible hazards, and the app returns a risk score plus a report with OSHA references.

Live app: https://osha-vision-auditor.vercel.app

---

## Features

- **Video upload:** Drag-and-drop with size and duration checks. Clips can be up to 100 MB and 2 minutes.
- **Sign-in:** Upload, processing, cancel, and the saved demo require a signed-in account.
- **Frame sampling:** I take one frame every 2 seconds from the uploaded clip.
- **Hazard detection:** A vision model reviews sampled frames and flags PPE and site hazards with OSHA citations. The categories I cover are:
  - Missing hard hat (`no_hard_hat`)
  - Missing eye protection (`no_eye_protection`)
  - Missing safety vest (`no_safety_vest`)
  - Missing gloves (`no_gloves`)
  - Improper footwear (`improper_footwear`)
  - Missing fall harness (`no_fall_harness`)
  - Fall hazard (`fall_hazard`)
  - Unsafe ladder (`unsafe_ladder`)
  - Scaffold violation (`scaffold_violation`)
  - Electrical hazard (`electrical_hazard`)
  - Housekeeping hazard (`housekeeping_hazard`)
  - Tool misuse (`tool_misuse`)
  - Excavation hazard (`excavation_hazard`)
  - Fire hazard (`fire_hazard`)
- **Risk scoring:** Weighted 0 to 100 score based on hazard severity and how often findings appear.
- **Safety report:** Summarizes the recorded findings and suggested follow-up actions, with OSHA citations.
- **Interactive dashboard:** Video player with clickable finding timestamps.
- **Findings timeline:** Visual timeline of when findings were recorded.
- **Audit jobs:** Processing runs in the background. The frontend polls until the audit completes, fails, or is cancelled.
- **Repeat uploads:** If I upload the same file again under the current analysis version, the app reuses the existing audit.
- **Supabase backend:** PostgreSQL and Storage for videos, frames, and findings.

---

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Python | 3.11+ | [python.org](https://www.python.org/downloads/) |
| Node.js | 18+ | [nodejs.org](https://nodejs.org/) |
| FFmpeg | Latest | See below |
| Supabase account | Required | [supabase.com](https://supabase.com) |

### FFmpeg Installation

**Windows:**
```powershell
winget install ffmpeg
# or download from https://ffmpeg.org/download.html and add to PATH
```

**macOS:**
```bash
brew install ffmpeg
```

**Linux:**
```bash
sudo apt install ffmpeg
```

---

## Step 1: Supabase Setup

1. Go to [supabase.com](https://supabase.com) and create a new project.

2. Open the **SQL Editor** and run `supabase/schema.sql`, followed by the SQL files in `supabase/migrations/` in filename order.

3. Go to **Storage**, click **New bucket**:
   - Name: `videos`, enable **Public bucket**, Save
   - Name: `frames`, enable **Public bucket**, Save

4. Go to **Settings, API** and copy:
   - `Project URL`: your `SUPABASE_URL`
   - `anon public` key: your `SUPABASE_ANON_KEY`
   - `service_role` key: your `SUPABASE_SERVICE_ROLE_KEY`

5. Under **Authentication**, enable email sign-in so the upload page can create a session.

---

## Step 2: Backend Setup

```bash
cd osha-vision-auditor/backend

# Create and activate virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
```

Edit `backend/.env`:
```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
OPENAI_API_KEY=your-openai-api-key
OPENAI_MODEL=gpt-5.4-mini
```

`OPENAI_MODEL` is optional. If I leave it blank, the worker uses `gpt-5.4-mini`.

Start the backend (run from the **project root** `osha-vision-auditor/`):
```bash
cd ..  # go back to osha-vision-auditor/ if you're in backend/
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Verify at: http://localhost:8000/docs

---

## Step 3: Frontend Setup

Open a **new terminal**:

```bash
cd osha-vision-auditor/frontend

npm install

cp .env.example .env.local
```

Edit `frontend/.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Start the frontend:
```bash
npm run dev
```

Open: http://localhost:3000

---

For Render, set the backend variables from `backend/.env.example` in the service Environment tab. Use a project key with access to the configured model.

---

## Demo Instructions

1. Open http://localhost:3000 and sign in.

2. Find a construction site video (YouTube, stock footage, or your own):
   - 5 to 15 seconds for a live demo
   - Workers visible with or without helmets or vests
   - Useful test clip: any short video where some workers lack PPE or a site hazard is clearly visible

3. Download as MP4 (for example, using `yt-dlp`)

4. Upload via the web interface at http://localhost:3000/upload

5. Wait for the sampled frames to be analyzed and the report to be generated

6. Explore the dashboard:
   - Click finding markers on the timeline
   - Click timestamps in the findings table to seek the video
   - Expand the Safety Report section

---

## API Reference

Upload, process, cancel, and demo routes require a Bearer token from the signed-in user.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/upload-video` | Upload a video file (multipart/form-data), or reuse an identical prior upload |
| `POST` | `/api/process-video/{id}` | Queue background processing |
| `POST` | `/api/video/{id}/cancel` | Cancel a processing audit |
| `GET` | `/api/demo` | Return the saved demo audit id |
| `GET` | `/api/videos` | List video records |
| `GET` | `/api/video/{id}` | Get video status and metadata |
| `GET` | `/api/video/{id}/violations` | Get recorded findings |
| `GET` | `/api/video/{id}/report` | Get or generate the safety report |
| `GET` | `/health` | Health check |

Interactive docs: http://localhost:8000/docs

---

## Project Structure

```
osha-vision-auditor/
├── backend/                    # FastAPI backend
│   ├── main.py                # App entry point
│   ├── routers/
│   │   ├── video.py           # Upload, process, cancel, fetch endpoints
│   │   └── report.py          # Safety report endpoint
│   ├── models/schemas.py      # Pydantic models
│   ├── services/
│   │   ├── audit_jobs.py      # Audit run updates and stall timeout
│   │   ├── auth.py            # Signed-in user checks
│   │   ├── supabase_client.py # DB client
│   │   └── storage.py         # Supabase Storage helpers
│   ├── requirements.txt
│   └── .env.example
│
├── worker/                     # Processing pipeline
│   ├── pipeline.py            # Orchestrator: process_video()
│   ├── detector.py            # Vision review of sampled frames
│   ├── openai_client.py       # Shared OpenAI client and model setting
│   ├── osha_citations.py      # OSHA citation lookup for finding types
│   ├── rule_engine.py         # Unused leftover from the earlier rule pass
│   ├── risk_scorer.py         # Risk score calculation
│   └── llm_report.py          # Safety report generation
│
├── frontend/                   # Next.js 14 frontend
│   ├── app/
│   │   ├── page.tsx           # Landing page
│   │   ├── auth/              # Sign-in and sign-up
│   │   ├── upload/            # Upload page
│   │   ├── history/           # Past audits
│   │   └── dashboard/[id]/    # Video dashboard
│   ├── components/
│   │   ├── VideoUploader.tsx  # Drag-and-drop uploader
│   │   ├── VideoPlayer.tsx    # react-player wrapper
│   │   ├── RiskMeter.tsx      # SVG gauge
│   │   ├── ViolationsTimeline.tsx
│   │   ├── ViolationsTable.tsx
│   │   └── ProcessingStatus.tsx
│   ├── lib/
│   │   ├── api.ts             # Axios API calls
│   │   └── supabase.ts        # Supabase JS client
│   ├── types/index.ts
│   └── .env.example
│
├── supabase/
│   ├── schema.sql             # Database schema
│   └── migrations/            # Follow-up schema changes
├── docs/architecture.md        # Architecture notes
├── LICENSE
└── README.md
```

---

## Risk Score Explanation

The score is a 0 to 100 review priority. I take the higher of two values: a frequency score from the weighted findings, and a severity floor from the most serious finding (`highest weight * 10`). Extra uneventful frames cannot pull a serious finding down.

| Score | Level | Meaning |
|-------|-------|---------|
| 0 to 33 | Low | Lower review priority |
| 34 to 66 | Moderate | Needs follow-up |
| 67 to 100 | High | Serious finding, review first |

**Weights used** (from `worker/risk_scorer.py`):

| Finding type | Weight |
|--------------|--------|
| `fall_hazard` | 9.0 |
| `electrical_hazard` | 9.0 |
| `excavation_hazard` | 8.0 |
| `fire_hazard` | 7.5 |
| `no_fall_harness` | 7.0 |
| `no_hard_hat` | 6.0 |
| `unsafe_ladder` | 6.0 |
| `scaffold_violation` | 5.0 |
| `no_eye_protection` | 4.0 |
| `no_safety_vest` | 3.0 |
| `no_gloves` | 3.0 |
| `improper_footwear` | 3.0 |
| `housekeeping_hazard` | 2.0 |
| `tool_misuse` | 2.0 |
| unknown type | 3.0 |

The frequency baseline uses a max weight of 9.0 and up to 4 findings per sampled frame.

---

## Troubleshooting

**Backend won't start:**
- Ensure `backend/.env` exists and has valid Supabase credentials
- Confirm Python 3.11+ is active in your venv

**"OpenCV failed to open video":**
- Ensure FFmpeg is installed and on PATH
- Try converting your video: `ffmpeg -i input.mov output.mp4`

**Video analysis fails:**
- Check that `OPENAI_API_KEY` is set and the project can access the selected model
- Check the backend logs for provider errors

**Upload asks me to sign in:**
- Create an account on `/auth`, then return to `/upload`

**Supabase upload fails:**
- Verify the `videos` and `frames` buckets exist and are set to **Public**
- Confirm `SUPABASE_SERVICE_ROLE_KEY` (not the anon key) is in `backend/.env`

---

## License

MIT. See [LICENSE](LICENSE). I built this for a hackathon demonstration.
