FROM node:22.19.0-bookworm-slim AS builder
ENV NODE_ENV=production
USER node
WORKDIR /usr/src/sample-app
COPY --chown=node:node . .
RUN npm install --only=production
CMD ["npm", "run", "build"]

FROM node:22.19.0-bookworm-slim
RUN apt-get update && apt-get install -y tini
ENTRYPOINT ["/usr/bin/tini", "--"]
USER node
WORKDIR /usr/local/sample-app
COPY --from=builder --chown=node:node /usr/src/sample-app/.next/standalone .
COPY --from=builder --chown=node:node /usr/src/sample-app/.next/static ./.next/static
COPY --from=builder --chown=node:node /usr/src/sample-app/public ./public
CMD ["node", "server.js"]