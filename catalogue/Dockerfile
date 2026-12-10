FROM node:26-alpine3.24 AS builder
WORKDIR /app
COPY *.js ./
COPY package.json ./
RUN npm install

FROM node:26-alpine3.24
WORKDIR /app
RUN addgroup -S roboshop && adduser -S catalogue -G roboshop && \
    chown -R catalogue:roboshop /app
COPY --from=builder /app /app
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
EXPOSE 8080
USER catalogue
CMD ["node", "server.js"]
