# Static build for Nie's Wears — builds the Vite app and serves dist/ as a SPA.
FROM node:20-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Lightweight static server with SPA fallback; respects the injected PORT.
RUN npm i -g serve
ENV PORT=8080
EXPOSE 8080
CMD ["sh", "-c", "serve -s dist -l ${PORT:-8080}"]
