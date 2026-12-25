FROM node:20-alpine
EXPOSE 8080
WORKDIR cd /opt/server
COPY package.json .
COPY server.js .
RUN npm install
ENV MONGO=true
CMD ["node", "server.js"]