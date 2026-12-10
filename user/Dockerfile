FROM node:26-alpine3.24 AS builder
WORKDIR /app
COPY .*js ./
COPY package.json ./
RUN npm install


FROM node:26-alpine3.24
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roja -G roboshop && \
    chown -R roja:roboshop /app
COPY --from=builder /app /app 
ENV REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
EXPOSE 8080
USER roja
CMD ["node", "server.js"]