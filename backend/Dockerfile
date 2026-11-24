# ============================================================
# Stage 1: Build — compila TypeScript a JavaScript
# ============================================================
FROM node:20-alpine AS builder

WORKDIR /app

# Copiar dependencias primero (cache layer)
COPY package*.json ./
RUN npm ci

# Copiar fuentes y compilar
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# ============================================================
# Stage 2: Production — imagen ligera solo con el dist
# ============================================================
FROM node:20-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

# Solo dependencias de producción
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copiar artefacto compilado
COPY --from=builder /app/dist ./dist

# Directorio para archivos subidos (montado como volumen)
RUN mkdir -p uploads

EXPOSE 3000

CMD ["node", "dist/index.js"]
