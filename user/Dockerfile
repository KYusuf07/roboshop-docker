FROM node:24.23.0-alpine3.24 AS builder
# creates /app directory and move inside /app
WORKDIR /app
COPY package.json *.js ./
# creates node_modules
RUN npm install 

FROM node:24.23.0-alpine3.24
WORKDIR /app
EXPOSE 8080
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /app /app
USER roboshop
CMD ["node", "server.js"]


# FROM node:24.23.0
# # creates /app directory and move inside /app
# EXPOSE 8080
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/users" \
#     REDIS_URL="redis://redis:6379"
# CMD ["node", "server.js"]