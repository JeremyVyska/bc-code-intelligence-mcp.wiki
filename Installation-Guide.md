# Installation Guide

Experience the revolutionary 1.1.0 workflow orchestration system with **contract validation**, **constitutional governance** and **14 AI specialists** in minutes. Transform your BC development with persona-driven workflows and systematic analysis.

> **🛡️ v1.1.0 Updates**: Zero Dead Ends Guarantee - Comprehensive contract validation system ensures all MCP tools work reliably for AI agents.

## 🚀 Revolutionary 1.1.0 Features

### 🛡️ Contract Validation System: Zero Dead Ends
**Production-Ready Reliability** with automated contract validation:
- ✅ **Automated Contract Validation**: All tool schemas verified against implementations
- ✅ **CI/CD Integration**: GitHub Actions prevent releases with dead ends
- ✅ **Runtime Validation**: Server startup contract checking
- ✅ **Zero Dead Ends**: All 8 tools guaranteed to work with AI agents
- ✅ **Developer Guidelines**: Prevention documentation and processes

### ⚡ MCP Prompts: The Game-Changing Interface
**9 Workflow Prompts** work instantly in any MCP-compatible client:
- `Analyze Performance` → BC Performance Analyst with constitutional validation
- `Conduct Security Review` → BC Security Auditor with absolute authority
- `Review Architecture` → BC Solutions Architect with systematic analysis
- `Code Quality Assessment` → BC Code Quality Specialist with constitutional standards
- `Error Analysis` → BC Debugging Specialist with root cause analysis
- `API Design Review` → BC API Designer with security and documentation validation
- `Data Architecture Review` → BC Database Architect with safety guarantees
- `Integration Strategy` → BC Integration Specialist with best practices
- `Development Guidance` → Multi-specialist coordination based on context

### 🎯 Constitutional Governance System
- **Absolute Quality Standards**: Constitutional constraints prevent quality shortcuts
- **Specialist Authority**: Domain experts have constitutional authority in their expertise areas
- **Multi-Specialist Coordination**: Automatic specialist collaboration for complex challenges
- **Systematic Workflows**: Proven methodologies with constitutional validation gates

## ✨ Quick Install for VS Code

