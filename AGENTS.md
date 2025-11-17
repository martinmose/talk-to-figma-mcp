# AGENTS.md - Development Guidelines

## Build Commands
- `bun run build` - Build the project using tsup
- `bun run build:watch` - Build with watch mode for development
- `bun run dev` - Alias for build:watch
- `bun run start` - Run the built server
- `bun run socket` - Run the WebSocket server
- `./scripts/setup.sh` - Initial setup script

## Code Style Guidelines

### TypeScript Configuration
- ES2022 target with ESNext modules
- Strict mode disabled (strict: false)
- Bun types included
- Output directory: `dist/`

### Import Style
- Use ES6 imports with `.js` extensions for MCP SDK
- Import external dependencies without file extensions
- Group imports: external libraries first, then internal modules

### Naming Conventions
- camelCase for variables and functions
- PascalCase for interfaces and types
- kebab-case for file names (except package.json)
- Descriptive names for Figma-related functions (e.g., `sendCommandToFigma`)

### Error Handling
- Use try-catch blocks for async operations
- Return structured error responses with type checking
- Log errors to stderr using custom logger
- Include error messages in MCP tool responses

### MCP Tool Development
- Use Zod schemas for parameter validation
- Return structured content arrays with proper types
- Include both success and error handling in each tool
- Use descriptive tool names following `verb_noun` pattern

### WebSocket Communication
- Use JSON message format with type field
- Handle connection lifecycle properly
- Include channel-based communication
- Log messages for debugging with structured format

### Environment Configuration
- **Port Configuration**: Use `FIGMA_PORT` environment variable to configure WebSocket server port (defaults to 3055)
- **Development**: Default port 3055, configurable via environment for different instances
- **Docker**: Expose port dynamically using `EXPOSE ${FIGMA_PORT:-3055}` for flexible deployment

### Testing
- No specific test framework configured
- Manual testing through Figma plugin interface
- Verify MCP tool responses through Cursor integration