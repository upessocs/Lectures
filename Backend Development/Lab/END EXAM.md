# Final Practical Examination Task

## Containerizing and Running an Existing Todo/Notes/CMS Application

### Duration

**40 minutes**

### Total Marks

**40 marks**

---

## 1. Objective

You have already developed a Todo, Notes, or CMS application. Your task is to package the application inside a Docker container along with all its dependencies.

The application must:

1. Build successfully using a `Dockerfile`.
2. Run inside a Docker container.
3. Expose the application through a mapped port.
4. Store application data in a Docker volume mapped to the local disk.
5. Preserve data even after the container is stopped or recreated.
6. Provide proper documentation for building and running the application.

You may use either:

- Node.js with Express, or
- Python with Flask/FastAPI/Django.

---

# 2. Application Requirements

Your application must provide basic CRUD functionality.

For a Todo application:

- Create a todo.
- View all todos.
- Update a todo.
- Delete a todo.
- Mark a todo as completed.

For a Notes or CMS application:

- Create a note or post.
- View all notes or posts.
- Update a note or post.
- Delete a note or post.

The existing application may be reused. You are not required to create a new application from the beginning.

---

# 3. Expected Project Structure

A possible project structure is:

```text
project/
├── src/
├── Dockerfile
├── .dockerignore
├── README.md
├── package.json
├── package-lock.json
```

For Python:

```text
project/
├── app/
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── README.md
```

The exact structure may be different depending on your framework.

---

# 4. Task 1: Verify the Existing Application

Before creating the Docker image, verify that the application works locally.

## Required Work

Run the application normally on your computer and demonstrate:

- The application starts successfully.
- The application is accessible in a browser or through an API client.
- Data can be created.
- Data can be viewed.
- Data can be updated.
- Data can be deleted.

## Hint

For Node.js:

```bash
npm install
npm start
```

For Python:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The application should listen on:

```text
0.0.0.0
```

Avoid binding only to:

```text
127.0.0.1
```

Inside a container, `127.0.0.1` makes the application accessible only inside the container.

---

# 5. Task 2: Configure the Application Port

The application must obtain its port from an environment variable.

## Node.js Example

```javascript
const PORT = process.env.PORT || 3000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on port ${PORT}`);
});
```

## Flask Example

```python
import os

port = int(os.environ.get("PORT", 5000))

app.run(host="0.0.0.0", port=port)
```

## FastAPI Example

```bash
uvicorn main:app --host 0.0.0.0 --port ${PORT:-8000}
```

## Hint

The port inside the container and the port on the host may be different.

Example:

```bash
docker run -p 8080:3000 todo-app
```

Here:

| Location | Port |
|---|---:|
| Host computer | 8080 |
| Container | 3000 |

The application is opened at:

```text
http://localhost:8080
```

---

# 6. Task 3: Identify the Persistent Data Directory

Find the directory where your application stores data.

Examples:

```text
data/
uploads/
storage/
database/
db/
```

If the application uses a JSON file:

```text
data/todos.json
```

If the application uses SQLite:

```text
data/app.db
```

The data directory must be separated from the application source code.

Recommended structure:

```text
project/
├── src/
├── data/
│   └── todos.json
├── Dockerfile
└── package.json
```

or:

```text
project/
├── app/
├── data/
│   └── app.db
├── Dockerfile
└── requirements.txt
```

## Hint

Do not store persistent data only inside the container filesystem. Container filesystems are temporary and may be lost when the container is removed.

---

# 7. Task 4: Create a `.dockerignore` File

Create a `.dockerignore` file to prevent unnecessary files from being copied into the image.

## Node.js Example

```text
node_modules
npm-debug.log
.git
.env
data
coverage
```

## Python Example

```text
.venv
__pycache__
*.pyc
.git
.env
data
```

The `data` directory is ignored because it will be mounted from the host using a volume.

## Hint

Do not copy:

- Local dependencies.
- Git history.
- Secret files.
- Temporary files.
- Existing local database files.

---

# 8. Task 5: Create the Dockerfile

## Option A: Node.js Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

RUN mkdir -p /app/data

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["npm", "start"]
```

If the project does not have a `package-lock.json` file, use:

```dockerfile
RUN npm install --omit=dev
```

instead of:

```dockerfile
RUN npm ci --omit=dev
```

---

## Option B: Python Flask Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PORT=5000

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN mkdir -p /app/data

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## Option C: Python FastAPI Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN mkdir -p /app/data

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

# 9. Task 6: Build the Docker Image

Build the image using the following command:

```bash
docker build -t todo-app:v1 .
```

You may replace `todo-app` with a suitable name.

Verify that the image exists:

```bash
docker images
```

