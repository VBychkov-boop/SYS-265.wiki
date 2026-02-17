# # Taskapp Docker project

This project, I built a task manager application with 4 containers.

* Nginx 
* Node.js/Express
* PostgreSQL
* Redis

For perquisites, you need: 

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

`version: "3.9"`

`networks:`
  `frontend_net:`
    `driver: bridge`
  `backend_net:`
    `driver: bridge`

`volumes:`
  `postgres_data:`
  `redis_data:`

`services:`

  `nginx:`
    `build:`
      `context: ./nginx`
      `dockerfile: Dockerfile`
    `container_name: taskapp_nginx`
    `ports:`
      `- "80:80"`
    `depends_on:`
      `- api`
    `networks:`
      `- frontend_net`
    `volumes:`
      `- ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro`
      `- ./nginx/static:/usr/share/nginx/html:ro`
    `restart: unless-stopped`
    `healthcheck:`
      `test: ["CMD", "curl", "-f", "http://localhost/health"]`
      `interval: 30s`
      `timeout: 5s`
      `retries: 3`

  `api:`
    `build:`
      `context: ./backend`
      `dockerfile: Dockerfile`
      `target: production`
    `container_name: taskapp_api`
    `expose:`
      `- "3000"`
    `environment:`
      `NODE_ENV: production`
      `PORT: 3000`
      `DB_HOST: postgres`
      `DB_PORT: 5432`
      `DB_NAME: ${POSTGRES_DB:-taskdb}`
      `DB_USER: ${POSTGRES_USER:-taskuser}`
      `DB_PASS: ${POSTGRES_PASSWORD:-changeme}`
      `REDIS_HOST: redis`
      `REDIS_PORT: 6379`
      `SESSION_SECRET: ${SESSION_SECRET:-supersecretkey}`
    `depends_on:`
      `postgres:`
        `condition: service_healthy`
      `redis:`
        `condition: service_healthy`
    `networks:`
      `- frontend_net`
      `- backend_net`
    `restart: unless-stopped`
    `healthcheck:`
      `test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]`
      `interval: 20s`
      `timeout: 5s`
      `retries: 5`
      `start_period: 15s`

  `postgres:`
    `image: postgres:16-alpine`
    `container_name: taskapp_postgres`
    `environment:`
      `POSTGRES_DB: ${POSTGRES_DB:-taskdb}`
      `POSTGRES_USER: ${POSTGRES_USER:-taskuser}`
      `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-changeme}`
    `volumes:`
      `- postgres_data:/var/lib/postgresql/data`
      `- ./postgres-init/init.sql:/docker-entrypoint-initdb.d/init.sql:ro`
    `networks:`
      `- backend_net`
    `restart: unless-stopped`
    `healthcheck:`
      `test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-taskuser} -d ${POSTGRES_DB:-taskdb}"]`
      `interval: 10s`
      `timeout: 5s`
      `retries: 5`

  `redis:`
    `image: redis:7-alpine`
    `container_name: taskapp_redis`
    `command: >`
      `redis-server`
      `--appendonly yes`
      `--appendfsync everysec`
      `--maxmemory 128mb`
      `--maxmemory-policy allkeys-lru`
    `volumes:`
      `- redis_data:/data`
    `networks:`
      `- backend_net`
    `restart: unless-stopped`
    `healthcheck:`
      `test: ["CMD", "redis-cli", "ping"]`
      `interval: 10s`
      `timeout: 3s`
      `retries: 5`



nginx is the web server, and postgres is the database.

To test if it works, type 

`` docker-compose.yml````

## ## File 2: nginx/Dockerfile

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

* Check if the syntax is correct:
`docker built -t test-nginx ./nginx`

If there is a COPY failed or not found error, the Dockerfile syntax is good to go, it is missing the static folder which is expected at this part.


### File 3: nginx - Web Server Configuration

- Its main purpose is to handle incoming web traffic.

* Serves the static frontend.
* the api reverses proxies requests to the Node.js API container.
* Has health check endpoint for Docker

`worker_processes auto;`
`error_log /var/log/nginx/error.log warn;`
`pid       /var/run/nginx.pid;`

`events {`
    `worker_connections 1024;`
`}`

