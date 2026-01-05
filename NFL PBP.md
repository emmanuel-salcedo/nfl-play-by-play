# Product Requirements Document (PRD)
## NFL Live Play-by-Play Overlay System for OBS

**Deployment:** Docker on TrueNAS  
**Data Provider:** Sportradar (NFL)  
**Primary Use:** Live Twitch streaming (NFL Playoffs)

---

## 1. Product Overview

### 1.1 Summary
A self-hosted web application that ingests live NFL data from Sportradar, normalizes and caches it, and exposes OBS-ready overlay templates (scoreboard, play-by-play, combined) with rich, tokenized, color-coded play-by-play text, full theming, and live game selection — all without exposing API keys.

### 1.2 Core Value
- Broadcast-quality overlays without third-party tools
- Full control over colors, fonts, layout, and data density
- One centralized poller regardless of OBS scenes or viewers
- Reusable across seasons and expandable to other leagues

---

## 2. Goals & Success Criteria

### 2.1 Goals
- Display live NFL playoff data on stream via OBS
- Allow dynamic game switching during a broadcast
- Provide semantic play-by-play styling:
  - Player names (Color A)
  - Yardage / scoring (Color B)
  - Remaining text (Color C)
- Run stably for multi-hour live streams

### 2.2 Success Metrics

| Metric | Target |
|------|--------|
| Data latency | ≤ 5 seconds |
| OBS overlay load time | < 2 seconds |
| API rate-limit errors | 0 |
| Overlay flicker | None |
| Player/stat color accuracy | ≥ 95% |

---

## 3. Non-Goals
- No video, audio, or highlight playback
- No betting, fantasy scoring, or predictions
- No public multi-tenant hosting
- No mobile or native apps

---

## 4. System Architecture

### 4.1 High-Level Flow

```
Sportradar API
   ↓ (poll)
Backend Poller & Normalizer
   ↓ (cache)
Internal REST API
   ↓
Overlay Web Pages (HTML/CSS/JS)
   ↓
OBS Browser Source
```

### 4.2 Components

| Component | Responsibility |
|---------|----------------|
| Poller | Fetches live data from Sportradar |
| Normalizer | Converts raw data into structured GameState |
| Cache | Stores latest state per game |
| REST API | Serves normalized data |
| Control Panel | Game selection and customization |
| Overlay Templates | OBS-friendly visuals |
| Theme Engine | Color, typography, and layout |
| Docker Runtime | Deployment on TrueNAS |

---

## 5. Functional Requirements

### 5.1 Game Discovery & Selection
- Fetch NFL playoff schedule
- Display teams, start time, status, and score
- Support:
  - Global active game
  - Per-overlay `gameId` via URL

**Acceptance Criteria**
- Switching games updates overlays within one poll cycle
- No container restart required

---

### 5.2 Scoreboard Overlay

**Required Elements**
- Home and away abbreviations
- Score
- Quarter
- Game clock
- Possession indicator
- Down and distance
- Ball spot
- Drive summary (plays, yards, TOP)

**Behavior**
- Transparent background
- Scales cleanly at 1080p
- No visual jumping during updates

---

### 5.3 Play-by-Play Overlay (Rich Text)

#### 5.3.1 Token Types

| Token | Description |
|------|-------------|
| `player` | Player names |
| `stat` | Yardage, TD, FG, XP, SAFETY |
| `text` | Remaining descriptive text |
| `penalty` | Penalties |
| `turnover` | INT, fumble |
| `score` | Scoring keywords |

#### 5.3.2 Tokenized Example

```json
{
  "tokens": [
    { "type": "player", "value": "P. Mahomes" },
    { "type": "text", "value": " pass to " },
    { "type": "player", "value": "T. Kelce" },
    { "type": "text", "value": " for " },
    { "type": "stat", "value": "12 yards" }
  ]
}
```

#### 5.3.3 Rendering Rules
- Render tokens as styled spans
- Preserve spacing and punctuation
- Highlight scoring and turnover plays
- No reflow or flicker on refresh

---

### 5.4 Combined Overlay
- Scoreboard and play-by-play together
- Used for intermission or full-screen scenes
- Shares data source and theming

---

## 6. Theme & Customization System

### 6.1 Theme Goals
- No code changes required
- OBS-safe alpha transparency
- Configurable globally or per overlay

### 6.2 Customizable Properties

**Colors**
- Background (RGBA)
- Primary accent
- Secondary accent
- Default text
- Player color
- Stat / yardage color
- Scoring highlight
- Turnover
- Penalty

**Typography**
- Font family
- Font weight
- Size scale

**Layout**
- Compact vs full
- Max play count
- Padding and margins

### 6.3 Theme Storage

```
/config/themes/
  default.json
  dark.json
  minimal.json
```

---

## 7. Backend Requirements

### 7.1 Sportradar Integration
- Schedule
- Game summary
- Play-by-play / timeline
- API key via environment variable only

### 7.2 Polling & Rate Control
- Default polling: 5 seconds
- Centralized polling per game
- Automatic backoff on HTTP 429
- Cache TTL > polling interval

### 7.3 Normalized GameState Model
- gameId
- status
- teams
- score
- quarter
- clock
- possession
- down, distance, ballSpot
- drive summary
- plays (tokenized)

---

## 8. Control Panel

**Features**
- Game list and selection
- Active game control
- Overlay previews
- Copy OBS URLs
- Theme editing
- Toggle overlay features

**Security**
- LAN-only by default
- Optional reverse-proxy auth

---

## 9. OBS Integration
- Browser Source compatible
- Multi-scene safe
- No direct Sportradar calls from OBS
- Stable during scene toggles

---

## 10. Docker / TrueNAS Deployment

### Environment Variables
```
SPORTRADAR_API_KEY
POLL_SECONDS=5
CACHE_TTL=15
PORT=8080
DEFAULT_GAME_ID=
```

### Volumes
- /config (themes, presets)
- /logs (optional)

---

## 11. Error Handling & Fallbacks
- Graceful “Waiting for data” state
- Last-known-good data fallback
- No raw error exposure in overlays

---

## 12. Diagnostics & Monitoring
- Poll status
- Last update timestamp
- API error count
- Active game indicator

---

## 13. Security & Compliance
- No client-side secrets
- Sportradar licensing compliance
- No redistribution of raw data

---

## 14. Performance Requirements

| Metric | Target |
|------|--------|
| Overlay refresh | ≤ 5 seconds |
| API calls | ≤ 12 per minute per game |
| Memory growth | None over 3+ hours |

---

## 15. Definition of Done
- Docker stack deploys cleanly on TrueNAS
- Live playoff game selectable
- Scoreboard and play-by-play visible in OBS
- Token-based color styling works
- Theme customization works live
- Stable for a full-game broadcast