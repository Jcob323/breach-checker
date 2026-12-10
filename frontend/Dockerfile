FROM node:24-alpine AS lint
LABEL maintainer="jakub.bobon@example.com" autor="Jakub Boboń" data="2026-11-05"
RUN npm install -g htmlhint@1.9.2
WORKDIR /site
COPY index.html style.css script.js ./
RUN htmlhint index.html

FROM nginx:alpine
LABEL org.opencontainers.image.source="https://github.com/jcob323/breach-checker"
LABEL maintainer="student.student@student.com"
COPY --from=lint /site/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