`http {`
    `include       /etc/nginx/mime.types;`
    `default_type  application/octet-stream;`

    `sendfile    on;`
    `tcp_nopush  on;`
    `keepalive_timeout 65;`
    `gzip on;`
    `gzip_types text/plain text/css application/json application/javascript;`

    `upstream api_backend {`
        `server api:3000;`
        `keepalive 16;`
    `}`

    `server {`
        `listen 80;`
        `server_name _;`

        `location = /health {`
            `access_log off;`
            `return 200 "nginx OK\n";`
            `add_header Content-Type text/plain;`
        `}`

        `location /api/ {`
            `proxy_pass         http://api_backend;`
            `proxy_http_version 1.1;`
            `proxy_set_header   Host $host;`
            `proxy_set_header   X-Real-IP $remote_addr;`
        `}`

        `location / {`
            `root  /usr/share/nginx/html;`
            `index index.html;`
            `try_files $uri $uri/ /index.html;`
        `}`
    `}`
`}`

To verify if this works, you can run:

`docker run --rm -v $(pwd)/nginx/nginx.conf:/etc/nginx/nginx.conf:ro nginx:1.25-alpine nginx -t`

This will give you a temporary nginx containers, and puts your config file into it. It runs nginx's built in syntax test (the -t flag)


### File 4: nginx/static/index.html - The Frontend UI
- Its main purpose s how the web page users see in their browser
* The HTML structure is the strucutr is the UI of the inteface.
* Sends new tasks via POST
* Updates and deletes tasks via PATCH/DELETE
* Handles the user interactions (checkboxes, buttons)

