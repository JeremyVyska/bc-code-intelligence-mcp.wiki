# Installation Guide

Get the BC Knowledge Base MCP Server running in minutes with this step-by-step installation guide.

## ✨ Quick Install for VS Code

[![Install with NPX in VS Code](https://img.shields.io/badge/Install%20with%20NPX-VS%20Code-blue?style=for-the-badge&logo=visual-studio-code)](https://vscode.dev/redirect/mcp/install?name=bckb&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22--package%3Dbckb-mcp-server%40alpha%22%2C%22bckb-server%22%5D%7D)

*One-click installation for VS Code or VS Code Insiders. After installation, switch to Agent Mode and refresh the tools list.*

## 📋 Prerequisites

### System Requirements
- **Node.js**: v18.0 or higher
- **npm**: v8.0 or higher (comes with Node.js)
- **Operating System**: Windows, macOS, or Linux
- **Memory**: 512MB available RAM minimum
- **Storage**: 100MB for installation + knowledge base

### Optional Dependencies
- **Git**: For accessing remote knowledge layers
- **VS Code**: For optimal development experience
- **MCP-compatible AI tool**: Claude Desktop, Cursor, or similar

## 🚀 Quick Installation

### Option 1: NPM Package (Recommended)

```bash
# Install globally for system-wide access
npm install -g bc-knowledgebase-mcp

# Or install locally in your project
npm install bc-knowledgebase-mcp
```

### Option 2: From Source

```bash
# Clone the repository
git clone https://github.com/your-org/bc-knowledgebase-mcp.git
cd bc-knowledgebase-mcp

# Install dependencies
npm install

# Build the project
npm run build

# Link for global access (optional)
npm link
```

## ✅ Verification

Test your installation:

```bash
# Check version
bc-mcp --version

# Test basic functionality
bc-mcp --test

# Start the server (should show listening message)
bc-mcp --port 3000
```

Expected output:
```
BC Knowledge Base MCP Server v1.0.0
✅ Embedded knowledge loaded (87 topics)
✅ Methodologies loaded (12 workflows)
✅ Server listening on port 3000
✅ Ready for MCP connections
```

## 🔧 Configuration

### Zero Configuration (Default)
The MCP server works immediately with embedded knowledge:

```json
{
  "layers": [
    {
      "name": "embedded",
      "priority": 0,
      "source": { "type": "embedded" },
      "enabled": true
    }
  ]
}
```

### Basic Configuration File
Create `.bcbp-config.json` in your project root:

```json
{
  "version_context": {
    "current_version": "23.1",
    "enforce_compatibility": true
  },
  "layers": [
    {
      "name": "embedded",
      "priority": 0,
      "source": { "type": "embedded" }
    },
    {
      "name": "project",
      "priority": 100,
      "source": { 
        "type": "local", 
        "location": "./bcbp-overrides" 
      }
    }
  ]
}
```

## 🔌 MCP Client Integration

### Claude Desktop Integration

Add to your Claude Desktop configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "bc-knowledge": {
      "command": "bc-mcp",
      "args": ["--config", ".bcbp-config.json"],
      "env": {
        "BC_VERSION": "23.1"
      }
    }
  }
}
```

### VS Code Integration

Install the BC Knowledge Base extension:

```bash
# Install from VS Code Marketplace
code --install-extension bc-knowledgebase.mcp-integration
```

Or configure manually in `mcp.json`:

```json
{
  "servers": {
    "bckb": {
        "command": "npx",
        "args": ["--package=bckb-mcp-server@alpha", "bckb-server"]
    }
  }
}
```

### Cursor Integration

Add to Cursor's MCP configuration:

```json
{
  "mcpServers": {
    "bc-knowledge": {
      "command": "bc-mcp",
      "args": ["--cursor-mode"],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

## 🌐 Environment Variables

Configure via environment variables:

```bash
# BC Version Context
export BC_VERSION="23.1"

# Custom knowledge location
export BCBP_KNOWLEDGE_URL="https://github.com/company/bc-knowledge"

# Configuration file path
export BCBP_CONFIG_PATH="/path/to/config.json"

# Debug mode
export BCBP_DEBUG=true

# Cache directory
export BCBP_CACHE_DIR="~/.bcbp/cache"
```

## 📁 Directory Structure After Installation

```
your-project/
├── .bcbp-config.json           # Configuration file
├── bcbp-overrides/             # Project-specific overrides
│   ├── domains/
│   ├── specialists/
│   └── methodologies/
├── node_modules/
│   └── bc-knowledgebase-mcp/   # Installed package
│       ├── embedded-knowledge/ # Default knowledge base
│       └── src/               # Server implementation
└── package.json
```

## 🔍 Troubleshooting Installation

### Common Issues

#### Permission Errors
```bash
# Fix npm permission issues
npm config set prefix ~/.npm-global
export PATH=~/.npm-global/bin:$PATH
```

#### Port Conflicts
```bash
# Use different port
bc-mcp --port 3001
```

#### Node Version Issues
```bash
# Check Node version
node --version

# Use Node Version Manager
nvm install 18
nvm use 18
```

#### Knowledge Base Loading Errors
```bash
# Clear cache and retry
rm -rf ~/.bcbp/cache
bc-mcp --rebuild-cache
```

### Debug Mode

Enable verbose logging:

```bash
# Full debug output
DEBUG=bcbp:* bc-mcp

# Layer resolution debug
DEBUG=bcbp:layers bc-mcp

# Knowledge loading debug
DEBUG=bcbp:knowledge bc-mcp
```

### Health Check

Run comprehensive health check:

```bash
bc-mcp --health-check
```

Expected output:
```
🔍 BC Knowledge Base MCP Server Health Check

✅ Node.js version: v18.17.0 (compatible)
✅ NPM version: 9.6.7 (compatible)
✅ Installation: Complete
✅ Embedded knowledge: 87 topics loaded
✅ Methodologies: 12 workflows loaded
✅ Configuration: Valid
✅ Cache: Initialized
✅ Layers: 2 layers configured
✅ Network: Port 3000 available
✅ MCP Protocol: v2.0 compatible

🎉 All systems operational!
```

## 📞 Getting Help

If you encounter issues:

1. **Check the logs**: Use debug mode for detailed output
2. **Review configuration**: Validate your `.bcbp-config.json`
3. **Health check**: Run `bc-mcp --health-check`
4. **Documentation**: Check specific guides for your use case
5. **Community**: Ask questions in GitHub Discussions
6. **Issues**: Report bugs on GitHub Issues

## ⏭️ Next Steps

After successful installation:

1. **[Quick Start Guide](Quick-Start)** - Get familiar with basic usage
2. **[MCP Tools Reference](MCP-Tools-Reference)** - Learn available tools
3. **[Configuration Guide](Basic-Configuration)** - Customize for your needs
4. **[Knowledge System](Knowledge-System)** - Understand the knowledge domains

---

*Installation complete? Great! Continue to the [Quick Start Guide](Quick-Start) to begin using your BC Knowledge Base MCP Server.*