FROM dhi.io/node:22-dev AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build

# Install a pure-JS static server in the builder stage so the runner needs no shell/npm
RUN npm install --prefix /serve-app serve

FROM dhi.io/node:22 AS runner
WORKDIR /app
COPY --from=builder /serve-app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

EXPOSE 4173
CMD ["./node_modules/.bin/serve", "-s", "dist", "-l", "4173"]
