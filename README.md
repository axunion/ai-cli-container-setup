# AI CLI Container Setup

A Docker-based setup for running AI CLI tools in isolated containers.

## Features

- Pre-configured Docker environments for AI CLI tools
- Volume mounting for persistent authentication and workspace
- Easy-to-use Docker Compose configuration

## Available Containers

### Gemini CLI

A containerized environment for Google's Gemini CLI tool.

**Location:** `gemini/`

## Prerequisites

- Docker
- Docker Compose

## Usage

### Gemini CLI

1. Navigate to the gemini directory:
   ```bash
   cd gemini
   ```

2. Build the container (first time only):
   ```bash
   docker compose build
   ```

3. Run the container when needed:
   ```bash
   docker compose run --rm gemini
   ```

4. Inside the container, authenticate and use the Gemini CLI:
   ```bash
   gemini
   ```

The container will automatically stop and be removed when you exit the shell.

## Project Structure

```
.
├── gemini/
│   ├── Dockerfile
│   └── docker-compose.yml
└── README.md
```
