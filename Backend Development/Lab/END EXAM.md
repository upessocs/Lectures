# Final Examination Task: Containerize an Existing Application

## Objective

Containerize your existing Todo, Notes, or CMS application using Docker.

## Task Requirements

Your application must:

1. Be packaged using a `Dockerfile`.
2. Install all required dependencies inside the Docker image.
3. Run successfully inside a Docker container.
4. Expose the application through a mapped host port.
5. Store application data in a local directory mounted as a volume.
6. Preserve data after the container is stopped, removed, and recreated.
7. Include documentation explaining how to build and run the application.

## Required Application Features

Your existing application must support basic operations such as:

- Create data
- View data
- Update data
- Delete data

Examples:

- Todo: create, update, complete, and delete tasks.
- Notes: create, edit, view, and delete notes.
- CMS: create, update, view, and delete posts.

## Required Files

Submit the following:

```text
project/
├── application source code
├── Dockerfile
├── .dockerignore
├── README.md
└── docker-data/
```

`docker-data/` must contain the application database, JSON files, uploads, or other persistent data.

## Dockerfile Requirements

The Dockerfile must:

- Use an appropriate base image.
- Set a working directory.
- Copy dependency files.
- Install dependencies.
- Copy application source code.
- Set the application port.
- Expose the container port.
- Start the application using `CMD` or `ENTRYPOINT`.

The application must listen on:

```text
0.0.0.0
```

not only on `localhost`.

## Build the Image

Example:

```bash
docker build -t todo-app:v1 .
```

Verify the image:

```bash
docker images
```

## Run the Container with Persistent Storage

For an application running on port `3000`:

```bash
docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

For Windows PowerShell:

```powershell
docker run -d `
  --name todo-app `
  -p 8080:3000 `
  -v "${PWD}/docker-data:/app/data" `
  todo-app:v1
```

Open the application at:

```text
http://localhost:8080
```

The path `/app/data` must match the directory used by the application to store data.

## Persistence Demonstration

You must demonstrate that data is preserved:

```bash
docker stop todo-app
docker rm todo-app
```

Create the container again using the same volume:

```bash
docker run -d \
  --name todo-app \
  -p 8080:3000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

Previously created records must still be available.

## Required Docker Commands

Demonstrate the use of:

```bash
docker build
docker run
docker ps
docker logs
docker stop
docker rm
docker exec
```

## README Requirements

The `README.md` file must include:

- Application description.
- Technologies used.
- Local setup instructions.
- Docker image build command.
- Docker run command.
- Application URL.
- Volume mapping explanation.
- Data persistence test instructions.
- Useful Docker commands.

## Submission Evidence

Include screenshots showing:

1. Successful Docker image build.
2. Running container using `docker ps`.
3. Application running in the browser.
4. Data stored in `docker-data/`.
5. Container stopped and removed.
6. New container created.
7. Data available after recreating the container.

## Assessment

| Component | Marks |
|---|---:|
| Working application | 10 |
| Correct Dockerfile | 10 |
| Dependency installation | 5 |
| Image creation | 5 |
| Container execution | 5 |
| Port mapping | 5 |
| Local volume mapping | 10 |
| Data persistence demonstration | 5 |
| README documentation | 5 |
| **Total** | **60** |