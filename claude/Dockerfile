FROM node:22-slim

# Install essential tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl git less \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Create workspace and auth dir
RUN mkdir -p /home/node/.claude /workspace \
    && chown -R node:node /home/node/.claude /workspace \
    && chmod 700 /home/node/.claude

# Install Claude Code
RUN npm install -g @anthropic-ai/claude-code@latest

WORKDIR /workspace
USER node

CMD ["bash"]
