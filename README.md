# Real Estate Assistant API

A NestJS-based REST API that integrates with OpenAI's Chat Completions and Assistants APIs. This service provides endpoints for simple chat interactions and persistent assistant conversations using OpenAI's thread-based assistant system.

## Features

- **Chat Completions**: Simple one-off chat interactions with OpenAI models
- **Assistant Threads**: Persistent conversation threads with OpenAI Assistants
- **Input Validation**: Request validation using class-validator
- **Error Handling**: Comprehensive error handling and logging
- **CORS Support**: Enabled for cross-origin requests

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

1. Clone the repository:
```bash
git clone <repository-url>
cd real-estate-assistant
```

2. Install dependencies:
```bash
yarn install
```

3. Configure environment variables:

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

Required environment variables:
- `OPENAI_API_KEY`: Your OpenAI API key
- `OPENAI_ASSISTANT_ID`: Your OpenAI Assistant ID
- `PORT`: Application port (default: 3000)
- `NODE_ENV`: Environment (development/production)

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

### Health Check

#### `GET /api`
Returns a simple health check response.

**Response:**
```
Hello World!
```

### OpenAI Endpoints

#### `POST /api/openai/chat`
Performs a simple chat completion with OpenAI.

**Request Body:**
```json
{
  "message": "What are the current real estate trends?",
  "model": "gpt-3.5-turbo"
}
```

- `message` (required): The message to send
- `model` (optional): OpenAI model to use (gpt-3.5-turbo, gpt-4, gpt-4-turbo). Defaults to gpt-3.5-turbo

**Response:**
```json
{
  "response": "Based on current market data..."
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
  "message": "Tell me about property valuation"
}
```

**Response:**
```json
{
  "response": "Property valuation involves..."
}
```

## Testing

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
