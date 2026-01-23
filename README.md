# Wake The F Up - Agentic Alarm Clock

## Problem Description

An agentic alarm clock that wakes you up at a specified time, and if you don't get up, it will keep harassing you until you do.

### What It Does

- Rings an alarm clock sound at the specified time
- Allows **one single snooze** before the agent activates
- Uses AI (Claude) to talk you into getting up via voice
- Requires proof that you're awake before stopping
- Has a visitor mode for when you have guests over

### Proof of Being Awake

Users can prove they're awake by:
- Sending a photo (standing, at desk, or with coffee)
- Solving a simple math problem (3 attempts allowed)

## System Architecture

### Technologies

- **Backend**: FastAPI (Python) with OpenAPI 3.x specification
- **AI/LLM**: Anthropic Claude
- **Database**: SQLite (development), PostgreSQL (production)
- **Frontend**: Provided via Lovable
- **Package Management**: `uv` for Python, `pnpm`/`npm` for JavaScript

### Project Structure

```
/
├── backend/          # FastAPI backend application
├── frontend/         # Frontend application (from Lovable)
├── tests/            # Test files
│   └── integration/  # Integration tests
├── openapi.yaml      # API contract specification
├── pyproject.toml    # Python dependencies and configuration
└── README.md         # This file
```

## Setup Instructions

### Prerequisites

- Python 3.11 or higher
- [uv](https://github.com/astral-sh/uv) package manager
- Node.js and pnpm/npm (for frontend)

### Installation

1. Clone the repository
2. Set up Python environment:
   ```bash
   uv sync
   ```
3. Copy environment variables:
   ```bash
   cp .env.example .env
   ```
4. Edit `.env` and add your `ANTHROPIC_API_KEY`
5. Install frontend dependencies (when frontend is added):
   ```bash
   cd frontend
   pnpm install
   ```

### Running the Application

**Backend:**
```bash
uv run uvicorn backend.main:app --reload
```

**Frontend:**
```bash
cd frontend
pnpm dev
```

## Testing

Run tests:
```bash
uv run pytest
```

## API Documentation

Once the backend is running, visit:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Development

This project uses AI-assisted development. See `AGENTS.md` for guidelines on how AI coding agents should work on this project.

## License

[To be determined]
