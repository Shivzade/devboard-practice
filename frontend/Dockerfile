# Stage 1: install locked dependencies and build the Vite app
FROM dhi.io/node:26-dev AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps \
    && npm audit --audit-level=critical

COPY . .
RUN npm run build

# Stage 2: minimal DHI runtime
FROM dhi.io/node:26

WORKDIR /app

COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/vite.preview.config.js ./vite.config.js

USER node
EXPOSE 4173

ENTRYPOINT ["node", "--no-warnings"]
CMD ["./node_modules/.bin/vite", "preview", "--host", "0.0.0.0", "--port", "4173"]