## Expected Result

The image should appear in the output:

```text
REPOSITORY   TAG   IMAGE ID       CREATED        SIZE
todo-app     v1    abc123         Less than a minute
```

## Hint

If the build fails:

```bash
docker build --no-cache -t todo-app:v1 .
```

Read the error message carefully. Common problems include:

- Incorrect file name.
- Missing dependency file.
- Wrong start command.
- Incorrect application entry point.
- Missing package in `requirements.txt` or `package.json`.

---

# 10. Task 7: Run the Container Without Persistent Storage

First run the container without a volume:

```bash
docker run --name todo-test -p 8080:3000 todo-app:v1
```

For Flask:

```bash
docker run --name todo-test -p 8080:5000 todo-app:v1
```

For FastAPI:

```bash
docker run --name todo-test -p 8080:8000 todo-app:v1
```

Open the application:

```text
http://localhost:8080
```

## Test

Create at least two records and verify that they are visible.

Stop the container:

```bash
docker stop todo-test
```

Remove the container:

```bash
docker rm todo-test
```

Run a new container from the same image:

```bash
docker run --name todo-test -p 8080:3000 todo-app:v1
```

Check whether the records still exist.

## Observation

Without a volume, data stored inside the container may be lost when the container is removed.

---

# 11. Task 8: Run the Application with a Named Docker Volume

Create a Docker volume:

```bash
docker volume create todo-data
```

Run the container with the volume:

```bash
docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v todo-data:/app/data \
  todo-app:v1
```

For a Python application, change the internal port if required:

```bash
docker run -d \
  --name todo-app \
  -p 8080:5000 \
  -v todo-data:/app/data \
  todo-app:v1
```

## Explanation

```text
-v todo-data:/app/data
```

means:

| Part | Meaning |
|---|---|
| `todo-data` | Docker volume name |
| `/app/data` | Data directory inside the container |

The application must save its database or JSON files inside:

```text
/app/data
```

---

# 12. Task 9: Use a Local Directory as the Volume

The data must be saved in a directory on the local computer.

Create a local directory:

```bash
mkdir -p ./docker-data
```

Run the container:

```bash
docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

On Windows PowerShell:

```powershell
docker run -d `
  --name todo-app `
  -p 8080:3000 `
  -v "${PWD}/docker-data:/app/data" `
  todo-app:v1
```

On Windows CMD:

```cmd
docker run -d --name todo-app -p 8080:3000 -v "%cd%\docker-data:/app/data" todo-app:v1
```

## Expected Result

After creating application data, files should appear in:

```text
docker-data/
```

For example:

```text
docker-data/
├── todos.json
```

or:

```text
docker-data/
├── app.db
```

## Important Hint

The path inside the container must match the path used by the application.

If the application saves data to:

```text
./data/todos.json
```

and the working directory is `/app`, then the actual container path is:

```text
/app/data/todos.json
```

---

# 13. Task 10: Prove Data Persistence

Perform the following test.

## Step 1: Start the container

```bash
docker start todo-app
```

## Step 2: Create data

Create at least three records through the application.

## Step 3: Stop the container

```bash
docker stop todo-app
```

## Step 4: Remove the container

```bash
docker rm todo-app
```

## Step 5: Start a new container using the same local data directory

```bash
docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

## Step 6: Verify the data

Open the application and confirm that all previously created records are still available.

## Required Evidence

Students must show:

- The local `docker-data` directory.
- The data file or database file.
- The removed container.
- The newly created container.
- The previously stored records after restarting.

---

# 14. Task 11: Manage the Container

Use the following commands:

View running containers:

```bash
docker ps
```

View all containers:

```bash
docker ps -a
```

View application logs:

```bash
docker logs todo-app
```

Follow logs continuously:

```bash
docker logs -f todo-app
```

Stop the container:

```bash
docker stop todo-app
```

Start the container:

```bash
docker start todo-app
```

Restart the container:

```bash
docker restart todo-app
```

Open a shell inside the container:

```bash
docker exec -it todo-app sh
```

Inspect the volume:

```bash
docker inspect todo-app
```

---

# 15. Task 12: Add a Health Check

Add a health check to the Dockerfile.

## Node.js Example

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:3000/health || exit 1
```

The application should provide a health endpoint:

```javascript
app.get("/health", (req, res) => {
  res.json({ status: "ok" });
});
```

## Flask Example

```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

## Check Health Status

```bash
docker ps
```

The status should eventually show:

```text
healthy
```

## Hint

If `wget` is unavailable in the base image, either install it or use a simpler health check suitable for your application.

---

# 16. Optional Task: Use Docker Compose

Create a `compose.yml` file.

## Node.js Example

