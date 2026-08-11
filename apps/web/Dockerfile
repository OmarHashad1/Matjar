FROM node:22.20.0 AS base
WORKDIR /app

FROM base AS deps
COPY package.json package-lock.json ./
COPY apps/web/package.json apps/web/package.json
COPY packages/types/package.json packages/types/package.json
COPY packages/utils/package.json packages/utils/package.json
RUN npm ci

FROM deps AS dev
ENV NODE_ENV=development
COPY . .
WORKDIR /app/apps/web
CMD ["npm", "run", "start:dev"]

FROM deps AS build
COPY . .
RUN npm run start:build --workspace=web

FROM base AS prod
ENV NODE_ENV=production
COPY package.json package-lock.json ./
COPY apps/web/package.json apps/web/package.json
COPY packages/types/package.json packages/types/package.json
COPY packages/utils/package.json packages/utils/package.json
RUN npm ci --omit=dev
COPY --from=build /app/apps/web/dist ./apps/web/dist
WORKDIR /app/apps/web
CMD ["npm", "run", "preview"]
