FROM node:24-bookworm-slim
WORKDIR /app
COPY server.mjs index.html app.js style.css brand.png ./
ENV HOST=0.0.0.0 SECURE=1 DB=/data/holynk.db
RUN mkdir -p /data
CMD ["node","server.mjs"]
