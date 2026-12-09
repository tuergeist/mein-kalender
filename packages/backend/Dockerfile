FROM node:22-alpine@sha256:6a0bf90f61533d4e81c50cde9fef48e29ee57f96ad8c8fe55b1d2dbeb234cb5f AS base

FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
COPY packages/backend/package.json ./packages/backend/
RUN npm ci --workspace=packages/backend

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY packages/backend ./packages/backend
COPY package.json ./
RUN cd packages/backend && npx prisma generate && npx tsc

FROM base AS runtime
RUN npm install --global npm@11.21.3 && npm cache clean --force

FROM runtime AS runner-api
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder /app/packages/backend/dist ./dist
COPY --from=builder /app/packages/backend/prisma ./prisma
EXPOSE 4200
CMD ["sh", "-c", "npx prisma migrate deploy && node dist/server.js"]

FROM runtime AS runner-worker
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder /app/packages/backend/dist ./dist
COPY --from=builder /app/packages/backend/prisma ./prisma
CMD ["node", "dist/worker.js"]
