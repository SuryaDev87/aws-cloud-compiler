# Cloud Compiler

**Write code in the browser. Run it on a remote execution service.**

Cloud Compiler is a browser-based coding environment with a Monaco editor and a Spring Boot API. It accepts source code and a language selection, then launches a Docker container to compile or execute the submitted program.

The current implementation supports **Python, Java, and C++**.

## Features

- Monaco-based editor with language-aware syntax highlighting.
- Starter templates for Python, Java, and C++.
- Remote execution through a Spring Boot REST endpoint.
- Docker-based execution containers.
- Network isolation for execution containers using Docker's `--net none`.
- Per-language memory limits.
- A 10-second process timeout.
- Execution status, elapsed time, and terminal-style output panel.

## Architecture

```text
                  Browser
                     |
                     v
             React + Vite UI
             Monaco Editor
                     |
             POST /api/compile
                     |
                     v
             Spring Boot API
                     |
                     v
              CompilerService
                     |
              Docker CLI
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Python      Java        C++
       container  container   container
          |          |          |
          +----------+----------+
                     |
                     v
             stdout / stderr
                     |
                     v
              Browser terminal
```

## Technology

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4 |
| Editor | Monaco Editor |
| Backend | Java 21, Spring Boot |
| Execution | Docker containers |
| Infrastructure | AWS EC2 |
| CI/CD | GitHub Actions, Docker Hub, SSH deployment |

## Repository layout

```text
.
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── CodeEditor.jsx
│       │   ├── Navbar.jsx
│       │   ├── TelemetryPanel.jsx
│       │   └── TerminalConsole.jsx
│       └── App.jsx
├── backend/
│   ├── src/main/java/com/example/demo/
│   │   ├── controller/
│   │   ├── dto/
│   │   └── service/
│   ├── pom.xml
│   └── dockerfile
└── .github/workflows/deploy.yml
```

## How execution works

The frontend sends a JSON request containing `language` and `code` to `POST /api/compile`.

The backend selects an execution command based on the requested language:

| Language | Container image | Execution |
|---|---|---|
| Python | `python:3.10-slim` | Runs source from standard input |
| Java | `amazoncorretto:21-alpine` | Writes `Main.java`, compiles, then runs |
| C++ | `frolvlad/alpine-gxx` | Writes `main.cpp`, compiles, then runs |

The current service applies container memory limits, disables container networking, and terminates execution after 10 seconds. It returns captured output to the frontend.

> **Security note:** This is a learning project and the current container setup should not be treated as a production-grade hostile-code sandbox. Before exposing it to untrusted public users, add stronger isolation and controls: CPU and process limits, non-root execution, read-only filesystems, restricted capabilities, disk and output limits, safe image management, queue-based execution, and isolation of the Docker daemon. Review the backend carefully before deploying it publicly.

## Getting started

### Prerequisites

- Node.js and npm
- Java 21
- Maven 3.9+
- Docker Engine or Docker Desktop

### Backend

From the repository root:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

The application is configured to listen on port `8081`.

The backend process must be able to invoke Docker and start containers. Make sure Docker is running and the executing account has the required permissions.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

**Deployment configuration:** The current frontend source contains a fixed API endpoint. Configure it for your own backend before running the app against a different environment; do not publish private infrastructure details or credentials in source code.

## API contract

### `POST /api/compile`

Request:

```json
{
  "language": "python",
  "code": "print('Hello, world!')"
}
```

Response shape:

```json
{
  "output": "Hello, world!"
}
```

Supported language values: `python`, `java`, `cpp` (also accepts `c++`).

## CI/CD

The GitHub Actions workflow builds the backend Docker image, pushes it to Docker Hub, and deploys it to an EC2 host over SSH. Configure the workflow's required secrets in GitHub Actions settings; never commit private keys, tokens, or host-specific credentials.

## Roadmap

- Move execution requests to a bounded job queue.
- Add CPU, process-count, disk, and output-size limits.
- Run containers as non-root with a read-only root filesystem and dropped capabilities.
- Add request validation and per-user rate limits.
- Make the backend URL environment-configurable in the frontend.
- Add automated backend and frontend tests.
- Add execution history and clearer compiler diagnostics.

## License

No license file is currently present. Contact the repository owner before reusing this code.