[![Install with NPX in VS Code](https://img.shields.io/badge/Install%20with%20NPX-VS%20Code-blue?style=for-the-badge&logo=visual-studio-code)](https://vscode.dev/redirect/mcp/install?name=bckb&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22bckb-mcp-server%22%5D%7D)

*One-click installation for VS Code or VS Code Insiders. After installation, switch to Agent Mode and experience workflow orchestration.*

## 📋 Prerequisites

### System Requirements
- **Node.js**: v18.0 or higher
- **npm**: v8.0 or higher (comes with Node.js)
- **Operating System**: Windows, macOS, or Linux
- **Memory**: 512MB available RAM minimum
- **Storage**: 100MB for installation + knowledge base

### MCP Client Compatibility
- **VS Code**: Optimal experience with Agent Mode
- **Claude Desktop**: Full workflow orchestration support
- **Cursor**: Complete MCP prompt compatibility
- **Any MCP Client**: Universal workflow orchestration access

### Optional Dependencies
- **Git**: For accessing remote knowledge layers and specialist customization
- **Company/Team Layers**: For organizational specialist customization
- **Constitutional Configuration**: For custom governance constraints

## 🚀 Quick Installation

### Option 1: NPM Package (Recommended)

```bash
# Install globally for system-wide workflow orchestration access
npm install -g bc-knowledgebase-mcp

# Or install locally in your project
npm install bc-knowledgebase-mcp
```

### Option 2: From Source

```bash
# Clone the repository
git clone https://github.com/your-org/bc-knowledgebase-mcp.git
cd bc-knowledgebase-mcp

# Install dependencies and enable workflow orchestration
npm install

# Build the project with constitutional governance
npm run build

# Link for global access (optional)
npm link
```

## ✅ Verification & First Workflow

Test your 1.0.0 installation with workflow orchestration:

```bash
# Check version and constitutional governance
bc-mcp --version

# Test workflow orchestration system
bc-mcp --test-workflows

# Start the server with specialist system
bc-mcp --port 3000
```

Expected output:
```
BC Knowledge Base MCP Server v1.0.0 🚀
✅ Embedded knowledge loaded (87 topics across 24 domains)
✅ Constitutional governance system activated
✅ Specialist system loaded (14 AI specialists)
✅ Workflow orchestration ready (9 MCP prompts)
✅ Methodologies loaded (12 systematic workflows)
✅ Server listening on port 3000
✅ Ready for revolutionary workflow orchestration
```

### 🎯 First Workflow Experience

**Try your first MCP prompt in any compatible client:**

```
Analyze Performance: My customer list page is loading slowly
```

You'll experience:
1. **Automatic Specialist Selection**: BC Performance Analyst activated
2. **Constitutional Validation**: Performance baselines and safety checks
3. **Multi-Specialist Coordination**: Database and Code Quality specialists as needed
4. **Systematic Analysis**: Proven performance optimization methodology
5. **Constitutional Approval**: Quality gates ensure reliable improvements

## 🔧 Configuration

### Zero Configuration (Default)
The MCP server delivers immediate workflow orchestration value:

```json
{
  "constitutional_governance": {
    "enabled": true,
    "specialist_authority": "enforced",
    "quality_gates": "required"
  },
  "workflow_orchestration": {
    "mcp_prompts": "enabled",
    "automatic_specialist_selection": true,
    "multi_specialist_coordination": true
  },
  "layers": [
    {
      "name": "embedded",
      "priority": 0,
      "source": { "type": "embedded" },
      "specialists": "14_default_specialists",
      "workflows": "9_orchestration_pipelines"
    }
  ]
}
```

### Basic Configuration with Specialist Customization
Create `.bckb-config.json` in your project root:

```json
{
  "version_context": {
    "current_version": "24.0",
    "enforce_compatibility": true
  },
  "constitutional_governance": {
    "enabled": true,
    "security_authority": "absolute",
    "quality_standards": "enforced"
  },
  "workflow_orchestration": {
    "preferred_specialists": {
      "performance": "bc_performance_analyst",
      "security": "bc_security_auditor",
      "architecture": "bc_solutions_architect"
    },
    "workflow_preferences": {
      "multi_specialist_coordination": true,
      "constitutional_validation": "required"
    }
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
        "location": "./bckb-overrides" 
      },
      "specialist_customization": true,
      "constitutional_overrides": true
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

### VS Code Integration (Recommended)

**Agent Mode with Workflow Orchestration**:

1. Install VS Code with Agent Mode support
2. Add BC Knowledge Base MCP Server to your configuration
3. Switch to Agent Mode for full workflow orchestration experience

Configure in `mcp.json`:

```json
{
  "servers": {
    "bckb": {
        "command": "npx",
        "args": ["bckb-mcp-server"],
        "env": {
          "BCKB_WORKFLOW_ORCHESTRATION": "enabled",
          "BCKB_CONSTITUTIONAL_GOVERNANCE": "enforced"
        }
    }
  }
}
```

**Workflow Orchestration Quick Start in VS Code**:
1. Open any BC project
2. Switch to Agent Mode
3. Use MCP prompts: `Analyze Performance: [describe your issue]`
4. Experience specialist-driven constitutional governance

### Claude Desktop Integration

Add to your Claude Desktop configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "bc-knowledge": {
      "command": "bc-mcp",
      "args": ["--config", ".bckb-config.json"],
      "env": {
        "BC_VERSION": "24.0",
        "BCKB_WORKFLOW_MODE": "constitutional_governance",
        "BCKB_SPECIALIST_SYSTEM": "enabled"
      }
    }
  }
}
```

**Workflow Experience in Claude Desktop**:
1. Start any conversation
2. Use MCP prompts: `Conduct Security Review: API endpoints`
3. BC Security Auditor activated with constitutional authority
4. Experience systematic, validated security analysis

### Cursor Integration

Add to Cursor's MCP configuration:

```json
{
  "mcpServers": {
    "bc-knowledge": {
      "command": "bc-mcp",
      "args": ["--cursor-mode", "--workflow-orchestration"],
      "cwd": "${workspaceFolder}",
      "env": {
        "BCKB_CONSTITUTIONAL_GOVERNANCE": "enabled"
      }
    }
  }
}
```

**Workflow Experience in Cursor**:
1. Open BC project in Cursor
2. Use MCP prompts directly: `Review Architecture: Legacy extension modernization`
3. BC Solutions Architect leads architectural assessment
4. Constitutional validation ensures architectural integrity

## 🌐 Environment Variables

Configure workflow orchestration and constitutional governance:

```bash
# BC Version Context for Constitutional Compatibility
export BC_VERSION="24.0"

# Workflow Orchestration Configuration
export BCKB_WORKFLOW_ORCHESTRATION="enabled"
export BCKB_CONSTITUTIONAL_GOVERNANCE="enforced"
export BCKB_SPECIALIST_AUTHORITY="enabled"

# Specialist System Configuration
export BCKB_SECURITY_AUTHORITY="absolute"  # BC Security Auditor absolute authority
export BCKB_PERFORMANCE_VALIDATION="enabled"  # Constitutional performance gates
export BCKB_QUALITY_STANDARDS="enforced"  # Code quality constitutional constraints

# Custom knowledge location for specialist customization
export BCKB_KNOWLEDGE_URL="https://github.com/company/bc-knowledge"

# Configuration file path
export BCKB_CONFIG_PATH="/path/to/config.json"

# Debug workflow orchestration
export BCKB_DEBUG_WORKFLOWS=true

# Cache directory for constitutional validation
export BCKB_CACHE_DIR="~/.bckb/cache"
```

## 📁 Directory Structure After Installation

```
your-project/
├── .bckb-config.json              # Workflow orchestration configuration
├── bckb-overrides/                # Constitutional governance customization
│   ├── domains/                   # Domain-specific knowledge overrides
│   ├── specialists/               # Specialist behavior customization
│   │   ├── bc-security-auditor/   # Security constitutional constraints
│   │   ├── bc-performance-analyst/ # Performance validation rules
│   │   └── bc-solutions-architect/ # Architectural integrity standards
│   ├── methodologies/             # Workflow orchestration patterns
│   └── constitutional/            # Constitutional governance rules
├── node_modules/
│   └── bc-knowledgebase-mcp/      # 1.0.0 workflow orchestration system
│       ├── embedded-knowledge/    # 87 topics, 24 domains
│       ├── specialists/           # 14 AI specialists with constitutional authority
│       ├── workflows/            # 9 MCP prompt pipelines
│       └── src/                  # Constitutional governance engine
└── package.json
```

## 🎯 Quick Workflow Validation

### Test Constitutional Governance
```bash
# Validate specialist system
bc-mcp --test-specialists

# Test constitutional constraints
bc-mcp --test-constitutional-governance

# Verify workflow orchestration
bc-mcp --test-workflow-orchestration
```

### Experience Your First Workflow
**In any MCP client, try:**

1. **Performance Analysis**:
   ```
   Analyze Performance: Customer reports running slowly in production
   ```
   - BC Performance Analyst activates
   - Constitutional baselines established
   - Multi-specialist coordination (Database + Code Quality)
   - Constitutional validation gates ensure quality

2. **Security Review**:
   ```
   Conduct Security Review: API endpoints flagged in security scan
   ```
   - BC Security Auditor absolute constitutional authority
   - Systematic security analysis methodology
   - Compliance validation and risk assessment
   - Constitutional security constraints enforced

3. **Architecture Assessment**:
   ```
   Review Architecture: Legacy extension modernization for BC 24
   ```
   - BC Solutions Architect leads assessment
   - Multi-specialist coordination for comprehensive review
   - Constitutional architectural integrity validation
   - Systematic modernization roadmap with quality gates

## 🔍 Troubleshooting Installation

### Common Issues

#### Constitutional Governance Not Activating
```bash
# Verify specialist system
bc-mcp --verify-specialists

# Check constitutional engine
bc-mcp --verify-constitutional-governance

# Enable debug mode for workflows
export BCKB_DEBUG_WORKFLOWS=true
bc-mcp --test-workflows
```

#### MCP Prompts Not Working
```bash
# Verify MCP prompt registration
bc-mcp --list-prompts

# Test prompt functionality
bc-mcp --test-prompt "Analyze Performance"

# Check client MCP compatibility
bc-mcp --test-mcp-client
```

#### Permission Errors
```bash
# Fix npm permission issues
npm config set prefix ~/.npm-global
export PATH=~/.npm-global/bin:$PATH
```

#### Port Conflicts
```bash
# Use different port for workflow orchestration
bc-mcp --port 3001 --workflow-orchestration
```

#### Node Version Issues
```bash
# Check Node version (v18+ required for constitutional governance)
node --version

# Use Node Version Manager for constitutional governance compatibility
nvm install 18
nvm use 18
```

#### Specialist System Loading Errors
```bash
# Clear specialist cache and retry
rm -rf ~/.bckb/specialists-cache
bc-mcp --rebuild-specialists

# Verify specialist constitutional constraints
bc-mcp --validate-constitutional-governance
```

#### Knowledge Base Loading Errors
```bash
# Clear cache and retry with workflow orchestration
rm -rf ~/.bckb/cache
bc-mcp --rebuild-cache --enable-workflows
```

### Debug Mode

Enable verbose logging for workflow orchestration:

```bash
# Full debug output including constitutional governance
DEBUG=bckb:* bc-mcp --workflow-orchestration

# Specialist system debug
DEBUG=bckb:specialists bc-mcp --debug-specialists

# Constitutional governance debug
DEBUG=bckb:constitutional bc-mcp --debug-governance

# Layer resolution debug
DEBUG=bckb:layers bc-mcp

# Workflow orchestration debug
DEBUG=bckb:workflows bc-mcp --debug-workflows
```

### Health Check

Run comprehensive health check for 1.0.0 workflow orchestration:

```bash
bc-mcp --health-check --workflow-orchestration
```

Expected output:
```
🔍 BC Knowledge Base MCP Server v1.0.0 Health Check

✅ Node.js version: v18.17.0 (constitutional governance compatible)
✅ NPM version: 9.6.7 (workflow orchestration compatible)
✅ Installation: Complete with 1.0.0 features
✅ Embedded knowledge: 87 topics across 24 domains loaded
✅ Specialist system: 14 AI specialists with constitutional authority
✅ Workflow orchestration: 9 MCP prompts ready
✅ Constitutional governance: Enforcement enabled
✅ Methodologies: 12 systematic workflows loaded
✅ Configuration: Valid with specialist customization
✅ Cache: Initialized with constitutional validation
✅ Layers: Multi-layer specialist configuration ready
✅ Network: Port 3000 available for workflow orchestration
✅ MCP Protocol: v2.0 compatible with prompt support

🎉 Revolutionary 1.0.0 workflow orchestration fully operational!
```

## � Next Steps: Experience Constitutional Governance

### Immediate Next Actions
1. **Try Your First MCP Prompt**: `Analyze Performance: [describe your issue]`
2. **Experience Specialist Authority**: Let BC Security Auditor enforce constitutional constraints
3. **Explore Multi-Specialist Coordination**: Use `Review Architecture` for comprehensive analysis
4. **Trust Constitutional Validation**: See how quality gates prevent shortcuts

### Advanced Configuration
- **[Configuration Layers](Configuration-Layers)**: Customize specialists for your organization
- **[Specialists System](Specialists-System)**: Understand constitutional authority and domain expertise
- **[Methodology Framework](Methodology-Framework)**: Master systematic workflow processes

### Team Adoption
- **[Best Practices](Best-Practices)**: Constitutional governance patterns for team success
- **[Common Scenarios](Common-Scenarios)**: Real-world workflow orchestration examples

## 📞 Getting Help

If you encounter issues with 1.0.0 workflow orchestration:

1. **Check workflow logs**: Use `DEBUG=bckb:workflows bc-mcp --debug-workflows`
2. **Validate specialist system**: Run `bc-mcp --verify-specialists`
3. **Review constitutional governance**: Use `bc-mcp --test-constitutional-governance`
4. **Health check**: Run `bc-mcp --health-check --workflow-orchestration`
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