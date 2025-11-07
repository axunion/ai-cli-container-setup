FROM node:lts-bookworm-slim

# Install essential tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl git openssh-client less \
    && rm -rf /var/lib/apt/lists/*

# Install Gemini CLI
RUN npm add -g @google/gemini-cli@latest

# Create workspace and auth dir
RUN mkdir -p /home/node/.gemini /workspace \
    && chown -R node:node /home/node/.gemini /workspace \
    && chmod 700 /home/node/.gemini

WORKDIR /workspace
USER node

CMD ["bash"]
