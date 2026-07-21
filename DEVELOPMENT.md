# Development Guide

This document provides detailed information about the Orion OS v2 architecture, development workflows, and best practices.

## Architecture Overview

Orion OS v2 is built as a monorepo using Turborepo and pnpm workspaces. This architecture enables efficient code sharing, consistent tooling, and optimized build performance.

### Monorepo Structure

```
orion-os-v2/
├── apps/
│   └── desktop/              # Main desktop application
│       ├── src/              # React application source
│       ├── electron/         # Electron main process files
│       ├── public/           # Static assets
│       ├── dist/             # Production build output
│       ├── package.json      # App-specific dependencies
│       ├── tsconfig.json     # TypeScript configuration
│       ├── vite.config.ts    # Vite build configuration
│       └── tailwind.config.js # Tailwind CSS configuration
├── packages/
│   ├── ui/                   # Shared UI components
│   │   ├── src/              # Component source files
│   │   ├── package.json      # UI package dependencies
│   │   └── tsconfig.json     # TypeScript configuration
│   └── shared/              # Shared utilities and types
│       ├── src/              # Utility source files
│       ├── package.json      # Shared package dependencies
│       └── tsconfig.json     # TypeScript configuration
├── .eslintrc.json           # Root ESLint configuration
├── .prettierrc              # Prettier configuration
├── .prettierignore          # Prettier ignore patterns
├── .gitignore               # Git ignore patterns
├── turbo.json               # Turborepo configuration
├── pnpm-workspace.yaml      # pnpm workspace configuration
├── package.json             # Root package.json
├── tsconfig.json            # Root TypeScript configuration
└── README.md                # Project documentation
```

### Package Dependencies

**apps/desktop** depends on:
- `@orion-os/ui` - Shared UI components
- `@orion-os/shared` - Shared utilities and types

**packages/ui** depends on:
- React (peer dependency)

**packages/shared** depends on:
- No external dependencies (pure TypeScript utilities)

## Technology Stack Details

### Build System

**Turborepo**
- Manages build pipelines across the monorepo
- Provides caching for faster builds
- Enables parallel task execution
- Handles task dependencies

**pnpm Workspaces**
- Manages cross-package dependencies
- Efficient disk space usage through content-addressable storage
- Fast installation times

### Frontend Framework

**React 19**
- Latest React features including automatic batching
- Concurrent rendering capabilities
- Improved developer experience

**TypeScript 5.5+**
- Strong type safety across the entire codebase
- Enhanced type inference
- Better IDE support

### Build Tool

**Vite**
- Lightning-fast HMR (Hot Module Replacement)
- Optimized production builds
- Native ES modules support
- Plugin ecosystem

### Styling

**Tailwind CSS**
- Utility-first CSS framework
- Highly customizable
- Excellent for consistent design systems
- Small bundle sizes through purging

### State Management

**Zustand**
- Lightweight state management
- Simple API
- No boilerplate
- TypeScript-first design

**TanStack Query**
- Server state management
- Caching and synchronization
- Background updates
- DevTools integration

### Code Quality

**ESLint**
- Code linting with TypeScript support
- React-specific rules
- Custom rule configurations

**Prettier**
- Code formatting
- Consistent code style
- Integration with ESLint

## Development Workflow

### Setting Up Development Environment

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd orion-os-v2
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Start development server**
   ```bash
   cd apps/desktop
   pnpm dev
   ```

### Building for Production

```bash
cd apps/desktop
pnpm build
```

The production build will be output to `apps/desktop/dist/`.

### Code Quality Checks

**Linting**
```bash
cd apps/desktop
pnpm lint
```

**Formatting**
```bash
cd apps/desktop
pnpm format
```

**Type Checking**
```bash
cd apps/desktop
pnpm build  # Includes TypeScript compilation
```

## Path Aliases

The project uses path aliases for cleaner imports:

- `@/*` - Points to `apps/desktop/src/*`
- `@orion-os/ui` - Points to `packages/ui/src`
- `@orion-os/shared` - Points to `packages/shared/src`

Example usage:
```typescript
import { Button } from '@orion-os/ui';
{ Button }
import { formatDate } from '@orion-os/shared';
import { useStore } from '@/store/useStore';
```

## TypeScript Configuration

### Project References

The project uses TypeScript project references for:
- Improved build performance
- Cross-package type checking
- Better IDE support

### Strict Mode

TypeScript strict mode is enabled for:
- No implicit any
- Strict null checks
- Strict function types
- Strict bind call apply
- Strict property initialization

## Development Best Practices

### Component Development

1. **Use functional components with hooks**
2. **Follow React best practices**
3. **Type all props and state**
4. **Keep components small and focused**
5. **Use shared components from `@orion-os/ui`**

### State Management

1. **Use Zustand for global state**
2. **Use TanStack Query for server state**
3. **Keep local state in components**
4. **Avoid prop drilling when possible**

### Styling

1. **Use Tailwind utility classes**
2. **Create reusable component patterns**
3. **Follow design system guidelines**
4. **Use semantic colors from Tailwind config**

### Code Organization

1. **Group related files together**
2. **Use barrel exports for clean imports**
3. **Keep business logic separate from UI**
4. **Use TypeScript interfaces for contracts**

## Troubleshooting

### Common Issues

**pnpm install fails**
- Clear pnpm cache: `pnpm store prune`
- Delete node_modules: `rm -rf node_modules`
- Reinstall: `pnpm install`

**TypeScript errors**
- Ensure all dependencies are installed
- Check tsconfig.json configurations
- Verify path aliases are correct

**Build fails**
- Check for circular dependencies
- Verify all imports are correct
- Ensure TypeScript compiles without errors

**Hot reload not working**
- Check Vite configuration
- Verify file watchers are working
- Check browser console for errors

## Performance Optimization

### Build Performance

- Turborepo caching reduces build times
- Parallel task execution speeds up builds
- Incremental builds only rebuild changed packages

### Runtime Performance

- Code splitting via dynamic imports
- Lazy loading of routes
- Image optimization
- Bundle size monitoring

## Testing Strategy

Future implementation will include:
- Unit tests with Vitest
- Component tests with React Testing Library
- E2E tests with Playwright
- Visual regression tests

## Deployment

Future implementation will include:
- CI/CD pipeline configuration
- Automated testing
- Production build optimization
- Deployment automation

## Contributing Guidelines

1. Follow the existing code style
2. Write clear commit messages
3. Add tests for new features
4. Update documentation
5. Ensure all checks pass before PR

## Resources

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Turborepo Documentation](https://turbo.build/repo/docs)
- [pnpm Documentation](https://pnpm.io/)
