# Stage 1: Build
FROM dhi.io/node:26-dev AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install --legacy-peer-deps

COPY . .

RUN npm run build

# Install serve independently
RUN npm install --prefix /serve-app --omit=dev serve@14.2.4 \
    && test -x /serve-app/node_modules/.bin/serve

# Stage 2: Runtime
FROM dhi.io/node:26 AS runner

WORKDIR /app

COPY --from=builder /serve-app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

EXPOSE 4173

CMD ["./node_modules/.bin/serve", "-s", "dist", "-l", "4173"]