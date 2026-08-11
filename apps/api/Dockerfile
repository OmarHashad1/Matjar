FROM node:22.20.0 AS base
RUN npm install -g npm@11.6.2

WORKDIR /app

FROM base AS deps
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/package.json
COPY packages/types/package.json packages/types/package.json
COPY packages/utils/package.json packages/utils/package.json
RUN npm ci

FROM deps AS dev
ENV NODE_ENV=development
COPY . .
WORKDIR /app/apps/api
CMD ["npm", "run", "start:dev"]

FROM deps AS build
COPY . .
RUN npm run prisma:generate --workspace=api
RUN npm run build --workspace=api

FROM base AS prod
ENV NODE_ENV=production
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/package.json
COPY packages/types/package.json packages/types/package.json
COPY packages/utils/package.json packages/utils/package.json
RUN npm ci --omit=dev
COPY --from=build /app/apps/api/dist ./apps/api/dist
COPY --from=build /app/node_modules/.prisma ./node_modules/.prisma
WORKDIR /app/apps/api
CMD ["node", "dist/main.js"]
