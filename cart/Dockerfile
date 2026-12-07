FROM node:24.23.0
# creates /app directory and move inside /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
CMD ["node", "server.js"]