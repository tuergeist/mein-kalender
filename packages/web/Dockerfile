FROM node:22-alpine@sha256:6a0bf90f61533d4e81c50cde9fef48e29ee57f96ad8c8fe55b1d2dbeb234cb5f AS base

FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
COPY packages/web/package.json ./packages/web/
RUN npm ci --workspace=packages/web

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=deps /app/node_modules ./packages/web/node_modules
COPY packages/web ./packages/web
COPY package.json ./
ARG NEXTAUTH_SECRET=build-time-dummy
ENV NEXTAUTH_SECRET=$NEXTAUTH_SECRET
RUN cd packages/web && npx next build

FROM base AS runner
RUN npm install --global npm@11.21.3 && npm cache clean --force
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder --chown=nextjs:nodejs /app/packages/web/.next/standalone/ ./
COPY --from=builder --chown=nextjs:nodejs /app/packages/web/.next/static ./.next/static
COPY --from=builder /app/packages/web/public ./public

USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
