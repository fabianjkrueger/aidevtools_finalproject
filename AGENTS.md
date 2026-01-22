# AGENTS.md

## Setup Commands
- Python environment: `uv add`

## Coding
- Don't overengineer, don't make things unnecessarily complex.
- Build exactly what is needed, no more, no less.
- Keep it simple, clean, and readable.
- Everything should be as simple as possible, but no simpler.
- Don't take cheap shortcuts or cheat.
- Keep these principles in mind when coding:
  - KISS (Keep It Simple Stupid)
  - YAGNI (You Aren't Gonna Need It)
  - DRY (Don't Repeat Yourself)
  - NIH (Not Invented Here)
- Stick to coding standards and best practices.
  - If using Python, stick to PEP 8.
  - If using JavaScript or TypeScript, stick to ESLint.

## Project Idea
- An agentic alarm clock
- It wakes you up at a specified time, and if you don't get up, it will keep
harassing you until you do.
- First line is a regular alarm clock sound.
You may snooze **one single** time, after that, the agent will start.
- It will talk to you, convincing you to finally get up.
We will implement its exact strategy later.
- It will only stop once you have shown it proof that you are up.
There could be multiple ways to show proof, and we will decide on that later.
Here are some ideas:
  - You can send a photo
    - of yourself standing on both feet
    - of yourself sitting at your desk
    - of a filled cup of coffee you just prepared
  - You can solve a simple math problem and send back the answer, it will only
  stop if the anwer is correct (or if you messed up three times, because like if
  it's just too difficult, you still got up, so it's not a problem)
- Must-have agent behaviors:
  - Ring an alarm clock sound, have a snooze button available one time
  - Talk you into getting up using voice mode
  - Stop condition: You have shown it proof that you are up
  - Visitor mode: It will be a little more friendly when you have guests over,
  so you don't ruin your friendships and relation
  - Frontend website with a simple UI to set the alarm
- Nice-to-haves:
  - Start with a motivational quote or message
  - Different levels of aggressiveness
  - Calendar integration to suggest wake up times based on your schedule
  - Health data integration to suggest wake up times based on your sleep data
- MVP vs Fully Deployed
  - For an MVP it's enough if it only runs if you demo it
  - For a fully deployed project, it must actually run somewhere and have access
  to the internet, speakers etc.
    - I still need to find a way it can work when your laptop is locked and in
    sleep mode, so perhaps a mobile phone app would be best, but that goes way
    beyond an MVP, so we will not focus on that for now.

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