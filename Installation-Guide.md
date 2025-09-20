# Installation Guide

Get the BC Code Intelligence MCP Server v1.2.0 running in minutes with the **Complete Specialist Bundle** - smart discovery, seamless handoffs, and 14 AI specialists.

> **🎯 v1.2.0**: Complete Specialist Bundle - 20+ MCP tools with intelligent specialist consultation system.

## ✨ Quick Install for VS Code

[![Install with NPX in VS Code](https://img.shields.io/badge/Install%20with%20NPX-VS%20Code-blue?style=for-the-badge&logo=visual-studio-code)](https://vscode.dev/redirect/mcp/install?name=bc-code-intel&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22bc-code-intelligence-mcp%22%5D%7D)

*One-click installation for VS Code. After installation, switch to Agent Mode and start using workflows.*

## 📋 Prerequisites

- **Node.js**: v18.0 or higher
- **npm**: v8.0 or higher
- **MCP Client**: VS Code (Agent Mode), Claude Desktop, Cursor, or any MCP-compatible client
- **Memory**: 512MB available RAM minimum
- **Storage**: 100MB for installation + knowledge base

## ⚡ Installation Options

### Option 1: NPM Package (Recommended)

```bash
# Install globally
npm install -g bc-code-intelligence-mcp

# Or locally in your project
npm install bc-code-intelligence-mcp
```

### Option 2: From Source

```bash
git clone https://github.com/JeremyVyska/bc-knowledgebase-mcp.git
cd bc-knowledgebase-mcp
npm install && npm run build
```

## ✅ Verification

Test your installation:

```bash
# Check version
npx bc-code-intelligence-mcp --version

# Health check
npx bc-code-intelligence-mcp --health-check
```

Expected output:
```
BC Knowledge Base MCP Server v1.1.0 🚀
✅ Contract validation system active
✅ 8 streamlined MCP tools ready
✅ 14 AI specialists loaded
✅ 87 topics across 24 domains
✅ Zero dead ends guaranteed
```

##  MCP Client Setup

### VS Code (Agent Mode)

Add to your `mcp.json`:
```json
{
  "servers": {
    "bc-code-intel": {
      "command": "npx",
      "args": ["bc-code-intelligence-mcp"]
    }
  }
}
```

### Claude Desktop

Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "bc-knowledge": {
      "command": "npx",
      "args": ["bc-code-intelligence-mcp"]
    }
  }
}
```

### Cursor

Add to Cursor's MCP configuration:
```json
{
  "mcpServers": {
    "bc-knowledge": {
      "command": "npx",
      "args": ["bc-code-intelligence-mcp"]
    }
  }
}
```

## 🎯 First Experience

Try your first workflow in any MCP client:

```
ask_bc_expert: "I took over this BC app, help me understand it"
```

You'll experience:
1. **Smart Routing**: Automatically starts comprehensive code review workflow
2. **Expert Guidance**: BC Solutions Architect provides systematic analysis
3. **Quality Gates**: Constitutional validation ensures reliable assessment
4. **Multi-Specialist Coordination**: Additional experts join as needed

## � Configuration (Optional)

### Basic Setup
Create `.bc-code-intel-config.json` in your project root:

```json
{
  "version_context": {
    "current_version": "24.0",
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
        "location": "./bc-code-intel-overrides" 
      }
    }
  ]
}
```

### Environment Variables

```bash
# BC Version Context
export BC_VERSION="24.0"

# Enable debug mode
export DEBUG="bc-code-intel:*"

# Custom configuration path
export BCKB_CONFIG_PATH="/path/to/config.json"
```

## 🔍 Troubleshooting

### Common Issues

**Permission Errors**:
```bash
npm config set prefix ~/.npm-global
export PATH=~/.npm-global/bin:$PATH
```

**Port Conflicts**:
```bash
npx bc-code-intelligence-mcp --port 3001
```

**Node Version Issues**:
```bash
node --version  # Should be v18+
nvm install 18 && nvm use 18
```

**MCP Tools Not Working**:
```bash
# Run contract validation
npx bc-code-intelligence-mcp --validate-contracts

# Check for dead ends
DEBUG=bc-code-intel:contracts npx bc-code-intelligence-mcp
```

### Debug Mode

Enable verbose logging:
```bash
DEBUG=bc-code-intel:* npx bc-code-intelligence-mcp
```

### Health Check

Full system validation:
```bash
npx bc-code-intelligence-mcp --health-check --verbose
```

## 🌟 What's New in v1.1.0

### 🛡️ Contract Validation System
- **Zero Dead Ends**: All 8 tools guaranteed to work
- **CI/CD Integration**: Prevents releases with broken tools
- **Runtime Validation**: Startup contract checking
- **Developer Guidelines**: Prevention documentation

### ⚡ Streamlined Tools (8 vs 19)
- **Better AI Discovery**: Fewer, clearer tools for AI agents
- **Smart Routing**: Tools automatically delegate to specialists
- **Universal Interface**: Works across all MCP clients
- **Preserved Functionality**: All capabilities maintained

### 🎯 Key Tools
1. **`find_bc_knowledge`** - Universal BC search
2. **`ask_bc_expert`** - Smart expert consultation with auto-routing
3. **`analyze_al_code`** - Comprehensive code analysis
4. **`get_bc_topic`** - Specific topic retrieval
5. **`start_bc_workflow`** - Unified workflow initiation
6. **`advance_workflow`** - Progress workflows
7. **`get_workflow_help`** - Workflow guidance
8. **`get_bc_help`** - Meta-guidance for next steps

## 📞 Getting Help

1. **Debug**: Use `DEBUG=bc-code-intel:* npx bc-code-intelligence-mcp`
2. **Health Check**: Run `npx bc-code-intelligence-mcp --health-check`
3. **Documentation**: Check specific guides for your use case
4. **Community**: GitHub Discussions
5. **Issues**: GitHub Issues for bugs

## ⏭️ Next Steps

After installation:

1. **[Quick Start Guide](Quick-Start)** - Learn the 8 streamlined tools
2. **[MCP Tools Reference](MCP-Tools-Reference)** - Complete tool documentation
3. **[Configuration Guide](Configuration-Layers)** - Advanced customization
4. **[Best Practices](Best-Practices)** - Workflow patterns

---

*Installation complete? Continue to the [Quick Start Guide](Quick-Start) to begin using your BC Knowledge Base MCP Server v1.1.0.*
