# Real Estate Assistant API

A NestJS REST API that proxies two OpenAI surfaces: Chat Completions and the Assistants API (threads and runs). The package is named `real-estate-assistant`; the server itself has no listing search, valuation, or other real-estate domain logic. Whatever the configured assistant knows comes from the assistant you create in the OpenAI dashboard.

## What it does

- **Chat completions** (`POST /api/openai/chat`): sends one user message to `gpt-3.5-turbo` (or `gpt-4` / `gpt-4-turbo`) and returns the text. No conversation history is stored.
- **Assistant threads**: `POST /api/openai/create-thread` creates an OpenAI thread. `POST /api/openai/send-message` appends a user message, starts a run with `OPENAI_ASSISTANT_ID`, and polls until the run finishes or 60 seconds pass, then returns the assistant text.
- **Root route** (`GET /api`): the default Nest starter response, `Hello World!`.
- Request bodies are validated with class-validator. CORS is enabled. There is no authentication on these routes.

## Architecture

The application follows NestJS modular architecture:

- **OpenAI Module**: Handles all OpenAI API interactions
  - `OpenaiController`: REST endpoints for chat and assistant operations
  - `OpenaiService`: Core business logic for OpenAI API calls
  - DTOs with validation decorators for request validation
- **Configuration**: Environment-based configuration using `@nestjs/config`
- **Global API Prefix**: All endpoints prefixed with `/api`

## Prerequisites

- Node.js (v18 or higher recommended)
- Yarn package manager
- OpenAI API key
- OpenAI Assistant ID (for assistant endpoints)

## Setup

1. Clone the repository and install dependencies:
```bash
git clone https://github.com/ohadstoller/real-estate-bot.git
cd real-estate-bot
yarn install
```

2. Configure environment variables:

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

`OPENAI_API_KEY` is required at startup. `OPENAI_ASSISTANT_ID` is read only when a message is sent to a thread. `PORT` defaults to `3000`. Copy the placeholders; do not commit real keys.

## Running the Application

```bash
# Development mode with hot reload
yarn start:dev

# Production mode
yarn start:prod

# Debug mode
yarn start:debug
```

The API will be available at `http://localhost:3000/api`

## API Endpoints

### `GET /api`

Returns `Hello World!`.

### OpenAI Endpoints

#### `POST /api/openai/chat`
Performs a simple chat completion with OpenAI.

**Request Body:**
```json
{
  "message": "Hello",
  "model": "gpt-3.5-turbo"
}
```

- `message` (required): The message to send
- `model` (optional): OpenAI model to use (gpt-3.5-turbo, gpt-4, gpt-4-turbo). Defaults to gpt-3.5-turbo

**Response:**
```json
{
  "response": "..."
}
```

#### `POST /api/openai/create-thread`
Creates a new conversation thread for assistant interactions.

**Response:**
```json
{
  "threadId": "thread_abc123xyz"
}
```

#### `POST /api/openai/send-message`
Sends a message to an existing assistant thread and waits for the assistant's response.

**Request Body:**
```json
{
  "threadId": "thread_abc123xyz",
  "message": "Hello"
}
```

**Response:**
```json
{
  "response": "..."
}
```

## Testing

Unit tests cover the root controller and do not call OpenAI. The e2e suite boots `AppModule`, so `OPENAI_API_KEY` must be set or startup throws before the request runs. Neither suite calls the OpenAI endpoints.

```bash
# Unit tests
yarn test

# E2E tests
yarn test:e2e

# Test coverage
yarn test:cov

# Watch mode
yarn test:watch
```

## Development

```bash
# Format code
yarn format

# Lint and fix
yarn lint

# Build
yarn build
```

## Project Structure

```
src/
├── app.module.ts           # Root application module
├── main.ts                 # Application entry point
└── openai/                 # OpenAI integration module
    ├── constants/          # Constants and configurations
    ├── dto/                # Data Transfer Objects with validation
    ├── types/              # TypeScript type definitions
    ├── openai.controller.ts
    ├── openai.service.ts
    └── openai.module.ts
```

## License

MIT License - Copyright (c) 2024 Ohad Stoller

See [LICENSE](LICENSE) file for details.
