# WebieGamie Project Structure

## Overview
WebieGamie is a modern 2D metaverse gaming platform built with a monorepo architecture using Turborepo. The project is organized to provide optimal development experience while maintaining scalability and performance.

## Architecture

```
webiegamie/
├── apps/                    # Application layer
│   ├── frontend/           # Main React frontend (Vite + React)
│   ├── http/              # HTTP API server (Express + TypeScript)
│   └── ws/                # WebSocket server (WebSocket + TypeScript)
├── packages/               # Shared packages
│   ├── ui/                # React component library
│   ├── db/                # Database schemas and utilities
│   ├── eslint-config/     # ESLint configuration
│   └── typescript-config/ # TypeScript configuration
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
└── config/                # Configuration files
```

## Technology Stack

### Frontend (apps/frontend)
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized builds
- **Styling**: CSS-in-JS or CSS modules
- **State Management**: React hooks and context
- **Real-time**: WebSocket client for live updates

### Backend API (apps/http)
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js for HTTP routing
- **Authentication**: JWT-based authentication
- **Validation**: Zod schema validation
- **Database**: Prisma ORM with PostgreSQL

### WebSocket Server (apps/ws)
- **Protocol**: WebSocket for real-time communication
- **Authentication**: JWT token validation
- **Room Management**: Dynamic room creation and management
- **Real-time Updates**: Live game state synchronization

### Shared Packages

#### UI Package (@webiegamie/ui)
- Reusable React components
- Design system components
- Icon library
- Animation utilities

#### Database Package (@webiegamie/db)
- Prisma schema definitions
- Database client utilities
- Migration scripts
- Seed data

#### Configuration Packages
- **ESLint**: Code quality and style enforcement
- **TypeScript**: Type checking and compilation settings

## Development Workflow

### Prerequisites
- Node.js 18+
- pnpm package manager
- PostgreSQL database

### Commands
```bash
# Install dependencies
pnpm install

# Start development servers
pnpm dev

# Build all packages
pnpm build

# Run linting
pnpm lint

# Run tests
pnpm test

# Clean build outputs
pnpm clean
```

## Key Features

### Real-time Gaming
- WebSocket-based multiplayer support
- Low-latency game state updates
- Room-based player management

### Scalable Architecture
- Monorepo structure for code sharing
- Type-safe APIs with TypeScript
- Modular component system

### Performance Optimized
- Code splitting and lazy loading
- Optimized bundle sizes
- Efficient caching strategies

## Deployment

### Frontend
- Vercel, Netlify, or custom hosting
- Static site generation capabilities
- CDN optimization

### Backend
- Node.js hosting (Railway, Render, etc.)
- Docker containerization
- Environment-based configuration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

MIT License - see LICENSE file for details.

---

*Built with ❤️ by Tony Stark*
