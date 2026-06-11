# Basketball Video Analysis POC — Implementation Brief

## 1. Project Purpose

Build a proof-of-concept tool that ingests a full-length basketball match recording from YouTube, extracts measurable analysis points from the video, compares them against official match statistics, and produces accuracy scores showing how reliable the video-derived analysis is.

The goal of Phase 1 is validation, not tactical recommendation. If the extracted video stats are accurate enough, Phase 2 will use historical video-derived analysis to generate tactical advice for upcoming games.

---

## 2. Core Hypothesis

A video-analysis pipeline can automatically extract key basketball match events with enough accuracy to support future tactical analysis.

The POC should answer:

> How closely can AI-derived video stats match official match stats?

---

## 3. Phase 1 Scope

### In Scope

- YouTube video ingestion
- Frame extraction
- Scoreboard detection
- OCR for score, game clock, and period
- Detection of scoring events from scoreboard changes
- Basic shot attempt estimation
- Optional player/team detection
- Comparison with official match statistics
- Accuracy scoring
- Simple dashboard/mock UX

### Out of Scope for Phase 1

- Full tactical advice
- Defensive rotation grading
- Pick-and-roll classification
- Player identity recognition from jersey numbers
- Automated coaching recommendations
- Long-term opponent scouting
- Fully automated referee/foul detection

---

## 4. Target Users

- Basketball coaches
- Performance analysts
- Club/team managers
- Amateur, school, college, or semi-pro teams
- Sports-tech evaluators testing AI video analysis feasibility

---

## 5. User Workflow

1. User opens the web app.
2. User creates a new match analysis project.
3. User enters:
   - YouTube URL
   - Team names
   - Match date
   - Official stats source or manual stats upload
4. System downloads/processes the video.
5. System extracts video-derived match events.
6. System compares video-derived stats against official stats.
7. User sees:
   - Extracted events timeline
   - Official vs video-derived stats
   - Accuracy scores
   - Confidence indicators
   - Areas needing manual review
8. User exports a validation report.

---

## 6. Suggested Tech Stack

### Frontend

Recommended:

- Next.js or React
- Tailwind CSS
- shadcn/ui or similar component library
- Recharts for simple charts

Alternative lightweight option:

- Streamlit for fastest POC dashboard

### Backend

Recommended:

- Python
- FastAPI
- Celery or RQ for background jobs
- SQLite for local POC
- PostgreSQL for scalable version

### Video Processing

- yt-dlp for YouTube download where permitted
- FFmpeg for video slicing and frame extraction
- OpenCV for image preprocessing

### AI / CV Components

- PaddleOCR or EasyOCR for scoreboard OCR
- YOLO for player/ball/rim detection
- ByteTrack, DeepSORT, or Norfair for tracking
- Pandas / NumPy for stat processing
- scikit-learn for later modelling

---

## 7. System Architecture

```text
Frontend UX
   ↓
FastAPI backend
   ↓
Match project database
   ↓
Video ingestion service
   ↓
Frame extraction service
   ↓
Scoreboard OCR service
   ↓
Event detection service
   ↓
Official stats comparison engine
   ↓
Accuracy scoring engine
   ↓
Dashboard + report export
```

---

## 8. Core Backend Modules

### 8.1 Match Project Module

Stores metadata for each match.

Fields:

```json
{
  "match_id": "uuid",
  "youtube_url": "string",
  "home_team": "string",
  "away_team": "string",
  "match_date": "date",
  "status": "created | processing | completed | failed",
  "created_at": "datetime"
}
```

---

### 8.2 Video Ingestion Module

Responsibilities:

- Validate YouTube URL
- Download video or stream frames where legally permitted
- Store local video file path
- Extract metadata such as duration and resolution

Suggested functions:

```python
def validate_youtube_url(url: str) -> bool:
    pass


def download_video(url: str, output_path: str) -> str:
    pass


def get_video_metadata(video_path: str) -> dict:
    pass
```

