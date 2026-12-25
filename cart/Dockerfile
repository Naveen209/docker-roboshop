FROM node:20-alpine
EXPOSE 8080
WORKDIR /opt/server
COPY server.js .
COPY package.json .
RUN npm install
ENV MONGO=true
CMD ["node", "server.js"]
