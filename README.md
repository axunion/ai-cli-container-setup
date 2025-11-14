# AI CLI Container Setup

Docker-based environments for running AI CLI tools in isolated containers.

## Available Tools

### Claude Code

Anthropic's Claude Code CLI tool in a containerized environment.

**Location:** `claude/`

### Gemini CLI

Google's Gemini CLI tool in a containerized environment.

**Location:** `gemini/`

## Prerequisites

- Docker
- Docker Compose

## Usage

### Claude Code

1. Navigate to the claude directory:
   ```bash
   cd claude
   ```

2. Build the container (first time only):
   ```bash
   docker compose build
   ```

3. Run the container:
   ```bash
   docker compose run --rm claude
   ```

4. Use the Claude Code CLI inside the container:
   ```bash
   claude
   ```

### Gemini CLI

1. Navigate to the gemini directory:
   ```bash
   cd gemini
   ```

2. Build the container (first time only):
   ```bash
   docker compose build
   ```

3. Run the container:
   ```bash
   docker compose run --rm gemini
   ```

4. Use the Gemini CLI inside the container:
   ```bash
   gemini
   ```