---

### 8.3 Frame Extraction Module

Responsibilities:

- Extract frames at a configurable interval
- Save frame timestamp
- Optionally extract higher-frequency clips around likely scoring events

Initial configuration:

```json
{
  "frame_interval_seconds": 1,
  "high_frequency_interval_seconds": 0.2
}
```

Suggested output:

```json
{
  "frame_id": "uuid",
  "match_id": "uuid",
  "video_timestamp_seconds": 742.5,
  "frame_path": "frames/match_001/frame_000742.jpg"
}
```

---

### 8.4 Scoreboard Detection Module

Responsibilities:

- Identify the scoreboard region in the video frame
- Crop scoreboard area
- Save cropped scoreboard images
- Allow manual override if automatic detection fails

MVP approach:

1. Let the user manually select scoreboard region in the UI.
2. Save crop coordinates.
3. Apply the same crop to all frames.

This is much simpler and more reliable than fully automatic scoreboard detection for a POC.

Data structure:

```json
{
  "x": 120,
  "y": 20,
  "width": 640,
  "height": 90
}
```

---

### 8.5 OCR Module

Responsibilities:

- Read score, period, and game clock from scoreboard crops
- Clean OCR output
- Normalize clock values
- Flag uncertain readings

Output per frame:

```json
{
  "frame_id": "uuid",
  "video_timestamp_seconds": 742.5,
  "period": 2,
  "game_clock": "04:18",
  "home_score": 34,
  "away_score": 31,
  "ocr_confidence": 0.91
}
```

Recommended confidence rules:

- High confidence: OCR confidence >= 0.90
- Medium confidence: 0.75–0.89
- Low confidence: below 0.75

---

### 8.6 Score Event Detection Module

Responsibilities:

- Detect score changes between consecutive valid OCR readings
- Infer scoring events
- Classify score value as 1, 2, or 3 points
- Assign event time using video timestamp and game clock

Example:

```json
{
  "event_type": "score_change",
  "team": "home",
  "points": 2,
  "period": 1,
  "game_clock": "06:42",
  "video_timestamp_seconds": 423.0,
  "confidence": 0.94
}
```

Rules:

- If score increases by 1, classify as free throw / one-point scoring event.
- If score increases by 2, classify as two-point score.
- If score increases by 3, classify as three-point score.
- If score jumps by more than 3, flag for manual review.
- If OCR readings conflict, smooth across nearby frames.

---

### 8.7 Official Stats Import Module

The POC should support manual entry or CSV upload.

Minimum official stats fields:

```json
{
  "home_final_score": 82,
  "away_final_score": 76,
  "home_fgm": 31,
  "away_fgm": 28,
  "home_3pm": 8,
  "away_3pm": 6,
  "home_ftm": 12,
  "away_ftm": 14,
  "home_fga": 68,
  "away_fga": 65,
  "home_turnovers": 14,
  "away_turnovers": 16,
  "home_rebounds": 42,
  "away_rebounds": 37
}
```

For the first POC, prioritize:

- Final score
- Made field goals
- Made threes
- Made free throws
- Total scoring events

---

## 9. Accuracy Scoring Engine

### 9.1 Stat-Level Accuracy

Formula:

```text
accuracy = 1 - abs(video_value - official_value) / official_value
```

Handle zero official values safely:

```python
def stat_accuracy(video_value: float, official_value: float) -> float:
    if official_value == 0:
        return 1.0 if video_value == 0 else 0.0
    return max(0.0, 1 - abs(video_value - official_value) / official_value)
```

---

### 9.2 Event Matching Accuracy

When official play-by-play data is available, compare detected events by:

- Team
- Period
- Points scored
- Game clock window

Example tolerance:

```text
A video event matches an official event if:
- same period
- same team
- same points value
- game clock within ±5 seconds
```

Metrics:

