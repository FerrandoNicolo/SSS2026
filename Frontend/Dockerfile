#Fase 1: Build stage
FROM node:20-alpine AS build 

RUN apk add git
RUN git clone https://github.com/mmenapace/SomeBankingApp /app

WORKDIR /app/frontend

RUN git switch develop

RUN npm install
RUN npm run build 

#Fase 2: Runtime stage
FROM nginx:alpine
COPY --from=build /app/frontend/dist/SomeBankingFrontend/browser /usr/share/nginx/html


#NOTA --> utilizzo AI per l'installazione di git