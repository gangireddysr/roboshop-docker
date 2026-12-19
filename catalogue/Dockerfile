FROM node:20.19.5-alpine3.21
WORKDIR /opt/server 
COPY package.json .
#moving all *js to current directory
COPY *.js .
# this may add extra cache memory
RUN npm install
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD [ "node", "server.js" ] 














# FROM node:20
# # Create folder
# WORKDIR /opt/server 
# COPY package.json .
# #moving all *js to current directory
# COPY *.js .
# # Dependency install
# RUN npm install
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD [ "node", "server.js" ]  
