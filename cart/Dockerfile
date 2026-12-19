FROM node:20
# Create folder
WORKDIR /opt/server 
EXPOSE 8080
COPY package.json .
#moving all *js to current directory
COPY *.js .
# Dependency install
RUN npm install
ENV REDIS_HOST="redis" \
    CATALOGUE_HOST="catalogue" \
    CATALOGUE_PORT="8080"
CMD [ "node", "server.js" ]  
