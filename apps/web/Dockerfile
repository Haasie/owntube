# Build from the repo root (workspace context):
#   docker build -f apps/web/Dockerfile -t owntube .
# Run:  docker compose up
#
# Multi-stage build (haasieOS standard): toolchain/build tools, devDependencies
# and pnpm itself stay out of the runtime image.

FROM node:24-bookworm-slim AS base
WORKDIR /app
# OS_PATCH_DATE (gezet door CI) breekt de buildcache van deze laag één keer per dag.
# curl: de playback hooks (OWNTUBE_HOOKS_DIR) beloven shellscripts toegang tot
# de buitenwereld — zie hooks/README.md.
ARG OS_PATCH_DATE=unset
RUN echo "OS-patches van ${OS_PATCH_DATE}" \
  && apt-get update \
  && apt-get -y upgrade \
  && apt-get install -y --no-install-recommends curl ca-certificates \
  && rm -rf /var/lib/apt/lists/*

FROM base AS toolchain
RUN apt-get update \
  && apt-get install -y --no-install-recommends python3 make g++ \
  && rm -rf /var/lib/apt/lists/*
ENV COREPACK_ENABLE_DOWNLOAD_PROMPT=0
RUN corepack enable && corepack prepare pnpm@9.15.9 --activate
COPY pnpm-workspace.yaml pnpm-lock.yaml package.json ./
COPY apps/web/package.json apps/web/package.json
COPY packages/brand-icon/package.json packages/brand-icon/package.json
COPY packages/contracts/package.json packages/contracts/package.json

FROM toolchain AS proddeps
RUN pnpm install --frozen-lockfile --prod --filter web...

FROM toolchain AS build
RUN pnpm install --frozen-lockfile --filter web...
COPY packages/brand-icon packages/brand-icon
COPY packages/contracts packages/contracts
COPY apps/web apps/web
ENV NEXT_TELEMETRY_DISABLED=1
WORKDIR /app/apps/web
RUN pnpm run build \
  && rm -rf node_modules .next/cache

FROM base AS runtime
ARG GIT_SHA=dev
ENV OWNTUBE_VERSION=${GIT_SHA} \
    NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    DATABASE_PATH=/app/apps/web/data/owntube.db \
    PORT=3000 \
    HOSTNAME=0.0.0.0
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
      /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack
COPY --from=proddeps /app/node_modules ./node_modules
COPY --from=build /app/apps/web ./apps/web
COPY --from=proddeps /app/apps/web/node_modules ./apps/web/node_modules
COPY --from=proddeps /app/packages/contracts ./packages/contracts
COPY apps/web/scripts/pnpm-shim.sh /usr/local/bin/pnpm
RUN chmod 0755 /usr/local/bin/pnpm && mkdir -p /app/apps/web/data
WORKDIR /app/apps/web

EXPOSE 3000
CMD ["sh", "-c", "pnpm exec tsx scripts/migrate.ts && pnpm run start"]
