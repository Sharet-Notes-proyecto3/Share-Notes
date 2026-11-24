# ============================================================
# ms-email — Microservicio notificaciones por email
# ============================================================
FROM node:20-alpine

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY src ./src

EXPOSE 4002

CMD ["node", "src/index.js"]
