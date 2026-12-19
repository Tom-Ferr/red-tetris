# Red Tetris

Red Tetris is a full-stack multiplayer Tetris application featuring real-time gameplay, multiplayer lobbies, player progression and a persistent game economy.

The application uses a React and Redux frontend, a Node.js backend and Socket.IO for real-time client-server communication. PostgreSQL handles persistent player data, inventories and game history.

## Features

- **Real-time multiplayer:** Play against other players or cooperate in multiplayer games.
- **Game rooms:** Create and join rooms, manage players, configure game modes and follow active games.
- **Lobby management:** Real-time room updates, player lists and spectator support.
- **Player progression:** Persistent profiles, statistics, resources and game history.
- **In-game economy:** Shop, trading, crafting and inventory management.
- **Game modes:** Single-player, multiplayer PvP and cooperative gameplay.

## Architecture

The application is organised into four main components:

| Component | Technologies | Responsibilities |
|---|---|---|
| Frontend | React, Redux, Three.js | User interface, application state and game rendering |
| Backend | Node.js, Express, Socket.IO | Game logic, room management and real-time communication |
| Database | PostgreSQL | Player profiles, inventories, statistics and game history |
| Reverse proxy | Nginx | HTTP routing and WebSocket proxying |

### Communication

The frontend communicates with the backend through Socket.IO, allowing game events, player actions and room updates to be exchanged in real time.

The backend manages game sessions and coordinates communication between connected players.

### Infrastructure

Docker Compose orchestrates the application services:

- PostgreSQL for persistent storage.
- Node.js backend for application logic.
- React frontend for the client application.
- Nginx as the reverse proxy.
- Adminer for database administration.

## Requirements

- Docker Engine
- Docker Compose
- GNU Make

For development outside Docker:
- Node.js 20+
- npm

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Tom-Ferr/red-tetris.git
cd red-tetris
```

### 2. Configure environment variables

The application requires environment configuration for the database, backend, frontend and reverse proxy.

Create the following files:

**`.postgres.secret`**

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_DB=red_tetris
POSTGRES_HOST=db
POSTGRES_PORT=5432
```

**`.env`**

```env
REACT_APP_HOST=localhost
```

**`backend/.env`**

```env
NODE_ENV=production
SERVER_HOST=0.0.0.0
SERVER_PORT=3004
CLIENT_ADDR=http://localhost:8080
```

**`frontend/.env`**

```env
NODE_ENV=development
CLIENT_HOST=0.0.0.0
CLIENT_PORT=8080
BACKEND_URL=http://backend:3004
```

Adjust the configuration according to your environment. In particular, the Socket.IO allowed origin must match the address used to access the frontend.

Do not commit database credentials or other secrets.

### 3. Build and launch

Build the Docker images and start the application:

```bash
make up
```

Alternatively, run the services in the foreground:

```bash
make nodaemon
```

### 4. Access the application

Once the services are running:

| Service | Address |
|---|---|
| Red Tetris | http://localhost:8080 |
| Adminer | http://localhost:2121 |

## Development

The frontend and backend can also be started independently using npm.

Install dependencies:

```bash
npm install
```

Start the backend:

```bash
npm run srv-dev
```

Start the frontend in another terminal:

```bash
npm run client-dev
```

The frontend development server is available at `http://localhost:8080`.

## Testing

The project includes separate test suites for frontend behaviour, backend functionality and game classes.

Run the complete test suite:

```bash
npm test
```

Run individual test suites:

```bash
npm run test:frontend
npm run test:backend
npm run test:classes
```

Generate a coverage report:

```bash
npm run coverage
```

Coverage reports are generated using NYC and can be found in the `coverage/` directory.

When running through Docker, the test commands can be executed inside the backend container:

```bash
docker compose exec backend npm test
```

## Docker Management

The Makefile provides commands to manage the application:

| Command | Description |
|---|---|
| `make build` | Build backend and frontend images |
| `make up` | Build and start all services in the background |
| `make nodaemon` | Start services in the foreground |
| `make down` | Stop application services |
| `make test` | Run the game classes test suite |
| `make coverage` | Generate backend coverage reports |
| `make df` | Display Docker disk usage |

**Note:** `make prune` removes Docker volumes, including persistent PostgreSQL data. Use it only when you intend to reset the environment.

## Technologies

**Frontend**
- JavaScript (ES6+)
- React
- Redux
- Three.js
- Webpack
- Babel

**Backend**
- Node.js
- Express
- Socket.IO

**Database**
- PostgreSQL
- SQL

**Infrastructure & Tooling**
- Docker
- Docker Compose
- Nginx
- Make
- Adminer

## License

This project was developed as part of the 42 curriculum.
