FROM node:20
# Create folder
WORKDIR /opt/server 
COPY package.json .
#moving all *js to current directory
COPY *.js .
# Dependency install
RUN npm install
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD [ "node", "server.js" ]  
