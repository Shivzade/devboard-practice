FROM dhi.io/node:22-dev AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install --legacy-peer-deps

COPY . .

# Combine build + serve installation into one RUN and pin serve's version
RUN npm run build \
    && npm install --prefix /serve-app serve@14.2.4

FROM dhi.io/node:22 AS runner

WORKDIR /app

COPY --from=builder /serve-app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

EXPOSE 4173

CMD ["./node_modules/.bin/serve", "-s", "dist", "-l", "4173"]

