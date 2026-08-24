# backend/Dockerfile
# ------------------------------------------------------------------------
# Node.js API host that ALSO has javac/java on PATH, since the reference
# javaExecutionService shells out to them directly. See the hardening note
# at the top of services/javaExecutionService.js before pointing this at
# public, unauthenticated traffic — running javac/java on the same host as
# the API process (as this image does) is the simple/dev posture, not the
# hardened one. docker-compose.yml in the repo root shows how to instead run
# this container itself with --network none / --pids-limit / --memory caps
# as a first step toward isolating the execution path from the API process.
# ------------------------------------------------------------------------
FROM node:20-bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends openjdk-17-jdk-headless \
    && rm -rf /var/lib/apt/lists/*

RUN javac -version && java -version

WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .

ENV PORT=4000
EXPOSE 4000

CMD ["node", "src/server.js"]
