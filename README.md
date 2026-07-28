# Project Management Tool

A full-featured project management application built with TypeScript, React, and Node.js. Manage teams, boards, tasks, sprints, and more with real-time collaboration, analytics, and integrations.

## Features

### Teams & Workspaces
- Create and manage multiple workspaces
- Invite team members with role-based permissions (Admin, Member, Viewer)
- Organize teams by department or project

### Boards & Lists
- Kanban-style boards with customizable columns
- Drag-and-drop task management
- Multiple board views: Kanban, Table, Calendar, Timeline
- Board templates for quick setup

### Tasks & Issues
- Rich task creation with descriptions, checklists, and attachments
- Labels, priorities, and custom fields
- Task dependencies and relationships
- Comments and activity history
- Time tracking and estimates

### Sprints & Agile
- Scrum and Kanban methodologies
- Sprint planning and backlog management
- Sprint burndown charts
- Velocity tracking
- Retrospective boards

### Analytics & Reporting
- Dashboard with key metrics
- Burndown and burnup charts
- Team workload distribution
- Custom report builder
- Export to CSV/PDF

### Notifications
- Real-time notifications via WebSocket
- Email digests and alerts
- In-app notification center
- Custom notification preferences

### Integrations
- Slack, Discord, and Microsoft Teams webhooks
- GitHub, GitLab, and Bitbucket integration
- Calendar sync (Google, Outlook)
- REST API and Webhook support

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Redux Toolkit, React Query |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL with Prisma ORM |
| Real-time | Socket.IO |
| Auth | JWT + OAuth2 (Google, GitHub) |
| Testing | Vitest, Playwright |
| CI/CD | GitHub Actions |
| Containerization | Docker, Docker Compose |

## Prerequisites

- Node.js >= 18.x
- PostgreSQL >= 14.x
- npm >= 9.x or yarn >= 1.22.x
- Docker (optional, for containerized development)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-org/project-management-tool.git
cd project-management-tool
```

### 2. Install dependencies

```bash
# Install all dependencies (root, client, server)
npm install

# Or install individually
cd client && npm install
cd ../server && npm install
```

### 3. Set up environment variables

Copy the example environment file and fill in your values:

```bash
cp .env.example .env
```

See [Environment Variables](#environment-variables) for details.

### 4. Set up the database

```bash
# Run database migrations
npm run db:migrate

# Seed with sample data (optional)
npm run db:seed
```

### 5. Start the development servers

```bash
# Start both client and server in development mode
npm run dev

# Or start individually
npm run dev:server   # Backend on http://localhost:4000
npm run dev:client   # Frontend on http://localhost:5173
```

### 6. Open the app

Visit [http://localhost:5173](http://localhost:5173) in your browser.

## Environment Variables

See [.env.example](.env.example) for a full list of required variables.

| Variable | Description | Default |
|----------|-------------|--------|
| `NODE_ENV` | Application environment | `development` |
| `PORT` | Server port | `4000` |
| `DATABASE_URL` | PostgreSQL connection string | — |
| `JWT_SECRET` | Secret key for JWT signing | — |
| `JWT_EXPIRES_IN` | JWT token expiration | `7d` |
| `REDIS_URL` | Redis connection string (optional) | — |
| `CLIENT_URL` | Frontend URL for CORS | `http://localhost:5173` |

## Project Structure

```
project-management-tool/
├── client/                  # React frontend
│   ├── public/               # Static assets
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   ├── features/          # Feature-based modules
│   │   ├── hooks/             # Custom React hooks
│   │   ├── pages/             # Route pages
│   │   ├── services/          # API client and services
│   │   ├── store/             # Redux store and slices
│   │   ├── types/             # TypeScript type definitions
│   │   └── utils/             # Utility functions
│   ├── index.html
│   └── vite.config.ts
├── server/                  # Node.js backend
│   ├── prisma/              # Prisma schema and migrations
│   ├── src/
│   │   ├── controllers/      # Route handlers
│   │   ├── middleware/        # Express middleware
│   │   ├── models/            # Data models and types
│   │   ├── routes/            # API route definitions
│   │   ├── services/          # Business logic
│   │   ├── sockets/           # WebSocket handlers
│   │   ├── utils/             # Utility functions
│   │   └── index.ts           # Server entry point
│   └── tsconfig.json
├── shared/                  # Shared types and utilities
│   ├── types/               # Shared TypeScript interfaces
│   └── validation/          # Zod validation schemas
├── docker-compose.yml       # Docker Compose configuration
├── .env.example             # Environment variable template
├── .gitignore
├── package.json
└── README.md
```

## Usage Examples

### Creating a workspace

```bash
curl -X POST http://localhost:4000/api/workspaces \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "My Workspace",
    "description": "Team workspace for project X"
  }'
```

### Creating a board

```bash
curl -X POST http://localhost:4000/api/boards \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "workspaceId": "<workspace_id>",
    "name": "Sprint 1",
    "type": "kanban"
  }'
```

### Creating a task

```bash
curl -X POST http://localhost:4000/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "boardId": "<board_id>",
    "title": "Implement user authentication",
    "description": "Add JWT-based auth with Google OAuth",
    "priority": "high",
    "assigneeId": "<user_id>"
  }'
```

### Starting a sprint

```bash
curl -X POST http://localhost:4000/api/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "boardId": "<board_id>",
    "name": "Sprint 1",
    "startDate": "2025-01-01",
    "endDate": "2025-01-14",
    "goal": "Complete MVP features"
  }'
```

## API Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/workspaces` | List workspaces |
| POST | `/api/workspaces` | Create workspace |
| GET | `/api/workspaces/:id` | Get workspace details |
| PUT | `/api/workspaces/:id` | Update workspace |
| DELETE | `/api/workspaces/:id` | Delete workspace |
| GET | `/api/boards` | List boards |
| POST | `/api/boards` | Create board |
| GET | `/api/boards/:id` | Get board details |
| PUT | `/api/boards/:id` | Update board |
| DELETE | `/api/boards/:id` | Delete board |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks/:id` | Get task details |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |
| GET | `/api/sprints` | List sprints |
| POST | `/api/sprints` | Create sprint |
| PUT | `/api/sprints/:id/start` | Start sprint |
| PUT | `/api/sprints/:id/complete` | Complete sprint |
| GET | `/api/analytics/burndown` | Get burndown data |
| GET | `/api/analytics/velocity` | Get velocity data |

## Testing

```bash
# Run all tests
npm test

# Run frontend tests
npm run test:client

# Run backend tests
npm run test:server

# Run E2E tests
npm run test:e2e

# Run with coverage
npm run test:coverage
```

## Deployment

### Using Docker

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f
```

### Manual Deployment

```bash
# Build the client
cd client && npm run build

# Build the server
cd ../server && npm run build

# Start the server (serves client static files)
npm run start
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

## Support

- Documentation: [https://docs.project-mgmt.dev](https://docs.project-mgmt.dev)
- Issues: [GitHub Issues](https://github.com/your-org/project-management-tool/issues)
- Discord: [Join our Discord](https://discord.gg/project-mgmt)

## Roadmap

- [x] Core CRUD operations for workspaces, boards, tasks
- [x] Kanban board with drag-and-drop
- [x] User authentication and authorization
- [ ] Gantt chart view
- [ ] AI-powered task suggestions
- [ ] Mobile app (React Native)
- [ ] Offline mode with sync
- [ ] Advanced automation rules

---

Built with ❤️ by the Project Management Team
