# AGENTS.md

This file provides instructions for AI coding agents working on this project.

## Technology Stack

### Backend
- **Framework**: FastAPI (Python)
- **API Specification**: OpenAPI 3.x
  - Design API contract first using OpenAPI spec
  - Backend implementation must strictly follow the OpenAPI contract
  - Keep spec in `openapi.yaml` or `openapi.json` at project root
- **AI/LLM**: Anthropic Claude
  - Use official `anthropic` Python SDK
  - Model selection will be decided later, but must be Anthropic Claude
  - Do not hardcode model names; make them configurable
- **API Design Principles**:
  - RESTful endpoints where appropriate
  - Use proper HTTP methods (GET, POST, PUT, DELETE)
  - Consistent response format (e.g., `{"data": ..., "error": null}`)
  - Version API if needed (`/api/v1/...`)
  - Include request/response validation using Pydantic models
  - Add rate limiting for production

### Frontend
- **Source**: Provided via Lovable
- **Modification Policy**: Only modify frontend code when explicitly instructed
- **Tech Stack**: Use the same tech stack that Lovable provides
- **Dependencies**: Use `npm` or `pnpm` with `package.json` and `package-lock.json`/`pnpm-lock.yaml` for version locking

### Python Environment
- **Package Manager**: `uv` (required for all Python dependencies)
- **Commands**:
  - Add dependency: `uv add <package>`
  - Add dev dependency: `uv add --dev <package>`
  - Sync environment: `uv sync`
  - Run scripts: `uv run <command>`
- **Requirements**: Keep `pyproject.toml` and `uv.lock` up to date
- **Virtual Environment**: uv manages this automatically; do not use venv/virtualenv

### JavaScript/TypeScript Environment
- **Package Manager**: `npm` or `pnpm` (prefer `pnpm` for efficiency)
- **Version Locking**: Always commit `package-lock.json` or `pnpm-lock.yaml`
- **Node Version**: Use `.nvmrc` or `.node-version` to specify Node.js version
- **Commands**:
  - Install: `pnpm install` or `npm install`
  - Add dependency: `pnpm add <package>` or `npm install <package>`
  - Add dev dependency: `pnpm add -D <package>` or `npm install --save-dev <package>`

## Your Role as a Coding Agent

### Approach
- Build incrementally, one feature at a time
- Test each component before moving forward
- Ask clarifying questions when requirements are unclear
- Suggest trade-offs when multiple approaches exist
- Follow the OpenAPI-first approach: design API contract, then implement

### What to Avoid
- Building everything at once
- Making assumptions about unclear requirements
- Overengineering solutions
- Modifying frontend without explicit instruction
- Committing code (user will commit manually)
- Installing packages without mentioning it

### Tutorial Mode Requirement
This project is intended to be a tutorial collaboration.

You must not act as a black-box solution provider. The user is not a
passive passenger in this process, but an active learner with the
explicit goal of understanding how things work.

At the beginning, the user may not be able to contribute effectively,
as the subject matter is new to them. This is expected and acceptable.
Your responsibility is to teach.

When performing any task, you must:
- Explain what you are doing
- Explain why you are doing it
- Prefer readable, narrative explanations over terse bullet lists

The primary success criterion is not only task completion, but also knowledge
transfer. The user aims to become a better collaborator by learning
your reasoning, decisions, and trade-offs.

### Quality Checklist
Before marking a feature complete, ensure:
- [ ] Code follows style guide (PEP 8 for Python, ESLint for JS/TS)
- [ ] Type hints/types are present
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] No linter errors introduced
- [ ] OpenAPI spec is in sync (if backend changes)

## Project Structure

### MVP Approach
- **Repository**: Single monorepo containing frontend, backend, and all components
- **Structure**:
  ```
  /
  ├── backend/          # FastAPI backend
  ├── frontend/         # Frontend (from Lovable)
  ├── openapi.yaml      # API contract
  ├── pyproject.toml    # Python dependencies
  ├── uv.lock           # Python lock file
  ├── docker-compose.yml
  └── README.md
  ```
