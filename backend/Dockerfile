FROM node:20-bookworm-slim

# better-sqlite3 needs build tools on arm64 if no prebuilt binary
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 make g++ \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Claude Code CLI — the backend shells out to `claude -p` and authenticates with a
# Claude subscription token (CLAUDE_CODE_OAUTH_TOKEN), so no API key is needed.
RUN npm install -g @anthropic-ai/claude-code \
    && npm cache clean --force

COPY package.json ./
RUN npm install --omit=dev

COPY src ./src

RUN mkdir -p /data
VOLUME ["/data"]

EXPOSE 3001
CMD ["node", "src/server.js"]
