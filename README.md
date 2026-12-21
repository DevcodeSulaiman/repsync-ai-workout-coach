# RepSync: AI workout coach

[![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Database](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-2EA043)](#technology-stack)
[![CLI](https://img.shields.io/badge/Interface-CLI%20%7C%20WhatsApp%20(Claude%20Code)-6E40C9)](#how-it-works)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**A local-first, zero-dependency Python fitness coach CLI that pairs with Claude Code and WhatsApp for natural-language workout, nutrition, sleep, and progressive overload tracking.**

RepSync turns your own machine—or a low-cost cloud VM—into a private fitness tracking backend. It stores every meal, weigh-in, sleep entry, workout session, and lift in a single local SQLite database, while providing smart workout suggestions, weekly catch-up plans, and automated reminders. It is built for developers and fitness enthusiasts who want full ownership of their health data without paid SaaS subscriptions or bloated dependencies.

> **Core Capability:** Run it standalone as a pure Python CLI with **zero third-party pip packages**, or connect it to Claude Code + a WhatsApp channel plugin to log meals from photos, ask for equipment-aware workouts, and receive scheduled check-ins.

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Quick Start](#quick-start)
- [Demo and Screenshots](#demo-and-screenshots)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [CLI Command Reference](#cli-command-reference)
- [Project Scope & Verified Metrics](#project-scope--verified-metrics)
- [FAQ](#faq)
- [Limitations and Known Issues](#limitations-and-known-issues)
- [Supported Platforms](#supported-platforms)
- [For Developers](#for-developers)
- [Roadmap](#roadmap)
- [License](#license)
- [Author](#author)

---

## Features

### Tracking & Logging
- **Nutrition Logging (`log-food`)** — Records meal descriptions, calories, protein, carbs, fat, optional image paths, and notes, immediately displaying updated daily totals.
- **Body Weight Tracking (`log-weight`, `weight-trend`)** — Logs body weight in kilograms (with schema support for full smart-scale composition metrics) and prints chronological trends with net change.
- **Workout Session Logging (`log-workout`, `last-workout`)** — Captures workout location, target muscle group, duration, performed exercises (text or JSON), and notes.
- **Sleep Tracking (`log-sleep`, `sleep-trend`)** — Logs sleep date, bedtime, wake time, duration, quality (`good`, `ok`, `bad`), and notes, plus rolling averages.
- **Progressive Overload Tracking (`log-exercise`, `strength-trend`)** — Logs per-exercise weight (lbs), sets, reps, and optional RPE (1–10) to track first-vs-latest strength gains across sessions.

### Smart Coaching & Planning
- **Sleep-Adjusted Workout Generator (`suggest-workout`)** — Builds warm-up, main workout, and cool-down plans using your configured gym equipment and `src/exercises.md`, prioritizes overdue muscle groups (5+ days since last trained), and scales sets/reps based on your 3-day average sleep duration.
- **Weekly Rescheduling Planner (`weekly-plan`)** — Compares completed sessions against your weekly frequency target, lists trained vs. untrained muscle groups, flags overdue areas, and suggests catch-up combinations.
- **Daily & Weekly Rollups (`quick-status`, `daily-summary`, `weekly-summary`)** — Aggregates today's intake against `config/profile.json` targets, summarizes 7-day nutrition and workout history, and provides an at-a-glance status snapshot.

### Engineering & Integration
- **Zero External Python Dependencies** — Built strictly on the Python standard library (`sqlite3`, `argparse`, `json`, `re`, `random`, `datetime`, `os`, `sys`).
- **Layered Configuration Resolution** — Resolves paths cleanly in order of precedence: CLI flags (`--db`, `--profile`, `--exercises`) → environment variables → project-root `.env` → built-in defaults.
- **Standalone Database Layer** — `src/db_manager.py` isolates all SQLite operations into stateless functions accepting `db_path`, enabling reuse outside the CLI.
- **Optional WhatsApp & Cron Automation** — Includes a coach persona prompt template (`config/group-config.example.md`) and Bash scripts (`cron/workout-reminder.sh`, `cron/install-cron.sh`) for automated morning and evening check-ins via Claude Code's WhatsApp channel plugin.

---

## How It Works

1. **Input** — You interact either directly in the terminal (`python3 src/fitness-cli.py ...`) or through WhatsApp messages/photos handled by Claude Code.
2. **Configuration Loading** — `src/fitness-cli.py` loads optional `.env` variables from the project root, checks environment variables, and applies any `--db`, `--profile`, or `--exercises` CLI flags.
3. **Database Auto-Initialization** — Every command calls `ensure_db()`, creating the SQLite tables (`body_metrics`, `food_logs`, `sleep_logs`, `workout_logs`, `exercise_logs`) if they do not already exist.
4. **Processing & Smart Logic** — Commands read/write SQLite through `src/db_manager.py`. Smart commands (`suggest-workout`, `weekly-plan`, `daily-summary`) combine database history with `config/profile.json` and `src/exercises.md`.
5. **Output & Reminders** — Results print in concise, human- and LLM-readable text. On Linux/macOS, `cron/workout-reminder.sh` runs `quick-status` and `last-workout` on a schedule and passes them to Claude Code to compose a personalized WhatsApp message.

```mermaid
flowchart TD
    A["User Input\n(Terminal CLI or WhatsApp)"] --> B{"Entry Path"}
    B -->|Direct CLI| C["src/fitness-cli.py\n(argparse subcommands)"]
    B -->|WhatsApp Plugin| D["Claude Code\n(group-config.md persona)"]
    D -->|Executes commands| C

    C --> E["Config Resolution\nCLI Flags > Env > .env > Defaults"]
    E --> F["config/profile.json\n(Goals, targets, equipment)"]
    E --> G["src/exercises.md\n(66 entries, 7 groups)"]
    E --> H["src/db_manager.py\n(Stateless SQLite CRUD)"]
    H <--> I[("data/fitness.db\n(5 SQLite tables)")]

    C --> J["Formatted Output\n(Summaries, trends, workout plans)"]
    J -->|Direct mode| K["Terminal stdout"]
    J -->|Agent mode| D
    D --> L["WhatsApp Reply"]

    M["cron/workout-reminder.sh\n(10:00 AM / 7:30 PM)"] -->|quick-status & last-workout| C
    M -->|Status prompt| D
```

---

## Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| Programming Languages | Python 3 (CI: 3.12, 3.13), Bash | Core CLI, database layer, setup, and cron automation |
| Database | SQLite (`sqlite3` stdlib) | Local, single-file relational storage (`data/fitness.db`) |
| CLI Framework | Python `argparse` (stdlib) | Subcommand parsing, global path overrides, and help text |
| Configuration | JSON, `.env`, Markdown | User profile (`profile.json`), env vars, and exercise catalog (`exercises.md`) |
| AI / Agent Integration *(Optional)* | Claude Code CLI + WhatsApp channel plugin | Natural-language logging, photo estimation, and coaching persona |
| Scheduling *(Optional)* | `cron` (Linux/macOS) | Twice-daily automated reminder execution |
| CI / Automation | GitHub Actions | Smoke-testing CLI commands on Ubuntu (Python 3.12 & 3.13) |
| Documentation | Markdown, Mermaid | Architecture, setup, command reference, and diagrams |

---

## Quick Start

### Prerequisites

- **Python 3.8+** installed (Python **3.12** or **3.13** recommended — matches CI)
- **Optional (for WhatsApp mode only):** Node.js 18+, [Bun](https://bun.sh), [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code/getting-started), and the [WhatsApp channel plugin](https://github.com/Rich627/whatsapp-claude-plugin)
- **No `pip install` required** — all core dependencies are in the Python standard library

### 1. Clone the Repository

```bash
git clone https://github.com/DevcodeSulaiman/repsync-ai-workout-coach.git
cd repsync-ai-workout-coach
```

### 2. Initialize Config & Database

#### Option A: Automated Setup (Linux / macOS / WSL)

```bash
chmod +x setup.sh
./setup.sh
```

`setup.sh` checks your Python version, creates `.env` and `config/profile.json` from templates, creates `data/`, initializes `data/fitness.db`, and optionally prompts to install cron jobs.

#### Option B: Manual Setup (Windows PowerShell)

```powershell
Copy-Item config\.env.example .env
Copy-Item config\profile.example.json config\profile.json
New-Item -ItemType Directory -Force -Path data | Out-Null
python src\db_manager.py data\fitness.db
```

### 3. Customize Your Profile

Edit `config/profile.json` to set your:
- `fitness_goals.primary_goal` and `target_weight_kg`
- `nutrition_targets` (`calories_per_day`, `protein_g_per_day`, `carbs_g_per_day`, `fat_g_per_day`)
- `workout_preferences.frequency_per_week` and `preferred_muscle_group_rotation`
- `workout_preferences.gym_locations` with your available equipment `categories` (`Barbell`, `Dumbbell`, `Cable`, `Machine`, `Bodyweight`)

### 4. Verify the Installation

```bash
# Linux / macOS
python3 src/fitness-cli.py --help
python3 src/fitness-cli.py quick-status

# Windows PowerShell
python src\fitness-cli.py --help
python src\fitness-cli.py quick-status
```

### 5. Optional: Connect Claude Code + WhatsApp

For full WhatsApp integration, scheduled reminders, and cloud hosting (e.g., AWS Lightsail or Oracle Cloud Free Tier), see the dedicated guides:
- [docs/SETUP.md](docs/SETUP.md) — Detailed setup walkthrough
- [docs/CLAUDE_CODE_SETUP.md](docs/CLAUDE_CODE_SETUP.md) — Claude Code + WhatsApp channel plugin setup
- [docs/AWS_SETUP.md](docs/AWS_SETUP.md) — Running 24/7 on a cloud VM

---

## Demo and Screenshots

The screenshots below are real WhatsApp conversations captured from the repository's `assets/demo/` folder demonstrating the RepSync: AI workout coach agent workflow (powered by the CLI backend and a linked WhatsApp chat).

> **Note:** Filenames below are referenced exactly as stored in `assets/demo/`. See [Limitations and Known Issues](#limitations-and-known-issues) regarding a few mismatched filenames vs. image contents.

### 1. Daily Status Snapshot

Ask *"Hey Coach, what's my status?"* to receive a quick summary combining weight, last workout, sleep, and today's calorie/protein intake with actionable nudges.

<img src="assets/demo/01-status.jpg" alt="Daily status snapshot in WhatsApp" width="280">

### 2. Food Photo Logging & Macro Estimation

Send a meal photo (*"My lunch"*) and the coach estimates calories and macros, logs the entry via `log-food`, and updates your running daily total.

<img src="assets/demo/02-food.jpg" alt="Food photo recognition and calorie logging" width="280">

### 3. Weight Logging & Trend Analysis

Send a quick weigh-in (*"My weight is 130"*) to convert/log the measurement, display recent entries, and show progress toward your goal weight.

<img src="assets/demo/04-workout.jpg" alt="Weight logging and trend output in WhatsApp" width="280">

### 4. Sleep-Adjusted Workout Suggestion

Ask *"What should I train today?"* to get a tailored workout plan factoring in your 3-day sleep average, overdue muscle groups, warm-up/cool-down, and equipment.

<img src="assets/demo/03-weight.jpg" alt="Smart workout suggestion based on sleep and overdue muscles" width="280">

### 5. Gym Equipment Recognition & Instructions

Snap a photo of an unfamiliar gym machine (*"How to use it"*) to identify the machine, its modes, and receive step-by-step setup and form tips.

<img src="assets/demo/05-equipment.jpg" alt="Gym machine identification in WhatsApp" width="280"> <img src="assets/demo/07-maps.jpg" alt="Step-by-step equipment usage instructions and form tips" width="280">

### 6. Target-Aware Restaurant Recommendations, Maps & Ordering

Ask for restaurant ideas based on your remaining calorie and protein targets, find the nearest location via Google Maps link, and get a customized order breakdown.

<img src="assets/demo/06-restaurant.jpg" alt="Restaurant recommendations matching remaining macro targets" width="280"> <img src="assets/demo/09-extra.jpg" alt="Nearest restaurant lookup with Google Maps link" width="280"> <img src="assets/demo/08-order.jpg" alt="Optimized restaurant order breakdown" width="280">

---

## System Architecture

### Major Components

| Component | File | Responsibility |
| :--- | :--- | :--- |
| **CLI Layer** | `src/fitness-cli.py` | Parses subcommands via `argparse`, resolves config/env paths, implements `suggest-workout` and `weekly-plan`, and formats terminal output. |
| **Database Layer** | `src/db_manager.py` | Manages schema creation and CRUD/aggregation queries for all 5 SQLite tables. Can be imported or run standalone to initialize a DB. |
| **Exercise Catalog** | `src/exercises.md` | Markdown knowledge base parsed by `_parse_exercises_md()` into `{muscle_group: {equipment_type: [exercises]}}`. |
| **User Profile** | `config/profile.json` | Stores user goals, nutrition targets, muscle rotation, and gym location equipment categories (gitignored template: `config/profile.example.json`). |
| **Coach Persona** | `config/group-config.example.md` | Defines tone, boundaries, accountability rules, and CLI tool instructions for the WhatsApp agent. |
| **Reminder Automation** | `cron/workout-reminder.sh`, `cron/install-cron.sh` | Fetches `quick-status` and `last-workout`, invokes `claude -p` with the WhatsApp plugin, and installs 10:00 AM / 7:30 PM cron entries. |

### Architecture Diagram

```mermaid
flowchart LR
    subgraph User_Layer["User & Channels"]
        TERM["Terminal / Shell"]
        WA["WhatsApp Chat"]
    end

    subgraph Agent_Layer["Optional AI Agent"]
        CC["Claude Code CLI"]
        GC["group-config.md"]
        CC --- GC
    end

    subgraph App_Layer["Core Application (src/)"]
        CLI["fitness-cli.py"]
        DBM["db_manager.py"]
        EX["exercises.md"]
        CLI --> DBM
        CLI --> EX
    end

    subgraph Storage_Layer["Local Persistence"]
        DB[("data/fitness.db")]
        PROF["config/profile.json"]
        ENV[".env"]
        DBM --> DB
        CLI --> PROF
        CLI --> ENV
    end

    subgraph Automation_Layer["Scheduling (cron/)"]
        INST["install-cron.sh"]
        REM["workout-reminder.sh"]
        INST --> REM
        REM --> CLI
        REM --> CC
    end

    TERM --> CLI
    WA <--> CC
    CC --> CLI
```

### Database Schema

All data resides in a single SQLite file (`data/fitness.db`) with five independent tables (no foreign keys by design—tables are correlated at query time by timestamp or muscle group name).

```mermaid
erDiagram
    body_metrics {
        int id PK
        datetime timestamp
        datetime fetch_timestamp
        real weight_kg
        real body_fat
        real bmi
        real muscle_mass
        real water_percentage
        real bone_mass
        real basal_metabolism
        real visceral_fat
        real protein
    }

    food_logs {
        int id PK
        datetime timestamp
        text food_description
        real calories
        real protein_g
        real carbs_g
        real fat_g
        text image_path
        text notes
    }

    sleep_logs {
        int id PK
        datetime timestamp
        text sleep_date
        text bedtime
        text wake_time
        real duration_hours
        text quality
        text notes
    }

    workout_logs {
        int id PK
        datetime timestamp
        text location
        text target_muscle
        int duration_minutes
        text exercises_json
        text notes
    }

    exercise_logs {
        int id PK
        datetime timestamp
        text exercise_name
        text muscle_group
        real weight_lbs
        int sets
        int reps
        real rpe
        text notes
    }
```

---

## Project Structure

```text
repsync-ai-workout-coach/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CLI smoke tests (Python 3.12, 3.13)
├── assets/
│   └── demo/                         # Real WhatsApp conversation screenshots (01-09 .jpg)
├── config/
│   ├── .env.example                  # Environment variable template
│   ├── group-config.example.md       # Coach persona & CLI tool prompt for WhatsApp agent
│   └── profile.example.json          # User profile template (goals, macros, equipment)
├── cron/
│   ├── install-cron.sh               # Interactive installer for morning/evening cron jobs
│   └── workout-reminder.sh           # Fetches status and sends WhatsApp reminder via Claude
├── docs/
│   ├── ARCHITECTURE.md               # Deep-dive component and data-flow documentation
│   ├── AWS_SETUP.md                  # Cloud VM deployment guide (Lightsail, Oracle Free Tier)
│   ├── CLAUDE_CODE_SETUP.md          # Claude Code + WhatsApp channel plugin walkthrough
│   ├── COMMANDS.md                   # Extended CLI command reference with examples
│   └── SETUP.md                      # Detailed step-by-step installation guide
├── src/
│   ├── db_manager.py                 # Standalone SQLite initialization and CRUD module
│   ├── exercises.md                  # Exercise catalog (66 entries, 7 groups, 5 equipment types)
│   └── fitness-cli.py                # Main CLI entry point (14 subcommands)
├── .gitignore                        # Ignores data/, *.db, .env, config/profile.json, logs
├── LICENSE                           # MIT License
├── README.md                         # Project documentation
├── requirements.txt                  # Standard library only (optional deps commented out)
└── setup.sh                          # One-click Linux/macOS setup script
```

---

## Configuration

### Environment Variables (`.env`)

Copy `config/.env.example` to `.env` in the project root. Values can also be overridden with global CLI flags (`--db`, `--profile`, `--exercises`).

| Variable | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `AFC_DB_PATH` | Path to the SQLite database file | No | `data/fitness.db` |
| `AFC_PROFILE_PATH` | Path to the user profile JSON file | No | `config/profile.json` |
| `AFC_EXERCISES_PATH` | Path to the exercise catalog Markdown file | No | `src/exercises.md` |
| `AFC_TIMEZONE` | User timezone (e.g. `America/New_York`) | No | `""` (system local time) |
| `AFC_WHATSAPP_CHAT_ID` | Target WhatsApp group chat ID (e.g. `your-group-id@g.us`) | Only for `cron/workout-reminder.sh` | None |

> **Privacy:** `.gitignore` excludes `.env`, `config/profile.json`, `data/`, `*.db`, and `*.log` so personal data and identifiers stay local.

### Global CLI Flags

| Flag | Overrides | Description |
| :--- | :--- | :--- |
| `--db PATH` | `AFC_DB_PATH` | Custom SQLite database path |
| `--profile PATH` | `AFC_PROFILE_PATH` | Custom user profile JSON path |
| `--exercises PATH` | `AFC_EXERCISES_PATH` | Custom `exercises.md` path |

---

## Usage Examples

> **Note:** Outputs below are illustrative examples formatted directly from `src/fitness-cli.py`.

### Log a Daily Routine

```bash
# Log last night's sleep
python3 src/fitness-cli.py log-sleep 2026-01-15 23:30 07:00 7.5 --quality good

# Log body weight (kg)
python3 src/fitness-cli.py log-weight 71.2

# Log a meal: <description> <calories> <protein_g> <carbs_g> <fat_g>
python3 src/fitness-cli.py log-food "Chicken breast and rice" 550 45 60 12 --notes "lunch"

# Log an individual exercise for progressive overload (lbs)
python3 src/fitness-cli.py log-exercise "Bench Press" "Chest" 135 3 10 --rpe 8

# Log a completed workout session
python3 src/fitness-cli.py log-workout "My Gym" "Chest" 40 "Bench Press 3x10, Push-ups 3x15"
```

### Query Summaries & Get a Workout Plan

```bash
# Quick snapshot across all tables
python3 src/fitness-cli.py quick-status

# Daily nutrition vs. profile targets
python3 src/fitness-cli.py daily-summary

# Generate a 45-minute push-day suggestion
python3 src/fitness-cli.py suggest-workout --duration 45 --focus push

# Check weekly frequency and catch-up recommendations
python3 src/fitness-cli.py weekly-plan

# Check strength progression for all exercises or one exercise
python3 src/fitness-cli.py strength-trend
python3 src/fitness-cli.py strength-trend "Bench Press" --limit 10
```

**Illustrative `quick-status` output:**

```text
Quick status:
  Last workout:    2026-01-15 - Chest (40 min)
  Latest weight:   71.2 kg (2026-01-15)
  Last sleep:      2026-01-15 -- 23:30 to 07:00 (7.5h) (good)
  Today's meals:   1
  Today's calories: 550.0 kcal
```

Supported `--focus` aliases in `suggest-workout`: `chest`, `back`, `legs`, `shoulders`, `biceps`, `triceps`, `arms`, `core`, `abs`, `upper`, `lower`, `push`, `pull`.

---

## CLI Command Reference

This project exposes a command-line interface (`src/fitness-cli.py`) rather than an HTTP REST API.

| Command | Positional Arguments | Optional Flags | Purpose |
| :--- | :--- | :--- | :--- |
| `log-food` | `description calories protein_g carbs_g fat_g` | `--image`, `--notes` | Log a meal and display today's totals |
| `log-weight` | `weight_kg` | — | Log body weight (kg) and show recent history |
| `log-workout` | `location target_muscle duration_min exercises_json` | `--notes` | Log a completed workout session |
| `log-sleep` | `sleep_date bedtime wake_time duration_hours` | `--quality {good,ok,bad}`, `--notes` | Log sleep and show 7-day average |
| `log-exercise` | `exercise_name muscle_group weight_lbs sets reps` | `--rpe`, `--notes` | Log lift details for progressive overload |
| `daily-summary` | `[date]` | — | Show nutrition totals vs. profile targets |
| `weekly-summary` | — | — | Show last 7 days of nutrition and workouts |
| `weight-trend` | `[days]` (default `14`) | — | Show recent weight entries and net change |
| `sleep-trend` | `[days]` (default `7`) | — | Show sleep history and average duration |
| `quick-status` | — | — | At-a-glance snapshot across all tables |
| `last-workout` | — | — | Details and days-ago for latest session |
| `suggest-workout` | — | `--duration`, `--focus` | Generate equipment- & sleep-aware workout |
| `strength-trend` | `[exercise_name]` | `--limit` (default `10`) | Show first-vs-latest strength progress |
| `weekly-plan` | — | — | Weekly target progress & catch-up advice |

For detailed argument notes and extra examples, see [docs/COMMANDS.md](docs/COMMANDS.md).

---

## Project Scope & Verified Metrics

No model-accuracy benchmarks or runtime latency claims are made—this is a rule-based CLI backed by SQLite. Verified codebase metrics:

| Metric | Value | Source |
| :--- | :--- | :--- |
| Third-party Python packages required | `0` (stdlib only) | `requirements.txt` |
| CLI subcommands | `14` | `src/fitness-cli.py` |
| SQLite tables | `5` | `src/db_manager.py` |
| Exercise catalog entries | `66` (63 unique names) | `src/exercises.md` |
| Muscle groups covered | `7` (Chest, Back, Shoulders, Biceps, Triceps, Legs, Core) | `src/exercises.md` |
| Equipment categories | `5` (Barbell, Dumbbell, Cable, Machine, Bodyweight) | `src/exercises.md` |
| CI smoke-test invocations | `16` per Python version | `.github/workflows/ci.yml` |

---

## FAQ

<details>
<summary><strong>1. Do I need Claude Code or WhatsApp to use RepSync: AI workout coach?</strong></summary>

No. The core CLI (`src/fitness-cli.py`) and database layer (`src/db_manager.py`) work completely standalone with Python's standard library. Claude Code and the WhatsApp channel plugin are only needed if you want conversational logging, photo estimation, and automated WhatsApp reminders.
</details>

<details>
<summary><strong>2. Do I need to install any pip packages?</strong></summary>

No. `requirements.txt` contains no active dependencies; optional packages (`pytz`, `pytest`) are commented out.
</details>

<details>
<summary><strong>3. Where is my personal health data stored?</strong></summary>

Everything is stored locally in `data/fitness.db` (or the path set via `AFC_DB_PATH` / `--db`). No data is sent to any external server when using the standalone CLI. If you enable the optional Claude Code + WhatsApp integration, message content and selected status outputs are sent to Anthropic's API as part of generating responses.
</details>

<details>
<summary><strong>4. How does it cost to run?</strong></summary>

The standalone CLI is free. Optional automated reminders rely on your Claude Code subscription/API usage (~2 invocations/day with the default cron schedule), and optional 24/7 hosting ranges from free tiers (e.g., Oracle Cloud Always Free) to low-cost VMs documented in [docs/AWS_SETUP.md](docs/AWS_SETUP.md).
</details>

<details>
<summary><strong>5. Can I customize the exercises or add my own gym equipment?</strong></summary>

Yes. Edit `src/exercises.md` following the `## Muscle Group` → `### Equipment: Type` → `- Exercise Name` hierarchy, and update `workout_preferences.gym_locations` in `config/profile.json`.
</details>

<details>
<summary><strong>6. Why are body weights in kg while exercise weights are in lbs?</strong></summary>

That is how the current CLI schema is implemented: `body_metrics.weight_kg` tracks body weight in kilograms, while `exercise_logs.weight_lbs` tracks lift weights in pounds.
</details>

---

## Limitations and Known Issues

- **Mixed Units** — Body weight uses kilograms (`log-weight`), whereas individual exercise tracking uses pounds (`log-exercise`).
- **Bash/Cron Scripts Are Unix-Specific** — `setup.sh`, `cron/install-cron.sh`, and `cron/workout-reminder.sh` require Bash and `cron` (Linux, macOS, or WSL on Windows). On native Windows, run the Python CLI manually or schedule with Task Scheduler.
- **Single-Location Equipment Selection** — `cmd_suggest_workout` reads only the first entry under `workout_preferences.gym_locations` in `config/profile.json` and breaks out of the loop.
- **`AFC_TIMEZONE` Is Loaded but Unused** — Both `src/fitness-cli.py` and `cron/workout-reminder.sh` read `AFC_TIMEZONE`, but date queries still rely on SQLite `'localtime'` and `datetime.now()`.
- **Bare `--db` Filename Edge Case** — Passing a bare filename without a directory (e.g., `--db fitness.db`) causes `os.makedirs("", exist_ok=True)` in `ensure_db()` to fail; pass a path with a directory such as `./fitness.db` or `data/fitness.db`.
- **`db_manager.py` Error Path** — In `finally: if conn:`, if `sqlite3.connect()` fails before `conn` is assigned, an `UnboundLocalError` can be raised.
- **`setup.sh` Python Version Message** — The script checks for Python `3.8+` (`PY_MINOR -lt 8`) even though its error message states `Python 3.12+ required`.
- **No Automated Unit Tests Yet** — `.github/workflows/ci.yml` performs end-to-end CLI smoke tests (checking exit status `0`), without `pytest` assertions or schema validation tests.
- **Demo Asset Filename Mismatches** — In `assets/demo/`, `03-weight.jpg` shows a workout suggestion, `04-workout.jpg` shows weight logging, `07-maps.jpg` shows equipment instructions, and `09-extra.jpg` shows the nearest restaurant Google Maps link.
- **External Plugin Dependency for WhatsApp** — The reminder script passes `--dangerously-load-development-channels plugin:whatsapp@whatsapp-claude-plugin` and `--dangerously-skip-permissions` to `claude -p`, tying automated reminders to Claude Code's CLI flags and plugin interface.

---

## Supported Platforms

| Platform | Core Python CLI | Setup & Cron Scripts | Status |
| :--- | :--- | :--- | :--- |
| Ubuntu Linux (`ubuntu-latest`) | Python 3.12 & 3.13 | Expected | Verified via GitHub Actions CI (`.github/workflows/ci.yml`) |
| macOS | Expected (Python 3.8+) | Expected (`cron`) | Untested locally |
| Windows (native PowerShell) | Expected (Python 3.8+) | Not supported directly | Untested locally (use manual setup) |
| Windows (WSL) | Expected | Expected | Untested locally |

---

## For Developers

### Running the CI Smoke Checks Locally

Mirror the steps in `.github/workflows/ci.yml`:

```bash
cp config/profile.example.json config/profile.json
mkdir -p data
python3 src/db_manager.py data/fitness.db
python3 src/fitness-cli.py --help
python3 src/fitness-cli.py quick-status
python3 src/fitness-cli.py log-weight 70.0
python3 src/fitness-cli.py log-food "Test meal" 500 30 50 15
python3 src/fitness-cli.py daily-summary
python3 src/fitness-cli.py log-workout "Test Gym" "Chest" 30 "Push-ups"
python3 src/fitness-cli.py log-sleep "2025-01-01" "23:00" "07:00" 8.0 --quality good
python3 src/fitness-cli.py log-exercise "Bench Press" "Chest" 135 3 10 --rpe 8
python3 src/fitness-cli.py suggest-workout --duration 30
python3 src/fitness-cli.py weekly-plan
python3 src/fitness-cli.py weekly-summary
python3 src/fitness-cli.py weight-trend
python3 src/fitness-cli.py sleep-trend
python3 src/fitness-cli.py last-workout
python3 src/fitness-cli.py strength-trend
python3 src/fitness-cli.py strength-trend "Bench Press"
```

> **Tip:** To keep your working tree clean, pass `--db /tmp/test.db` on every command or delete `data/fitness.db` and `config/profile.json` afterward.

### Extending the Project

- **Add a new exercise** — Edit `src/exercises.md` under the matching `## Muscle Group` and `### Equipment: Type` heading. No Python changes are needed.
- **Add a new CLI command** — Add a `cmd_<name>(args)` handler in `src/fitness-cli.py`, register its subparser in `main()`, add any required SQLite helpers in `src/db_manager.py`, and add a smoke-test step to `.github/workflows/ci.yml`.
- **Inspect the database directly** — Run `sqlite3 data/fitness.db ".tables"` or `sqlite3 data/fitness.db "SELECT * FROM workout_logs;"`.

---

## Roadmap

### Completed
- [x] Zero-dependency Python CLI (`src/fitness-cli.py`) with 14 subcommands
- [x] Stateless SQLite database layer (`src/db_manager.py`) with 5 tables
- [x] Exercise catalog (`src/exercises.md`) covering 7 muscle groups and 5 equipment types
- [x] Sleep-adjusted workout suggestion generator (`suggest-workout`)
- [x] Weekly workout frequency & catch-up planner (`weekly-plan`)
- [x] Progressive overload tracking (`log-exercise`, `strength-trend`)
- [x] Automated setup and cron reminder scripts (`setup.sh`, `cron/`)
- [x] GitHub Actions CI smoke tests on Python 3.12 and 3.13

### Planned / Potential Improvements
- [ ] Add automated `pytest` unit tests covering edge cases and output assertions
- [ ] Support `--location` flag in `suggest-workout` for multi-gym profiles
- [ ] Support configurable unit systems (`kg` / `lbs`) for both body weight and lifts
- [ ] Apply `AFC_TIMEZONE` consistently in date/day boundary queries
- [ ] Fix bare-filename `--db` handling in `ensure_db()` and `conn` initialization in `db_manager.py`
- [ ] Align `assets/demo/` filenames with screenshot contents and refresh `docs/SETUP.md` links

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## Author

**Md Sulaiman Qamar**

- GitHub: [@DevcodeSulaiman](https://github.com/DevcodeSulaiman)
- Portfolio: [sulaiman.vercel.app](https://sulaiman.vercel.app)