```text
precision = matched_video_events / total_video_events
recall = matched_official_events / total_official_events
f1_score = 2 * precision * recall / (precision + recall)
```

---

### 9.3 Confidence Score

Combine:

- OCR confidence
- Event consistency
- Match against official stats
- Number of manual review flags

Example:

```python
overall_confidence = (
    0.4 * ocr_score +
    0.3 * event_match_score +
    0.2 * stat_accuracy_score +
    0.1 * review_penalty_score
)
```

---

## 10. Dashboard / UX Requirements

### 10.1 Main Pages

#### Page 1: Match List

Shows all match projects.

Columns:

- Match
- Date
- Teams
- Status
- Overall accuracy
- Created date

Actions:

- New match
- View report
- Reprocess

---

#### Page 2: New Match Setup

Inputs:

- YouTube URL
- Home team
- Away team
- Match date
- Official stats upload/manual entry

Step flow:

1. Enter video details
2. Upload/input official stats
3. Select scoreboard region
4. Start analysis

---

#### Page 3: Scoreboard Calibration

Purpose:

Allow user to manually select the scoreboard area from a sample frame.

UI features:

- Display video frame
- Drag/select rectangle over scoreboard
- Preview OCR result
- Save crop region

This is critical for POC reliability.

---

#### Page 4: Processing Status

Display pipeline stages:

- Downloading video
- Extracting frames
- Reading scoreboard
- Detecting score events
- Comparing stats
- Generating report

Each stage should show:

- Pending
- Running
- Completed
- Failed

---

#### Page 5: Analysis Report

Sections:

1. Match summary
2. Overall accuracy score
3. Official vs video-derived stats table
4. Event timeline
5. OCR confidence chart
6. Manual review flags
7. Phase 2 readiness recommendation

---

## 11. Example Report Layout

### Match Summary

```text
Home Team: Team A
Away Team: Team B
Final Score: 82–76
Video-derived Score: 82–76
Overall Accuracy: 94.2%
Confidence: High
```

### Official vs Video-Derived Stats

| Metric | Official | Video AI | Accuracy | Confidence |
|---|---:|---:|---:|---|
| Home final score | 82 | 82 | 100% | High |
| Away final score | 76 | 76 | 100% | High |
| Home made 2PT/FG events | 23 | 22 | 95.7% | High |
| Home made 3PT | 8 | 7 | 87.5% | Medium |
| Away made 3PT | 6 | 6 | 100% | High |
| Total scoring events | 61 | 58 | 95.1% | High |
| Turnovers | 14 | 10 | 71.4% | Low |

### Phase 2 Readiness

| Feature | Ready for Phase 2? | Reason |
|---|---|---|
| Score changes | Yes | High OCR and event accuracy |
| Made shot count | Yes | Strong match with official stats |
| Three-point detection | Maybe | Needs better shot-location detection |
| Turnovers | No | Requires more reliable event classification |
| Defensive analysis | No | Requires labelled tactical data |

---

## 12. Data Model

### Match

```sql
CREATE TABLE matches (
    id TEXT PRIMARY KEY,
    youtube_url TEXT NOT NULL,
    home_team TEXT NOT NULL,
    away_team TEXT NOT NULL,
    match_date TEXT,
    status TEXT,
    created_at TEXT
);
```

### Frames

```sql
CREATE TABLE frames (
    id TEXT PRIMARY KEY,
    match_id TEXT NOT NULL,
    video_timestamp_seconds REAL,
    frame_path TEXT,
    FOREIGN KEY(match_id) REFERENCES matches(id)
);
```

### OCR Readings

```sql
CREATE TABLE ocr_readings (
    id TEXT PRIMARY KEY,
    frame_id TEXT NOT NULL,
    match_id TEXT NOT NULL,
    period INTEGER,
    game_clock TEXT,
    home_score INTEGER,
    away_score INTEGER,
    confidence REAL,
    raw_text TEXT,
    FOREIGN KEY(frame_id) REFERENCES frames(id),
    FOREIGN KEY(match_id) REFERENCES matches(id)
);
```

