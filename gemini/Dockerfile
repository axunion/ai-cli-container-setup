FROM node:lts-bookworm-slim

# Install essential tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl git openssh-client less \
    && rm -rf /var/lib/apt/lists/*

# Install Gemini CLI
RUN npm install -g @google/gemini-cli

# Create directories for authentication and configuration
RUN mkdir -p /root/.gemini /workspace
WORKDIR /workspace

CMD [ "bash" ]
