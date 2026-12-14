# Stage 1: Build the application
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


# Stage 2: Install production dependencies
FROM node:22-alpine AS production-deps

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev


# Stage 3: Final production image
FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production

COPY --from=production-deps /app/node_modules ./node_modules

COPY package.json ./

COPY --from=build /app/dist ./dist

# Remove npm and its bundled dependencies
RUN rm -rf /usr/local/lib/node_modules/npm \
    /usr/local/bin/npm \
    /usr/local/bin/npx

EXPOSE 4000

CMD ["node", "dist/server.js"]