### Detected Events

```sql
CREATE TABLE detected_events (
    id TEXT PRIMARY KEY,
    match_id TEXT NOT NULL,
    event_type TEXT,
    team TEXT,
    points INTEGER,
    period INTEGER,
    game_clock TEXT,
    video_timestamp_seconds REAL,
    confidence REAL,
    needs_review BOOLEAN,
    FOREIGN KEY(match_id) REFERENCES matches(id)
);
```

### Official Stats

```sql
CREATE TABLE official_stats (
    id TEXT PRIMARY KEY,
    match_id TEXT NOT NULL,
    metric_name TEXT,
    team TEXT,
    value REAL,
    FOREIGN KEY(match_id) REFERENCES matches(id)
);
```

### Accuracy Scores

```sql
CREATE TABLE accuracy_scores (
    id TEXT PRIMARY KEY,
    match_id TEXT NOT NULL,
    metric_name TEXT,
    official_value REAL,
    video_value REAL,
    accuracy REAL,
    confidence TEXT,
    FOREIGN KEY(match_id) REFERENCES matches(id)
);
```

---

## 13. API Endpoints

### Create Match

```http
POST /matches
```

Request:

```json
{
  "youtube_url": "https://youtube.com/watch?v=...",
  "home_team": "Team A",
  "away_team": "Team B",
  "match_date": "2026-01-15"
}
```

---

### Upload Official Stats

```http
POST /matches/{match_id}/official-stats
```

---

### Save Scoreboard Crop

```http
POST /matches/{match_id}/scoreboard-crop
```

Request:

```json
{
  "x": 120,
  "y": 20,
  "width": 640,
  "height": 90
}
```

---

### Start Processing

```http
POST /matches/{match_id}/process
```

---

### Get Processing Status

```http
GET /matches/{match_id}/status
```

---

### Get Analysis Report

```http
GET /matches/{match_id}/report
```

---

## 14. Processing Pipeline Pseudocode

```python
def process_match(match_id: str):
    match = get_match(match_id)

    update_status(match_id, "downloading_video")
    video_path = download_video(match.youtube_url)

    update_status(match_id, "extracting_frames")
    frames = extract_frames(video_path, interval_seconds=1)

    update_status(match_id, "running_ocr")
    ocr_readings = []
    for frame in frames:
        crop = crop_scoreboard(frame, match.scoreboard_crop)
        reading = run_scoreboard_ocr(crop)
        ocr_readings.append(reading)

    update_status(match_id, "detecting_events")
    clean_readings = smooth_ocr_readings(ocr_readings)
    events = detect_score_events(clean_readings)

    update_status(match_id, "comparing_stats")
    video_stats = aggregate_video_stats(events)
    official_stats = get_official_stats(match_id)
    accuracy_scores = compare_stats(video_stats, official_stats)

    update_status(match_id, "completed")
    return generate_report(match_id, accuracy_scores, events)
```

---

## 15. MVP Success Criteria

The POC is successful if it can process at least 5 full matches and produce:

| Metric | Target |
|---|---:|
| Final score accuracy | 100% |
| Scoring event recall | >90% |
| Scoring event precision | >90% |
| Made three-point detection | >80% |
| OCR confidence | >85% average |
| Manual review rate | <15% of score events |

---

## 16. Recommended POC Milestones

### Milestone 1 — Static Mock UX

Deliver:

- Match list page
- New match page
- Scoreboard calibration page
- Processing status page
- Analysis report page

No backend required yet.

---

### Milestone 2 — Backend Skeleton

Deliver:

- FastAPI app
- SQLite database
- Match creation endpoint
- Official stats upload endpoint
- Processing status endpoint

---

### Milestone 3 — Video Ingestion

