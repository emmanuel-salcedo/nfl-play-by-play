# NFL Play-by-Play Overlay System - Implementation Plan

## Executive Summary

This plan breaks down the PRD into implementable phases, starting with core backend infrastructure and progressing through to OBS-ready overlays and deployment.

**Tech Stack Decision:**
- **Backend:** Python/Flask (consistent with existing projects)
- **Data Layer:** In-memory cache (dict) with optional Redis later
- **Frontend:** Vanilla HTML/CSS/JS (OBS-compatible, no build step)
- **Deployment:** Docker with TrueNAS compatibility

---

## Version Control & Git Workflow

### Git Repository Setup
- [ ] Initialize git repository
- [ ] Create `.gitignore` (Python, Docker, IDE files)
- [ ] Set up branch protection (if using remote)
- [ ] Configure git hooks (optional: pre-commit linting)

### Branching Strategy
- **`main`** - Production-ready code, always deployable
- **`develop`** - Integration branch for features
- **`feature/<phase-name>`** - Feature branches (e.g., `feature/phase-2-sportradar`)
- **`hotfix/<issue>`** - Critical bug fixes
- **`release/v<version>`** - Release preparation branches

### Commit Message Convention
Follow [Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples:**
```
feat(poller): Add Sportradar API client with rate limiting
fix(tokenizer): Correct player name extraction regex
docs(README): Add Docker deployment instructions
refactor(cache): Improve thread-safety in cache manager
```

### Version Numbering (Semantic Versioning)
Format: `MAJOR.MINOR.PATCH`

- **MAJOR**: Breaking changes (API changes, major refactors)
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes, small improvements

**Initial Version:** `0.1.0` (development)
**First Release:** `1.0.0` (MVP complete)

### Tagging Strategy
- Tag releases: `git tag -a v1.0.0 -m "Release v1.0.0: MVP complete"`
- Tag milestones: `git tag -a v0.5.0 -m "Milestone: Core API complete"`
- Use annotated tags for releases
- Push tags: `git push origin --tags`

### Changelog Maintenance
- Maintain `CHANGELOG.md` in root directory
- Update changelog with each release
- Follow [Keep a Changelog](https://keepachangelog.com/) format
- Categories: Added, Changed, Deprecated, Removed, Fixed, Security

### Git Workflow Example
```bash
# Start new feature
git checkout develop
git pull origin develop
git checkout -b feature/phase-2-sportradar

# Make changes and commit
git add .
git commit -m "feat(poller): Add Sportradar API client"

# Push and create PR (if using remote)
git push origin feature/phase-2-sportradar

# Merge to develop, then to main for release
git checkout develop
git merge feature/phase-2-sportradar
git checkout main
git merge develop
git tag -a v0.2.0 -m "Release v0.2.0: Sportradar integration"
```

### Version Control Checklist
- [ ] Initialize git repository
- [ ] Create `.gitignore`
- [ ] Set up initial `CHANGELOG.md`
- [ ] Create `develop` branch
- [ ] Document git workflow in README
- [ ] Set up version tracking (VERSION file or __version__.py)

**Estimated Time:** 1 hour

---

## Phase 1: Foundation & Project Structure

### 1.1 Project Setup
- [ ] Initialize Python project structure
- [ ] Initialize git repository (see Version Control section)
- [ ] Create `requirements.txt` with dependencies
- [ ] Set up Docker configuration (Dockerfile, docker-compose.yml)
- [ ] Create directory structure:
  ```
  nfl-play-by-play-app/
  ├── app.py                 # Main Flask app
  ├── config/
  │   ├── themes/
  │   │   ├── default.json
  │   │   ├── dark.json
  │   │   └── minimal.json
  │   └── __init__.py
  ├── src/
  │   ├── poller.py          # Sportradar polling logic
  │   ├── normalizer.py      # Data normalization
  │   ├── cache.py           # Game state cache
  │   ├── tokenizer.py       # Play-by-play tokenization
  │   └── models.py          # Data models (GameState, etc.)
  ├── templates/
  │   ├── base.html
  │   ├── control_panel.html
  │   ├── overlay_scoreboard.html
  │   ├── overlay_playbyplay.html
  │   └── overlay_combined.html
  ├── static/
  │   ├── css/
  │   │   ├── overlays.css
  │   │   └── control_panel.css
  │   └── js/
  │       ├── overlays.js
  │       └── control_panel.js
  ├── Dockerfile
  ├── docker-compose.yml
  ├── requirements.txt
  ├── README.md
  ├── CHANGELOG.md
  ├── .gitignore
  └── VERSION (or src/__version__.py)
  ```

### 1.2 Core Dependencies
```python
Flask==3.0.0
requests==2.31.0
python-dotenv==1.0.0
```

**Estimated Time:** 1-2 hours

---

## Phase 2: Sportradar Integration & Data Models

### 2.1 Data Models (`src/models.py`)
- [ ] `GameState` class:
  - gameId, status, teams (home/away), score
  - quarter, clock, possession
  - down, distance, ballSpot
  - currentDrive (plays, yards, timeOfPossession)
  - plays[] (tokenized play-by-play)
- [ ] `Team` class: abbreviation, name, color (optional)
- [ ] `Play` class: description, tokens[], timestamp, quarter

### 2.2 Sportradar API Client (`src/poller.py`)
- [ ] Research Sportradar NFL API endpoints:
  - Schedule endpoint (playoff games)
  - Game summary endpoint
  - Play-by-play/timeline endpoint
- [ ] Implement API client with:
  - Rate limiting (max 12 calls/min per game)
  - HTTP 429 backoff (exponential)
  - Error handling
  - Environment variable for API key
- [ ] Test with mock data or API sandbox

### 2.3 Normalizer (`src/normalizer.py`)
- [ ] Convert Sportradar JSON → GameState
- [ ] Handle different game statuses (scheduled, in-progress, final)
- [ ] Extract possession, down/distance, ball spot
- [ ] Build drive summaries
- [ ] Handle edge cases (overtime, delays, etc.)

**Estimated Time:** 4-6 hours

---

## Phase 3: Caching & Polling System

### 3.1 Cache Manager (`src/cache.py`)
- [ ] In-memory dict: `{gameId: GameState}`
- [ ] TTL tracking (default 15 seconds)
- [ ] Last update timestamps
- [ ] Thread-safe operations (if needed)
- [ ] Methods: `get(gameId)`, `set(gameId, state)`, `get_all()`, `clear_expired()`

### 3.2 Poller Service (`src/poller.py` - extended)
- [ ] Background thread/async polling loop
- [ ] Configurable poll interval (default 5 seconds)
- [ ] Poll active games only (or scheduled games near start)
- [ ] Update cache after successful fetch
- [ ] Logging for diagnostics
- [ ] Graceful shutdown

### 3.3 Integration with Flask
- [ ] Start poller thread on app startup
- [ ] Global active game tracking
- [ ] Per-overlay gameId override via URL params

**Estimated Time:** 3-4 hours

---

## Phase 4: Play-by-Play Tokenization

### 4.1 Tokenizer (`src/tokenizer.py`)
- [ ] Parse play descriptions into tokens
- [ ] Token types:
  - `player`: Extract player names (regex patterns)
  - `stat`: Yardage, TD, FG, XP, SAFETY
  - `penalty`: Penalty keywords
  - `turnover`: INT, fumble, etc.
  - `score`: Scoring keywords
  - `text`: Everything else
- [ ] Preserve spacing and punctuation
- [ ] Handle edge cases (special teams, two-point conversions, etc.)

### 4.2 Tokenization Rules
- Player name patterns: "First Last", "F. Last", "Last"
- Stat patterns: "X yards", "touchdown", "field goal", etc.
- Scoring detection: "TD", "touchdown", "field goal", "safety"
- Turnover detection: "intercepted", "fumble", "recovered"

**Estimated Time:** 4-5 hours (complex regex/parsing)

---

## Phase 5: REST API

### 5.1 API Endpoints (`app.py`)
- [ ] `GET /api/games` - List all games (schedule)
- [ ] `GET /api/game/<gameId>` - Get specific game state
- [ ] `GET /api/game/active` - Get active/default game state
- [ ] `GET /api/status` - Poller status, diagnostics
- [ ] `POST /api/game/active` - Set active game (control panel)

### 5.2 Response Format
- JSON responses
- Consistent error handling (404, 500, etc.)
- CORS headers (if needed for OBS)
- No API keys in responses

**Estimated Time:** 2-3 hours

---

## Phase 6: Overlay Templates (Frontend)

### 6.1 Base Template (`templates/base.html`)
- [ ] OBS-friendly structure
- [ ] Theme injection system
- [ ] Auto-refresh mechanism (polling API)
- [ ] No flicker on updates (smooth transitions)

### 6.2 Scoreboard Overlay (`templates/overlay_scoreboard.html`)
- [ ] Layout: Home | Away, Score, Quarter, Clock
- [ ] Possession indicator (arrow/icon)
- [ ] Down & Distance display
- [ ] Ball spot
- [ ] Drive summary (plays, yards, TOP)
- [ ] Transparent background
- [ ] Responsive to 1080p
- [ ] CSS animations for updates

### 6.3 Play-by-Play Overlay (`templates/overlay_playbyplay.html`)
- [ ] Render tokenized plays
- [ ] Color-coded tokens (player, stat, text, etc.)
- [ ] Max play count (configurable)
- [ ] Scroll/fade for new plays
- [ ] Highlight scoring/turnover plays
- [ ] Smooth updates (no reflow)

### 6.4 Combined Overlay (`templates/overlay_combined.html`)
- [ ] Scoreboard + Play-by-Play layout
- [ ] Shared theming
- [ ] Optimized for full-screen/intermission

### 6.5 JavaScript (`static/js/overlays.js`)
- [ ] Fetch game state from API
- [ ] Update DOM efficiently
- [ ] Handle "waiting for data" state
- [ ] Error handling (fallback to last-known-good)
- [ ] Support `?gameId=xxx` URL parameter

**Estimated Time:** 6-8 hours

---

## Phase 7: Theme System

### 7.1 Theme Engine (`src/theme_engine.py`)
- [ ] Load themes from `/config/themes/*.json`
- [ ] Default theme fallback
- [ ] Theme structure:
  ```json
  {
    "colors": {
      "background": "rgba(0,0,0,0.8)",
      "primary": "#ffffff",
      "player": "#4a9eff",
      "stat": "#ffd700",
      "text": "#cccccc",
      "score": "#00ff00",
      "turnover": "#ff4444",
      "penalty": "#ffaa00"
    },
    "typography": {
      "fontFamily": "Arial, sans-serif",
      "fontWeight": "bold",
      "baseSize": "16px"
    },
    "layout": {
      "compact": false,
      "maxPlays": 10,
      "padding": "10px"
    }
  }
  ```

### 7.2 Theme Injection
- [ ] Inject CSS variables from theme
- [ ] Support per-overlay theme via URL (`?theme=dark`)
- [ ] Live theme switching (control panel)

### 7.3 Default Themes
- [ ] `default.json` - Balanced, readable
- [ ] `dark.json` - Dark mode optimized
- [ ] `minimal.json` - Minimal styling

**Estimated Time:** 3-4 hours

---

## Phase 8: Control Panel

### 8.1 Control Panel UI (`templates/control_panel.html`)
- [ ] Game list with status, scores, start times
- [ ] Active game selector
- [ ] Overlay previews (iframes or screenshots)
- [ ] Copy OBS URL buttons
- [ ] Theme selector/editor
- [ ] Diagnostics panel (poll status, last update, errors)

### 8.2 Control Panel JavaScript (`static/js/control_panel.js`)
- [ ] Fetch and display games
- [ ] Set active game
- [ ] Theme editing (live preview)
- [ ] Generate OBS URLs with parameters
- [ ] Display diagnostics

### 8.3 OBS URL Format
```
http://localhost:8080/overlay/scoreboard?gameId=xxx&theme=dark
http://localhost:8080/overlay/playbyplay?gameId=xxx
http://localhost:8080/overlay/combined
```

**Estimated Time:** 4-5 hours

---

## Phase 9: Error Handling & Resilience

### 9.1 Error States
- [ ] "Waiting for data" overlay state
- [ ] Last-known-good data fallback
- [ ] Graceful API failure handling
- [ ] No raw errors exposed to overlays

### 9.2 Polling Resilience
- [ ] Retry logic for transient failures
- [ ] Exponential backoff on 429
- [ ] Continue polling other games if one fails
- [ ] Logging for debugging

### 9.3 Overlay Stability
- [ ] No flicker during updates
- [ ] Smooth transitions
- [ ] Handle missing data gracefully
- [ ] OBS scene switching stability

**Estimated Time:** 2-3 hours

---

## Phase 10: Docker & Deployment

### 10.1 Dockerfile
- [ ] Python 3.11+ base image
- [ ] Install dependencies
- [ ] Copy application files
- [ ] Expose port 8080
- [ ] Health check endpoint

### 10.2 docker-compose.yml
- [ ] Service definition
- [ ] Environment variables:
  - `SPORTRADAR_API_KEY`
  - `POLL_SECONDS=5`
  - `CACHE_TTL=15`
  - `PORT=8080`
  - `DEFAULT_GAME_ID=`
- [ ] Volume mounts:
  - `/config` → themes directory
  - `/logs` → optional logging
- [ ] Port mapping: `8080:8080`

### 10.3 TrueNAS Compatibility
- [ ] Test deployment
- [ ] Document environment setup
- [ ] Network configuration notes

**Estimated Time:** 2-3 hours

---

## Phase 11: Testing & Validation

### 11.1 Unit Tests
- [ ] Tokenizer tests (various play descriptions)
- [ ] Normalizer tests (Sportradar → GameState)
- [ ] Cache tests
- [ ] API endpoint tests

### 11.2 Integration Tests
- [ ] End-to-end polling → API → overlay
- [ ] Game switching
- [ ] Theme switching
- [ ] Error scenarios

### 11.3 OBS Testing
- [ ] Load overlays in OBS Browser Source
- [ ] Test scene switching
- [ ] Verify transparency
- [ ] Check performance (memory, CPU)
- [ ] Multi-hour stability test

**Estimated Time:** 4-6 hours

---

## Phase 12: Documentation & Polish

### 12.1 Documentation
- [ ] README.md with setup instructions
- [ ] API documentation
- [ ] Theme customization guide
- [ ] OBS setup guide
- [ ] Troubleshooting section
- [ ] Update CHANGELOG.md for release
- [ ] Tag release version

### 12.2 Code Quality
- [ ] Code comments
- [ ] Type hints (Python)
- [ ] Linting/formatting
- [ ] Remove debug code

**Estimated Time:** 2-3 hours

---

## Implementation Priority & Timeline

### MVP (Minimum Viable Product)
**Phases 1-6, 10** - Core functionality to display live data in OBS
- Estimated: 20-30 hours

### Full Feature Set
**All Phases** - Complete system with control panel, theming, diagnostics
- Estimated: 40-50 hours

### Recommended Order
1. **Phase 1** - Foundation (start here)
2. **Phase 2** - Data integration (critical path)
3. **Phase 3** - Polling system (critical path)
4. **Phase 5** - REST API (needed for overlays)
5. **Phase 6** - Overlay templates (user-facing)
6. **Phase 4** - Tokenization (enhancement)
7. **Phase 7** - Theme system (enhancement)
8. **Phase 8** - Control panel (convenience)
9. **Phase 9** - Error handling (polish)
10. **Phase 10** - Docker (deployment)
11. **Phase 11** - Testing (quality)
12. **Phase 12** - Documentation (completion)

---

## Technical Decisions & Considerations

### Sportradar API Research Needed
- [ ] Verify exact endpoint URLs and formats
- [ ] Confirm rate limits (12/min assumption)
- [ ] Check authentication method
- [ ] Understand data structure for playoffs
- [ ] Test with sample responses

### Tokenization Complexity
- Play descriptions vary widely
- May need machine learning or extensive regex
- Start with common patterns, iterate
- Consider fallback to plain text if tokenization fails

### Performance Considerations
- In-memory cache is fine for single instance
- Consider Redis if scaling to multiple instances
- Minimize DOM updates in overlays
- Use CSS transitions for smooth updates

### Security
- Never expose API key to frontend
- Validate gameId inputs
- Sanitize theme data
- Rate limit control panel endpoints (optional)

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Sportradar API changes | Abstract API client, easy to update |
| Tokenization accuracy < 95% | Start simple, iterate based on real data |
| Rate limit issues | Implement backoff, monitor closely |
| OBS compatibility issues | Test early, use standard web tech |
| Memory leaks in long streams | Profile, use weak references, test 3+ hours |

---

## Next Steps

1. Review and approve this plan
2. Research Sportradar NFL API documentation
3. Begin Phase 1: Project structure setup
4. Set up development environment
5. Create initial todo list for Phase 1

