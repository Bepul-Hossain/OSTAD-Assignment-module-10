
1. Dockerize the Node.js (Express) app.
```
FROM node:18-alpine

WORKDIR /app 

COPY package*.json ./

RUN npm install --production

COPY . . 

EXPOSE 5000

ENV PORT=5000

CMD ["npm", "start"]
```
Also push the image to the DockerHub
![My Screenshot](images/1.png)
![My Screenshot](images/2.png)

2. Create a docker-compose.yml file that:

```
version: "3.8"

services:
  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - app

  app:
    image: bepul123/express-app:v1
    restart: always
    expose:
      - "5000"

```

3. Expose the application on port 8080.

4. Use Docker Compose to run everything.

5. Verify it's working in the browser.

![My Screenshot](images/2.png)
![My Screenshot](images/3.png)
![My Screenshot](images/4.png)
 