Deliver:

- YouTube URL validation
- Video download
- Frame extraction
- Sample frame display for scoreboard crop

---

### Milestone 4 — OCR Pipeline

Deliver:

- Manual scoreboard crop
- OCR on sampled frames
- Score/clock extraction
- OCR confidence logging

---

### Milestone 5 — Score Event Detection

Deliver:

- Detect score changes
- Generate event timeline
- Flag suspicious jumps
- Aggregate video-derived scoring stats

---

### Milestone 6 — Accuracy Report

Deliver:

- Official vs video stats table
- Accuracy percentages
- Precision/recall when play-by-play exists
- Phase 2 readiness recommendation

---

## 17. UX Mockup Prompt for an LLM/UI Builder

Use this prompt with a UI-generation LLM:

```text
Create a modern web app mockup for a Basketball Video Analysis POC.

The app helps coaches upload or enter a YouTube match recording, add official match statistics, calibrate the scoreboard crop area, process the video, and view an accuracy report comparing video-derived stats against official stats.

Use a clean sports analytics dashboard style.

Pages required:
1. Match List Dashboard
2. New Match Setup Wizard
3. Scoreboard Calibration Tool
4. Processing Status Page
5. Analysis Report Page

Important UI elements:
- Accuracy score cards
- Official vs Video AI stats comparison table
- Event timeline
- OCR confidence chart
- Manual review flags
- Phase 2 readiness panel

Use realistic placeholder basketball data.
Use components such as cards, tables, progress indicators, badges, charts, and a video/frame preview area.
Prioritize clarity for coaches and analysts, not technical users.
```

---

## 18. Backend Build Prompt for an LLM/Coding Agent

Use this prompt with a coding LLM:

```text
Build a Python FastAPI backend for a Basketball Video Analysis POC.

The backend should:
1. Create match projects from YouTube URLs.
2. Store match metadata in SQLite.
3. Accept manual or CSV official match statistics.
4. Save scoreboard crop coordinates.
5. Download video using yt-dlp where permitted.
6. Extract frames using FFmpeg or OpenCV.
7. Crop scoreboard regions from frames.
8. Run OCR using PaddleOCR or EasyOCR.
9. Parse score, period, and game clock from OCR text.
10. Detect score changes as scoring events.
11. Aggregate video-derived scoring stats.
12. Compare video-derived stats with official stats.
13. Calculate accuracy scores.
14. Expose report JSON through an API endpoint.

Use modular code with services:
- match_service.py
- video_service.py
- frame_service.py
- ocr_service.py
- event_service.py
- stats_service.py
- accuracy_service.py
- report_service.py

Use SQLite for the POC.
Include basic error handling and logging.
Include a README with setup instructions.
```

---

## 19. Important Design Decision

For the first POC, use manual scoreboard calibration instead of automatic scoreboard detection.

Reason:

- Much faster to build
- More reliable
- Reduces computer vision complexity
- Allows focus on OCR and stat validation

Automatic scoreboard detection can be added later.

---

## 20. Phase 2 Direction

Only move to Phase 2 if Phase 1 proves reliable extraction.

Phase 2 features:

- Shot location estimation
- Possession classification
- Offensive style profiling
- Transition analysis
- Defensive breakdown tagging
- Opponent tendency reports
- Tactical recommendations
- Pre-game advice based on opponent patterns

Phase 2 should not be attempted until the system has demonstrated reliable score, event, and basic stat extraction across multiple games.

---

## 21. Immediate Next Build Step

Start with the UX mockup and backend skeleton.

The first working demo should allow a user to:

1. Create a match.
2. Enter a YouTube URL.
3. Enter official final score and made shots.
4. Select scoreboard area from a sample frame.
5. Run OCR on sampled frames.
6. Detect score changes.
7. Compare detected scoring events to official scoring totals.
8. View an accuracy report.

This is the smallest useful POC.
