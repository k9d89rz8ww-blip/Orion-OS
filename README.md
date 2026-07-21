# Orion OS v2

A premium AI Operating System for Windows, built with modern web technologies.

## Overview

Orion OS v2 is a next-generation AI-powered operating system interface designed for Windows. It combines the power of modern web technologies with native desktop capabilities to deliver a seamless, intelligent user experience.

## Technology Stack

- **Build System**: Turborepo with pnpm workspaces
- **Frontend**: React 19 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **State Management**: Zustand
- **Data Fetching**: TanStack Query
- **Routing**: React Router
- **Animations**: Framer Motion
- **Code Quality**: ESLint + Prettier
- **Package Manager**: pnpm

## Project Structure

```
orion-os-v2/
├── apps/
│   └── desktop/          # Main desktop application
├── packages/
│   ├── ui/              # Reusable UI components
│   └── shared/          # Shared utilities and types
├── turbo.json          # Turborepo configuration
├── pnpm-workspace.yaml # pnpm workspace configuration
└── tsconfig.json       # Root TypeScript configuration
```

## Getting Started

### Prerequisites

- Node.js >= 18.0.0
- pnpm >= 8.0.0

### Installation

```bash
# Install dependencies
pnpm install
```

### Development

```bash
# Start development server
cd apps/desktop
pnpm dev
```

The application will be available at `http://localhost:5173`.

### Building

```bash
# Build for production
cd apps/desktop
pnpm build
```

### Code Quality

```bash
# Lint code
cd apps/desktop
pnpm lint

# Format code
cd apps/desktop
pnpm format
```

## Architecture

Orion OS v2 follows a monorepo architecture using Turborepo for efficient build management and pnpm workspaces for dependency management.

### Key Design Principles

- **Modularity**: Clear separation between application code and shared packages
- **Type Safety**: Full TypeScript coverage with strict mode enabled
- **Performance**: Optimized builds with Turborepo's caching and parallel execution
- **Developer Experience**: Hot module replacement, fast builds, and excellent tooling

## Development Status

**Phase 1: Foundation** ✅ Complete

- [x] Turborepo workspace setup
- [x] pnpm workspaces configuration
- [x] Package structure (apps/desktop, packages/ui, packages/shared)
- [x] React + Vite configuration
- [x] Tailwind CSS setup
- [x] TypeScript project references
- [x] ESLint configuration
- [x] Prettier configuration
- [x] Path aliases
- [x] Hot reload
- [x] Build scripts
- [x] Development scripts

## Future Phases

See [TODO.md](./TODO.md) for detailed roadmap and upcoming features.

## Contributing

Contributions are welcome! Please ensure all code passes linting and formatting checks before submitting.

## License

Proprietary - All rights reserved

## Version

Current version: 2.0.0
