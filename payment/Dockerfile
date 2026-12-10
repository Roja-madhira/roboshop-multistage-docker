FROM python:alpine3.25 AS builder
WORKDIR /app
COPY requirements.txt ./
RUN pip install --prefix=/install -r requirements.txt

FROM python:alpine3.25
WORKDIR /app
RUN addgroup -S roboshop && adduser -S payment -G roboshop && \
    chown -R payment:roboshop /app
COPY --from=builder /install /usr/local
COPY *.py ./
ENV CART_HOST=cart \
    CART_PORT=8080 \
    USER_HOST=user \
    USER_PORT=8080 \
    AMQP_HOST=rabbitmq \
    AMQP_USER=roboshop \
    AMQP_PASS=roboshop123
EXPOSE 8080
USER payment
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]