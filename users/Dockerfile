FROM node:20
# Create folder
WORKDIR /opt/server 
EXPOSE 8080
COPY package.json .
#moving all *js to current directory
COPY *.js .
# Dependency install
RUN npm install
ENV MONGO="true" \
    REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
CMD [ "node", "server.js" ]  
