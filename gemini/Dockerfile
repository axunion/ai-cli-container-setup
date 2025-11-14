FROM node:22-slim

# Install essential tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl git less \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Create workspace and auth dir
RUN mkdir -p /home/node/.gemini /workspace \
    && chown -R node:node /home/node/.gemini /workspace \
    && chmod 700 /home/node/.gemini

# Install Gemini CLI
RUN npm install -g @google/gemini-cli@latest

WORKDIR /workspace
USER node

CMD ["bash"]