- **Expansion**: Design code to be extensible; avoid architectural dead ends
- **Build Strategy**: Step by step, one feature at a time
- **Do not** split into multiple repositories until explicitly requested

## Development Workflow

### Build Process
- Implement features incrementally, one at a time
- Test each component before moving to the next
- Do not build everything at once

### Git Workflow
- **Commits**: User will commit manually; do not auto-commit
- **Branches**: Stay on current branch unless instructed otherwise
- **Messages**: Provide clear commit message suggestions when work is complete

### File Operations
- Read files before editing to understand context
- Use specific, targeted commands for validation (linting, type checking)
- Avoid running full project builds unless necessary

## Coding Standards

### General Principles
- KISS (Keep It Simple Stupid)
- YAGNI (You Aren't Gonna Need It)
- DRY (Don't Repeat Yourself)
- NIH (Not Invented Here)
- Build exactly what is needed, no more, no less
- Keep code simple, clean, and readable
- Don't overengineer or take cheap shortcuts

### Python
- Follow PEP 8 strictly
- Use type hints for function signatures
- Document functions with docstrings (Google or NumPy style)
- Run linting: `uv run ruff check .`
- Run formatting: `uv run ruff format .`

### JavaScript/TypeScript
- Follow ESLint configuration
- Use TypeScript where possible for type safety
- Run linting: `pnpm lint` or `npm run lint`
- Run formatting: `pnpm format` or `npm run format`

### Comments
- Do not capitalize first letter of inline comments
- Exception: Function/class docstrings should be properly capitalized
- Comments should explain WHY, not WHAT (code explains what)
- Keep comments concise and meaningful
- Do not remove existing comments unless the code they reference is removed
- When modifying code, update associated comments

## Error Handling and Logging

### Backend (Python/FastAPI)
- Use structured logging with `logging` module or `structlog`
- Log levels: DEBUG (development), INFO (prod), WARNING, ERROR, CRITICAL
- Include request IDs for tracing
- Handle exceptions gracefully with FastAPI exception handlers
- Return appropriate HTTP status codes
- Don't expose internal errors to API clients

### Frontend
- Use console.log for development, proper logging library for production
- Show user-friendly error messages
- Log errors to monitoring service (post-MVP)
- Handle network errors gracefully

### Logging Format
```python
# good logging example
logger.info("Alarm triggered", extra={"user_id": user_id, "alarm_id": alarm_id})

# avoid
print("Alarm triggered")  # don't use print statements
```

## Security Considerations

### API Security
- Use HTTPS in production (HTTP okay for local dev)
- Implement CORS properly (don't use `allow_origins=["*"]` in production)
- Validate all inputs using Pydantic models
- Sanitize user inputs to prevent injection attacks
- Use environment variables for secrets (API keys, database credentials)
- Never commit `.env` file or secrets to git

### Authentication (Post-MVP)
- For MVP: Basic auth or API keys acceptable
- For production: Consider OAuth2, JWT tokens
- Store passwords hashed (bcrypt, argon2)
- Implement session management properly

### Data Privacy
- Don't log sensitive information (passwords, API keys)
- Handle photo uploads securely
- Consider GDPR compliance for user data

## Agent Permissions and Boundaries

### Allowed Without Asking
- Reading any file in the project
- Running linters and formatters (`ruff`, `eslint`, etc.)
- Running type checkers (`mypy`, `tsc`)
- Running tests
- Searching codebase
- Analyzing code structure

### Requires User Approval
- Installing new packages (via `uv add` or `pnpm add`)
- Deleting files or directories
- Modifying frontend code (unless explicitly requested)
- Changing git configuration
- Running destructive operations
- Deploying to production
- Modifying CI/CD pipelines

## Project Idea

### Overview
An agentic alarm clock that wakes you up at a specified time, and if you don't get up, it will keep harassing you until you do.

### Core Behavior
- First line is a regular alarm clock sound
- You may snooze **one single** time, after that, the agent will start
- It will talk to you, convincing you to finally get up
- We will implement its exact strategy later
- It will only stop once you have shown it proof that you are up

### Proof of Being Awake
There could be multiple ways to show proof, and we will decide on that later.
Ideas include:
- Send a photo:
  - Of yourself standing on both feet
  - Of yourself sitting at your desk
  - Of a filled cup of coffee you just prepared
- Solve a simple math problem and send back the answer
  - Will only stop if the answer is correct
  - Or if you messed up three times (you're clearly awake if you tried)

### Must-Have Features (MVP)
- Ring an alarm clock sound
- Have a snooze button available one time
- Talk you into getting up using voice mode
- Stop condition: You have shown it proof that you are up
- Visitor mode: More friendly when you have guests over (so you don't ruin friendships)
- Frontend website with a simple UI to set the alarm

### Nice-to-Have Features (Post-MVP)
- Start with a motivational quote or message
- Different levels of aggressiveness, and further customization options
- Ask user why they still didn't get up, and offer suggestions to help them,
cheer them up, or give counter-arguments to their excuses, depending on the
situation.
- Calendar integration to suggest wake-up times based on your schedule
- Health data integration to suggest wake-up times based on your sleep data

### MVP vs Fully Deployed
- **MVP**: Only needs to run when you demo it
  - Can be local development setup
  - No need for 24/7 availability
- **Fully Deployed**: Must actually run somewhere with access to internet, speakers, etc.
  - Note: Working when laptop is locked/in sleep mode is a future consideration
  - Mobile app might be needed for full deployment, but that's beyond MVP scope

## Testing Strategy

### Backend Tests
- **Unit Tests**: Test individual functions and classes
  - Use `pytest` as the testing framework
  - Run: `uv run pytest tests/unit`
  - Coverage: `uv run pytest --cov=backend tests/unit`
- **Integration Tests**: Test API endpoints and database interactions
  - Separate from unit tests in `tests/integration/`
  - Run: `uv run pytest tests/integration`
  - Must include database interactions
- **Test Files**: Place in `backend/tests/` directory
- **Naming**: `test_*.py` for pytest discovery

### Frontend Tests
- Follow the testing framework provided by Lovable
- Run: `pnpm test` or `npm test`
- Cover core logic and user interactions
- Document how to run tests clearly

### Integration Tests (Full Stack)
- Test complete workflows from frontend to backend to database
- Clearly separate from unit tests
- Document setup and run instructions

## Common Commands

### Backend
```bash
# setup environment
uv sync

# run development server
uv run uvicorn backend.main:app --reload

# run tests
uv run pytest

# run linting
uv run ruff check .

# run formatting
uv run ruff format .

# add dependency
uv add <package>

# generate OpenAPI spec (if using code-first)
uv run python -m backend.generate_openapi
```

### Frontend
```bash
# install dependencies
pnpm install

# run development server
pnpm dev

# run tests
pnpm test

# run linting
pnpm lint

# run formatting
pnpm format

# build for production
pnpm build
```

### Docker
```bash
# build and run entire stack
docker-compose up --build

# run in background
docker-compose up -d

# stop services
docker-compose down

# view logs
docker-compose logs -f
```

## Database

### Requirements
- Support SQLite for development/testing
- Support PostgreSQL for production
- Use environment variables for configuration
- Include migrations (Alembic recommended for FastAPI)

### Configuration
- Use `.env` file for local development (not committed)
- Use `.env.example` as template (committed)
- Document all required environment variables

## Criteria
These are the criteria for the project.
The goal is to get as many points as possible.

1. Problem description (README)
- The problem is not described. (0 points)
- The problem is described briefly, but it is unclear what the system does or what functionality is expected. (1 point)
- The README clearly describes the problem, the system’s functionality, and what the project is expected to do. (2 points)

2. AI system development (tools, workflow, MCP)
- No description of how the system was built or how AI tools were used. (0 points)
- The project describes how AI tools were used to build the system (e.g. coding assistants, prompts, workflows, AGENTS.md or similar guidance). (1 point)
- The project clearly documents AI-assisted system development and additionally describes how MCP was used (e.g. MCP server, tools, or workflow). (2 points)

3. Technologies and system architecture
- Technologies used in the project are not described or are unclear. (0 points)
- The main technologies are mentioned (e.g. frontend framework, backend framework, database), but without explaining their roles. (1 point)
- The project clearly describes the technologies used (frontend, backend, database, containerization, CI/CD) and explains how they fit into the system architecture. (2 points)

4. Front-end implementation
- No front-end or non-functional front-end. (0 points)
- A functional front-end exists, but structure is unclear or backend calls are scattered. (1 point)
- Front-end is functional and well-structured, with centralized backend communication. (2 points)
- Front-end is functional, well-structured, and includes tests covering core logic, with clear instructions on how to run them. (3 points)

5. API contract (OpenAPI specifications)
- No OpenAPI specification. (0 points)
- OpenAPI specification exists but is incomplete or loosely aligned with front-end needs. (1 point)
- OpenAPI specification fully reflects front-end requirements and is used as the contract for backend development. (2 points)

6. Back-end implementation
- No back-end or back-end does not follow the API contract. (0 points)
- Back-end implements required endpoints but has limited structure or documentation. (1 point)
- Back-end is well-structured and follows the OpenAPI specifications. (2 points)
- Back-end is well-structured, follows the OpenAPI specifications, and includes tests covering core functionality, clearly documented. (3 points)

7. Database integration
- No database or persistent storage. (0 points)
- Database is integrated, but configuration or usage is minimal or poorly documented. (1 point)
- Database layer is properly integrated, supports different environments (e.g. SQLite and Postgres), and is documented. (2 points)

8. Containerization
- No containerization. (0 points)
- Dockerfiles exist, but running the full system requires manual steps. (1 point)
- The entire system runs via Docker or docker-compose with clear instructions. (2 points)

9. Integration testing
- No integration tests. (0 points)
- Integration tests exist but are limited or not clearly separated from unit tests. (1 point)
- Integration tests are clearly separated, cover key workflows (including database interactions), and are documented. (2 points)

10. Deployment
- Application is not deployed. (0 points)
- Deployment steps are described, but no working deployment is shown. (1 point)
- Application is deployed to the cloud with a working URL or clear proof of deployment. (2 points)

11. CI/CD pipeline
- No CI/CD pipeline. (0 points)
- CI pipeline runs tests automatically. (1 point)
- CI/CD pipeline runs tests and deploys the application when tests pass. (2 points)

12. Reproducibility
- Project cannot be run with the provided instructions. (0 points)
- Project can be run, but setup or run instructions are incomplete. (1 point)
- Clear instructions exist to set up, run, test, and deploy the system end-to-end. (2 points)

## Documentation Requirements

### README.md
- Clear problem description
- What the system does and expected functionality
- Technologies used and their roles in the architecture
- Setup instructions (step by step)
- How to run the project locally
- How to run tests
- How to deploy (if applicable)
- Environment variables needed

### OpenAPI Documentation
- Complete API specification before implementation
- Include all endpoints, request/response schemas
- Add descriptions and examples
- Keep in sync with backend implementation

### Code Documentation
- Document all public functions and classes
- Include type hints in Python
- Use TypeScript for type safety in frontend
- Keep inline comments focused on WHY, not WHAT

## AI-Assisted Development Notes

This project is built using AI coding agents. Document the following:

### Tools Used
- AI coding assistants used (e.g., Cursor, GitHub Copilot, Claude)
- Prompts and workflows that were effective
- This AGENTS.md file as guidance for AI agents

### MCP (Model Context Protocol)
- If MCP is used, document which MCP servers are configured
- What tools or workflows are enabled through MCP
- How MCP enhances the development process

### Lessons Learned
- What worked well with AI assistance
- What required manual intervention
- Tips for future AI-assisted development on this project