`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
  `<meta charset="UTF-8" />`
  `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`
  `<title>TaskApp</title>`
  `<style>`
    `* { box-sizing: border-box; margin: 0; padding: 0; }`
    `body {`
      `font-family: system-ui, sans-serif;`
      `background: #0f172a;`
      `color: #e2e8f0;`
      `min-height: 100vh;`
      `padding: 2rem;`
    `}`
    `h1 { font-size: 2rem; margin-bottom: 1.5rem; color: #7dd3fc; }`
    `.card {`
      `background: #1e293b;`
      `border-radius: 12px;`
      `padding: 1.5rem;`
      `margin-bottom: 1.5rem;`
    `}`
    `.row { display: flex; gap: .75rem; margin-bottom: 1rem; }`
    `input[type=text], select {`
      `flex: 1;`
      `padding: .6rem 1rem;`
      `border-radius: 8px;`
      `border: 1px solid #334155;`
      `background: #0f172a;`
      `color: #e2e8f0;`
    `}`
    `button {`
      `padding: .6rem 1.4rem;`
      `border: none;`
      `border-radius: 8px;`
      `background: #3b82f6;`
      `color: white;`
      `cursor: pointer;`
    `}`
    `.task {`
      `display: flex;`
      `align-items: center;`
      `gap: .75rem;`
      `padding: .75rem 1rem;`
      `border-radius: 8px;`
      `background: #0f172a;`
      `margin-bottom: .5rem;`
    `}`
    `.task .title { flex: 1; }`
    `.badge { font-size: .75rem; padding: .2rem .6rem; border-radius: 999px; }`
    `.badge.low    { background:#14532d; color:#86efac; }`
    `.badge.medium { background:#713f12; color:#fde68a; }`
    `.badge.high   { background:#7f1d1d; color:#fca5a5; }`
    `.done .title  { text-decoration: line-through; opacity: .5; }`
    `.del-btn { background: #ef4444; padding: .4rem .8rem; font-size: .8rem; }`
  `</style>`
`</head>`
`<body>`
  `<h1>📋 TaskApp</h1>`
  `<div class="card">`
    `<div class="row">`
      `<input type="text" id="taskInput" placeholder="New task..." />`
      `<select id="prioritySelect">`
        `<option value="low">Low</option>`
        `<option value="medium" selected>Medium</option>`
        `<option value="high">High</option>`
      `</select>`
      `<button onclick="addTask()">Add</button>`
    `</div>`
    `<div id="status">Loading...</div>`
  `</div>`
  `<div class="card">`
    `<div id="taskList"></div>`
  `</div>`
  `<script>`
    `const API = '/api/tasks';`
    `async function loadTasks() {`
      `const res = await fetch(API);`
      `const tasks = await res.json();`
      `const list = document.getElementById('taskList');`
      `list.innerHTML = '';`
      `tasks.forEach(t => {`
        `const div = document.createElement('div');`
        `div.className = 'task' + (t.done ? ' done' : '');`
        `div.innerHTML = ``
          `<input type="checkbox" ${t.done ? 'checked' : ''}`
                 `onchange="toggleTask(${t.id}, this.checked)" />`
          `<span class="title">${t.title}</span>`
          `<span class="badge ${t.priority}">${t.priority}</span>`
          `<button class="del-btn" onclick="deleteTask(${t.id})">✕</button>`;`
        `list.appendChild(div);`
      `});`
      `document.getElementById('status').textContent = `${tasks.length} task(s)`;`
    `}`
    `async function addTask() {`
      `const title = document.getElementById('taskInput').value.trim();`
      `const priority = document.getElementById('prioritySelect').value;`
      `if (!title) return;`
      `await fetch(API, {`
        `method: 'POST',`
        `headers: { 'Content-Type': 'application/json' },`
        `body: JSON.stringify({ title, priority })`
      `});`
      `document.getElementById('taskInput').value = '';`
      `loadTasks();`
    `}`
    `async function toggleTask(id, done) {`
      `await fetch(`${API}/${id}`, {`
        `method: 'PATCH',`
        `headers: { 'Content-Type': 'application/json' },`
        `body: JSON.stringify({ done })`
      `});`
      `loadTasks();`
    `}`
    `async function deleteTask(id) {`
      `await fetch(`${API}/${id}`, { method: 'DELETE' });`
      `loadTasks();`
    `}`
    `loadTasks();`
  `</script>`
`</body>`
`</html>`

You can't test this until the container is up because this is HTML. But I wanna make sure the file is in its right place: 

`cat nginx/static/index.html`

If it prints the content without any errors, you're good to go!


### File 5: API image recipe
Its main purpose is a build for the Nose.js API container.
- Installs only production npm packages
- Installs all packages for potential compilation (build)
- Final lean image with just whats needed to run
* creates a non root user for security purposes
* uses curl for health chekcks

`FROM node:20-alpine AS deps`
`WORKDIR /app`
`COPY package*.json ./`
`RUN npm ci --omit=dev`

`FROM node:20-alpine AS build`
`WORKDIR /app`
`COPY package*.json ./`
`RUN npm ci`
`COPY src/ ./src/`

`FROM node:20-alpine AS production`
`WORKDIR /app`
`RUN addgroup -S appgroup && adduser -S appuser -G appgroup`
`COPY --from=deps /app/node_modules ./node_modules`
`COPY src/ ./src/`
`COPY package*.json ./`
`RUN chown -R appuser:appgroup /app`
`USER root`
`RUN apk add --no-cache curl`
`USER appuser`
`EXPOSE 3000`
`CMD ["node", "src/index.js"]`

This is considered a "multi stage build". Three stages within one file. It includes:
- deps; installs only production dependencies
- build - installs everything, including the dev tools.
- production - final lean image using ONLY what is needed.

### File 6 - Node.js dependencies
Its main purpose is to list the npm packages the API needs.
go to `vi backend/package.json`

`{
  "name": "taskapp-api",
  "version": "1.0.0",
  "description": "TaskApp REST API",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "express-rate-limit": "^7.1.5",
    "ioredis": "^5.3.2",
    "pg": "^8.11.3",
    "rate-limit-redis": "^4.2.0"
  }
}`
To verify it works, and is json, type:
`cat backend/package.json | python -m json.tool`


File 7 - API logic 

Main purpose is the actual express.js APP code.

* Connects to PostgreSQL and Redis.

* Defines the 5 different API endpoints:
* GET
* POST
* PATCH
* DELETE

* It also stops users from spamming requests
`const express = require('express');`
`const { Pool }  = require('pg');`
`const Redis     = require('ioredis');`
`const rateLimit = require('express-rate-limit');`
`const RedisStore = require('rate-limit-redis').default;`

`const app  = express();`
`const PORT = process.env.PORT || 3000;`

`app.use(express.json());`

`const pool = new Pool({`
  `host:     process.env.DB_HOST     || 'localhost',`
  `port:     parseInt(process.env.DB_PORT || '5432'),`
  `database: process.env.DB_NAME     || 'taskdb',`
  `user:     process.env.DB_USER     || 'taskuser',`
  `password: process.env.DB_PASS     || 'changeme',`
  `max: 10,`
  `idleTimeoutMillis: 30000,`
`});`

`const redisClient = new Redis({`
  `host: process.env.REDIS_HOST || 'localhost',`
  `port: parseInt(process.env.REDIS_PORT || '6379'),`
  `lazyConnect: true,`
`});`

`redisClient.on('connect', () => console.log('Redis connected'));`
`redisClient.on('error',   (e) => console.error('Redis error:', e.message));`

`const limiter = rateLimit({`
  `windowMs: 60 * 1000,`
  `max: 100,`
  `standardHeaders: true,`
  `legacyHeaders: false,`
  `store: new RedisStore({`
    `sendCommand: (...args) => redisClient.call(...args),`
  `}),`
`});`
`app.use('/api/', limiter);`

`app.get('/api/health', async (_req, res) => {`
  `try {`
    `await pool.query('SELECT 1');`
    `await redisClient.ping();`
    `res.json({ status: 'ok', db: 'connected', cache: 'connected' });`
  `} catch (err) {`
    `res.status(503).json({ status: 'error', message: err.message });`
  `}`
`});`

`app.get('/api/tasks', async (_req, res) => {`
  `try {`
    `const { rows } = await pool.query(`
      `'SELECT * FROM tasks ORDER BY created_at DESC'`
    `);`
    `res.json(rows);`
  `} catch (err) {`
    `res.status(500).json({ error: err.message });`
  `}`
`});`

`app.post('/api/tasks', async (req, res) => {`
  `const { title, priority = 'medium' } = req.body;`
  `if (!title) return res.status(400).json({ error: 'title is required' });`
  `try {`
    `const { rows } = await pool.query(`
      `'INSERT INTO tasks (title, priority) VALUES (, ) RETURNING *',`
      `[title, priority]`
    `);`
    `res.status(201).json(rows[0]);`
  `} catch (err) {`
    `res.status(500).json({ error: err.message });`
  `}`
`});`

`app.patch('/api/tasks/:id', async (req, res) => {`
  `const { id } = req.params;`
  `const { done } = req.body;`
  `try {`
    `const { rows } = await pool.query(`
      `'UPDATE tasks SET done = , updated_at = NOW() WHERE id =  RETURNING *',`
      `[done, id]`
    `);`
    `if (!rows.length) return res.status(404).json({ error: 'Task not found' });`
    `res.json(rows[0]);`
  `} catch (err) {`
    `res.status(500).json({ error: err.message });`
  `}`
`});`

`app.delete('/api/tasks/:id', async (req, res) => {`
  `const { id } = req.params;`
  `try {`
    `const { rowCount } = await pool.query(`
      `'DELETE FROM tasks WHERE id = ', [id]`
    `);`
    `if (!rowCount) return res.status(404).json({ error: 'Task not found' });`
    `res.status(204).send();`
  `} catch (err) {`
    `res.status(500).json({ error: err.message });`
  `}`
`});`

`async function start() {`
  `try {`
    `await redisClient.connect();`
    `await pool.query('SELECT 1');`
    `console.log('PostgreSQL connected');`
    `app.listen(PORT, () =>`
      `console.log(`API listening on port ${PORT}`)`
    `);`
  `} catch (err) {`
    `console.error('Startup error:', err.message);`
    `process.exit(1);`
  `}`
`}`

`start();`

To test if this works, you need to vertify the syntax.

`node --check backend/src/index.js`

If there is no output, THAT IS GOOD. IT IS VALID.

# File 8: Database Scheme

Purpose: runs ONCE when postgres starts for the very first time.

* Creates the tasks table with colums: ID, title, priority, timestamps ETC.

* Adds an index for faster sorting by date

* Inserts 5 sample tasks, so that the app is not empty on the first load.

It only runs once intyo /docker-entrypoint-init.d/ which postgres executs only if the database doesnt exist
`CREATE TABLE IF NOT EXISTS tasks (
    id          SERIAL PRIMARY KEY,
    title       VARCHAR(255) NOT NULL,
    priority    VARCHAR(10)  NOT NULL DEFAULT 'medium'
                             CHECK (priority IN ('low', 'medium', 'high')),
    done        BOOLEAN      NOT NULL DEFAULT FALSE,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_tasks_created_at ON tasks (created_at DESC);

INSERT INTO tasks (title, priority) VALUES
    ('Set up Docker environment',   'high'),
    ('Write API documentation',     'medium'),
    ('Add authentication layer',    'high'),
    ('Configure CI/CD pipeline',    'medium'),
    ('Review pull requests',        'low');`




File 9: .env (Secret stuff)

* Its purpose is to store passwords and configuration outside of code.

* Stores database credentials, session secrets, docker compose.