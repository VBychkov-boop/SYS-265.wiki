# # Taskapp Docker project

This project, I built a task manager application with 4 containers.
* Nginx 
* Node.js/Express
* PostgreSQL
* Redis

For prequists, you need: 
`docker --version`
and check your version with
`docker compose version`
The version is IMPORTANT.
Every folder was made in either Vi, or Nano.
Before the configuration, make a directory for the app.
`mkdir -p taskapp/{nginx/statci,backend/src,postres-init}
cd taskapp
### ### File 1: docker-compose.yml
The first file will be a yml file. It defines and connects all the containers together.
It makes 2 isolates networks (shown in frontend_net, and backend_net), defines the services, sets up volumes for data, and configures health checks to make sure its running smoothly.
`
networks:
  frontend_net:
    driver: bridge
  backend_net:
    driver: bridge

volumes:
  postgres_data:
  redis_data:

services:

  nginx:
    build:
      context: ./nginx
      dockerfile: Dockerfile
    container_name: taskapp_nginx
    ports:
      - "80:80"
    depends_on:
      - api
    networks:
      - frontend_net
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/static:/usr/share/nginx/html:ro
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
      target: production
    container_name: taskapp_api
    expose:
      - "3000"
    environment:
      NODE_ENV: production
      PORT: 3000
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${POSTGRES_DB:-taskdb}
      DB_USER: ${POSTGRES_USER:-taskuser}
      DB_PASS: ${POSTGRES_PASSWORD:-changeme}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      SESSION_SECRET: ${SESSION_SECRET:-supersecretkey}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - frontend_net
      - backend_net
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]
      interval: 20s
      timeout: 5s
      retries: 5
      start_period: 15s

  postgres:
    image: postgres:16-alpine
    container_name: taskapp_postgres
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-taskdb}
      POSTGRES_USER: ${POSTGRES_USER:-taskuser}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-changeme}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./postgres-init/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend_net
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-taskuser} -d ${POSTGRES_DB:-taskdb}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: taskapp_redis
    command: >
      redis-server
      --appendonly yes
      --appendfsync everysec
      --maxmemory 128mb
      --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    networks:
      - backend_net
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5`

nginx is the web server, and postgres is the database.

``To test if it works, type`` docker-compose.yml````

``## ## File 2: nginx/Dockerfile``

``CD into the nginx/Dockerfile.``
``FROM nginx:1.25-alpine``

``RUN rm /etc/nginx/conf.d/default.conf``

``RUN apk add --no-cache curl``

``COPY static/ /usr/share/nginx/html/``

``EXPOSE 80``

This file is a ****Web server Image Recipe.****

- Its main purpose is just basic instructions to build the container image.
 * Starts from the official nginx Alpine Linux image.
 * Installs curl for the system, which is needed for health checks.
 * It copies the static HTML files into the container
 * It also exposes port 80.

### FIle 3: nginx - Web Server Configuration
- Its main purpose is to handle incoming web traffic.
* Serves the static frontend.
* the api reverses proxies requests to the Node.js API container.
* Has health check endpoint for Docker

### File 4: nginx/static/index.html - The Frontend UI
- Its main purpose s how the web page users see in their browser
* The HTML structure is the strucutr is the UI of the inteface.
* Sends new tasks via POST
* Updates and deletes tasks via PATCH/DELETE
* Handles the user interactions (checkboxes, buttons)

### File 5: API image recipe
Its main purpose is a build for the Nose.js API container.
- Installs only production npm packages
- Installs all packages for potential compilation (build)
- Final lean image with just whats needed to run
* creates a non root user for security purposes
* uses curl for health chekcks

### File 6 - Node.js dependencies
Its main purpose is to list the npm packages the API needs.

File 7 - API logic 

Main purpose is the actual express.js APP code.

* Connects to Post