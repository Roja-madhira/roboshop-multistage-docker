FROM nginx:1.30.8
RUN rm -rf /usr/share/nginx/html/*
RUN rm -rf /etc/nginx/nginx.conf
COPY src /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf




