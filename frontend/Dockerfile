FROM node:22 AS build
# Vite bakes these into the bundle at build time (public values, not secrets)
ARG BACKEND_URL
ARG KEYCLOAK_HOST
ARG KEYCLOAK_REALM
ARG KEYCLOAK_CLIENT
ARG MARKETPLACE_URL
ARG BECOME_PROVIDER_URL

ENV VITE_BACKEND_URL=$BACKEND_URL \
    VITE_KEYCLOAK_HOST=$KEYCLOAK_HOST \
    VITE_KEYCLOAK_REALM=$KEYCLOAK_REALM \
    VITE_KEYCLOAK_CLIENT_ID=$KEYCLOAK_CLIENT \
    VITE_BECOME_PROVIDER_URL=$BECOME_PROVIDER_URL \
    VITE_MARKETPLACE_URL=$MARKETPLACE_URL
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . /app/
RUN npm run build

FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
