FROM node:26-alpine3.24 AS builder
WORKDIR /app
COPY .*js ./
COPY package.json ./
RUN npm install


FROM node:26-alpine3.24
WORKDIR /app
RUN addgroup -S roboshop && adduser -S cart -G roboshop && \
    chown -R  cart:roboshop /app
COPY --from=builder /app /app
ENV REDIS_HOST=redis \
    CATALOGUE_HOST=catalogue \
    CATALOGUE_PORT=8080
EXPOSE 8080
USER roboshop
CMD ["node", "server.js"]