```yaml
services:
  todo-app:
    build: .
    container_name: todo-app
    ports:
      - "8080:3000"
    environment:
      PORT: 3000
      NODE_ENV: production
    volumes:
      - ./docker-data:/app/data
    restart: unless-stopped
```

Start the application:

```bash
docker compose up -d --build
```

View logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

Start it again:

```bash
docker compose up -d
```

## Important

Do not use:

```bash
docker compose down -v
```

when testing persistence, because it may remove named volumes.

---

# 17. Task 13: Write the README File

The `README.md` file must include the following sections:

```markdown
# Todo Application

## Features

- Create todo
- View todo
- Update todo
- Delete todo

## Technologies Used

- Node.js
- Express
- SQLite or JSON
- Docker

## Run Locally

```bash
npm install
npm start
```

## Build Docker Image

```bash
docker build -t todo-app:v1 .
```

## Run with Local Persistent Storage

```bash
mkdir -p docker-data

docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

## Access the Application

Open:

http://localhost:8080

## Useful Docker Commands

```bash
docker ps
docker logs todo-app
docker stop todo-app
docker rm todo-app
```

## Data Persistence

Application data is stored in the local `docker-data` directory. Data remains available even if the Docker container is removed.
```

---

# 18. Submission Requirements

Submit the following files:

```text
project/
├── application-source-code/
├── Dockerfile
├── .dockerignore
├── compose.yml             # Optional or compulsory if assigned
├── README.md
└── screenshots/
```

The screenshots should show:

1. Successful Docker image build.
2. Running container using `docker ps`.
3. Application open in the browser.
4. Data stored in the local directory.
5. Container stopped and removed.
6. New container created.
7. Data still available after recreation.
8. Docker logs.
9. Docker volume or bind mount configuration.

---

# 19. Marking Scheme

| Component | Marks |
|---|---:|
| Existing application works correctly | 8 |
| Correct Dockerfile | 10 |
| Correct dependency installation | 5 |
| Correct port configuration | 5 |
| Docker image builds successfully | 5 |
| Container runs successfully | 5 |
| Local directory volume mapping | 7 |
| Data persistence demonstration | 5 |
| README documentation | 3 |
| Code quality and organization | 2 |
| **Total** | **55** |

You may scale the marks to 50 if required.

---

# 20. Common Errors and Hints

## Error: Application works locally but not inside Docker

Check that the server listens on:

```text
0.0.0.0
```

not only:

```text
localhost
```

---

## Error: Browser shows connection refused

Check:

```bash
docker ps
docker logs todo-app
```

Also verify that the port mapping is correct:

```bash
-p 8080:3000
```

The second port must match the port used inside the container.

---

## Error: Data disappears

Check that:

1. The application saves data inside `/app/data`.
2. The volume is mounted to `/app/data`.
3. The application does not save data somewhere else.
4. The local directory is correctly mapped.

---

## Error: `npm ci` fails

Make sure both files exist:

```text
package.json
package-lock.json
```

Otherwise use:

```dockerfile
RUN npm install --omit=dev
```

---

## Error: Python module not found

Add the missing package to:

```text
requirements.txt
```

Then rebuild:

```bash
docker build --no-cache -t todo-app:v1 .
```

---

## Error: Old code is still running

Rebuild the image:

```bash
docker build --no-cache -t todo-app:v1 .
```

Then remove and recreate the container:

```bash
docker rm -f todo-app
```

---

## Error: Permission denied while writing data

The application may not have permission to write to the mounted directory.

Check:

```bash
docker exec -it todo-app sh
ls -la /app/data
```

The application must have write permission for `/app/data`.

---

# 21. Viva Questions

Students may be asked the following questions:

1. What is the difference between a Docker image and a container?
2. Why is a Dockerfile required?
3. What is the purpose of `WORKDIR`?
4. What does `EXPOSE` do?
5. Why do we use `-p 8080:3000`?
6. What is the difference between a Docker volume and a bind mount?
7. Why does data disappear when the container is removed without a volume?
8. Why should `node_modules` not be copied from the host?
9. What is the purpose of `.dockerignore`?
10. Why should an application listen on `0.0.0.0` inside a container?
11. What is the purpose of `docker logs`?
12. What happens when the Docker image is rebuilt?
13. Does removing a container automatically remove a named volume?
14. Where is the application data stored on the host?
15. What is the difference between `docker stop` and `docker rm`?

---

## Final Success Condition

The task is considered complete only when the student can demonstrate:

```text
Application source code
        ↓
Docker image
        ↓
Running container
        ↓
Local directory volume
        ↓
Data survives container removal and recreation
```

The most important command to demonstrate is:

```bash
docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```