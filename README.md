# Tic Tac Toe

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6)
![React](https://img.shields.io/badge/React-19-61DAFB)
![Express](https://img.shields.io/badge/Express-5-000000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ready-4169E1)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748)
![Socket.io](https://img.shields.io/badge/Socket.io-4-010101)
![License](https://img.shields.io/badge/License-ISC-lightgrey)

A fullstack Tic Tac Toe game application with real-time multiplayer gameplay, user authentication, and watch party features. Built with a neon-themed UI and modern web technologies.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [Database Setup](#database-setup)
- [API Routes](#api-routes)
- [WebSocket Events](#websocket-events)
- [Contributing](#contributing)
- [License](#license)

## Features

- **User Authentication** – Register and login with email/password using JWT tokens
- **Real-time Multiplayer** – Play Tic Tac Toe against other players in real-time via WebSocket
- **Waiting Room** – Join a waiting room and get matched with another player automatically
- **Game Room** – Play multiple rounds (best of 5) with score tracking
- **Watch Party** – Spectate ongoing games in real-time
- **Reconnection Support** – Reconnect to an ongoing game if disconnected
- **Neon-themed UI** – Modern, visually appealing interface with animations and particle effects

## Tech Stack

### Backend
- **Runtime:** Node.js
- **Language:** TypeScript
- **Framework:** Express 5
- **WebSocket:** Socket.io 4
- **ORM:** Prisma 7
- **Database:** PostgreSQL
- **Authentication:** JSON Web Tokens (jsonwebtoken)
- **Environment:** dotenv

### Frontend
- **Framework:** React 19
- **Language:** TypeScript
- **Build Tool:** Vite 7
- **Routing:** React Router 7
- **Styling:** Tailwind CSS 4 (via shadcn/ui)
- **HTTP Client:** Axios
- **WebSocket Client:** Socket.io Client 4
- **UI Components:** Radix UI, Lucide React icons
- **Notifications:** React Hot Toast

## Project Structure

```
TicTacToe/
├── Backend/
│   ├── prisma/
│   │   └── schema.prisma          # Database schema
│   ├── src/
│   │   ├── generated/prisma/      # Generated Prisma client
│   │   ├── services/
│   │   │   ├── gameManager.ts     # Game room management
│   │   │   ├── gameService.ts     # Game logic
│   │   │   └── waitingRoomService.ts # Waiting room logic
│   │   ├── http.ts                # HTTP routes
│   │   ├── index.ts               # Server entry point
│   │   └── ws.ts                  # WebSocket handler
│   ├── package.json
│   └── tsconfig.json
├── Frontend/
│   ├── src/
│   │   ├── components/ui/         # shadcn/ui components
│   │   ├── lib/
│   │   │   └── socket.ts          # Socket.io client hook
│   │   ├── App.tsx                # Landing page
│   │   ├── main.tsx               # App entry with routing
│   │   ├── login.tsx              # Login page
│   │   ├── register.tsx           # Register page
│   │   ├── dashboard.tsx          # User dashboard
│   │   ├── gameroom.tsx           # Game room page
│   │   └── watchparty.tsx         # Watch party page
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
└── README.md
```

## Screenshots

<!-- Add screenshots of your application here -->

> _Screenshots coming soon_

## Prerequisites

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **PostgreSQL** (running instance)

## Installation and Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/shivanshsin0203/TicTacToe.git
   cd TicTacToe
   ```

2. **Install backend dependencies**

   ```bash
   cd Backend
   npm install
   ```

3. **Install frontend dependencies**

   ```bash
   cd ../Frontend
   npm install
   ```

## Environment Variables

> ⚠️ **Note:** No `.env.example` file was found in this repository. The following variables were inferred from the source code and may be incomplete or inaccurate. Please verify against the actual codebase.

Create a `.env` file in the `Backend/` directory:

```env
PORT=3001
DATABASE_URL=postgresql://user:password@localhost:5432/tictactoe
JWT_SECRET=your_jwt_secret_key
```

## Running the Project

### Backend

```bash
cd Backend

# Development mode (with auto-reload)
npm run dev

# Production build
npm start
```

The backend server will start on `http://localhost:3001` (or the port specified in your `.env` file).

### Frontend

```bash
cd Frontend

# Development mode
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

The frontend development server will start on `http://localhost:5173` (default Vite port).

## Database Setup

This project uses **PostgreSQL** with **Prisma ORM**.

1. **Ensure PostgreSQL is running** on your machine or a remote server.

2. **Update the `DATABASE_URL`** in your `.env` file with your PostgreSQL connection string.

3. **Run Prisma migrations** to create the database tables:

   ```bash
   cd Backend
   npx prisma migrate dev --name init
   ```

4. **Generate the Prisma client** (if not already generated):

   ```bash
   npx prisma generate
   ```

### Database Schema

The database contains a single `User` model:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  password  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

## API Routes

The backend exposes the following HTTP endpoints (via `http.ts`):

| Method | Route          | Description          |
|--------|----------------|----------------------|
| POST   | `/api/register` | Register a new user  |
| POST   | `/api/login`    | Login and get JWT    |

## WebSocket Events

The game uses Socket.io for real-time communication. Connect to the server at `ws://localhost:3001`.

### Client → Server Events

| Event              | Payload                                    | Description                              |
|--------------------|--------------------------------------------|------------------------------------------|
| `join-room`        | `roomId: string, uniqueId: string`         | Join a game room or waiting room         |
| `make-move`        | `{ roomId, row, col, playerId }`           | Make a move on the board                 |
| `join-watching`    | `roomId: string`                           | Join a room as a spectator               |
| `disconnect-win`   | `{ roomId, disconnectedPlayerId }`         | Declare win due to opponent disconnect   |

### Server → Client Events

| Event                  | Payload                                    | Description                              |
|------------------------|--------------------------------------------|------------------------------------------|
| `start-game`           | `gameState`                                | Game has started with two players        |
| `game-state`           | `gameState`                                | Updated game state after a move          |
| `game-over`            | `"player wins"` or `"Draw"`                | Game has ended                           |
| `check-reconnect`      | `gameState`                                | Reconnection data for a player           |
| `player-disconnected`  | `playerId`                                 | An opponent has disconnected             |
| `start-watching`       | `gameState`                                | Current game state for spectators        |

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## License

This project is licensed under the ISC License.