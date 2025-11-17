# Publishing Guide

## Prerequisites

1. Create an npm account at https://www.npmjs.com if you don't have one
2. Login to npm: `npm login`
3. Make sure you're on the main branch and everything is committed

## Before Publishing

1. **Update version** in `package.json`:
   ```bash
   npm version patch  # for bug fixes
   npm version minor  # for new features
   npm version major  # for breaking changes
   ```

2. **Build the project**:
   ```bash
   bun run build
   ```

3. **Test locally**:
   ```bash
   # Test the MCP server
   node dist/server.js
   
   # Test the WebSocket server
   node dist/socket.js
   ```

4. **Verify package contents**:
   ```bash
   npm pack --dry-run
   ```

## Publishing to npm

1. **Publish**:
   ```bash
   npm publish
   ```
   
   Or use the provided script:
   ```bash
   bun run pub:release
   ```

2. **Verify on npm**:
   - Check https://www.npmjs.com/package/talk-to-figma-mcp
   - Test installation:
     ```bash
     npx talk-to-figma-mcp@latest
     npx talk-to-figma-socket
     ```

## Post-Publishing

1. **Update the README** if needed
2. **Tag the release** in git:
   ```bash
   git tag v0.4.0
   git push origin v0.4.0
   ```

3. **Create GitHub release** with changelog

## Package Structure

The published package includes:
- `dist/` - Built JavaScript files (server.js, socket.js)
- `src/figma_mcp_plugin/` - Figma plugin source files
- `README.md` - Documentation

Users can install with:
```bash
npm install -g talk-to-figma-mcp
```

And use:
```bash
talk-to-figma-mcp          # Start MCP server
talk-to-figma-socket       # Start WebSocket server
```

Or without installation:
```bash
npx talk-to-figma-socket   # Run WebSocket server
```
