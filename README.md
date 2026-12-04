# AI Commenter

A team project for a university Artificial Intelligence course: a VS Code extension that writes documentation comments for the selected method using an LLM.

## How it works

- **Extension** (`frontend/`): adds the commands `AI: Comment Method` and `AI: Change Comment Language`. A CodeLens above the method under the cursor triggers it; the extension sends that method to the backend and inserts the returned comment.
- **Backend** (`backend/`): a Spring Boot service exposing `POST /api/comment`. It builds the prompt and calls a model through the OpenRouter API.

## Run locally

1. Copy `.env.example` to `.env` and set `OPENROUTER_API_KEY` and `OPENROUTER_API_URL`.
2. Backend: `cd backend && mvn spring-boot:run`
3. Extension: open `frontend/` in VS Code, run `npm install`, then press F5 to launch an Extension Development Host.
