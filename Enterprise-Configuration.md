# Enterprise Configuration

Configuration guide for deploying BC Code Intelligence MCP Server in organizations with multiple teams and shared knowledge requirements.

## 🏢 What This Guide Covers

This guide shows how to configure the BC Code Intelligence MCP Server for organizations that need:
- **Shared team knowledge** across multiple development teams
- **Centralized BC standards** with team-specific customizations  
- **Git-based knowledge management** for version control and collaboration
- **Simple layer override system** for organizational hierarchy

## 🎯 Layer Capabilities

The BC Code Intelligence MCP Server provides a **simple but effective** layer-based knowledge system:

- ✅ **Local file overrides** - Project-specific knowledge in `./bc-code-intel-overrides/`
- ✅ **Git repository layers** - Team/company knowledge from Git repos  
- ✅ **Priority-based resolution** - Higher priority layers override lower ones
- ✅ **Basic authentication** - Token-based auth for private Git repos
- ✅ **Embedded knowledge base** - 87+ BC topics across 24 domains
- ✅ **Simple configuration** - JSON/YAML config files

## 🏗️ Simple Multi-Team Architecture

The real architecture is straightforward:

```
Project Layer (Priority 100)     ← ./bc-code-intel-overrides/
      ↓ overrides
Team Layer (Priority 50)         ← Git repo: team-bc-knowledge
      ↓ overrides  
Company Layer (Priority 25)      ← Git repo: company-bc-standards
      ↓ overrides
Embedded Layer (Priority 0)      ← Built-in BC knowledge base
```

> 💡 **Configuring for Your Organization?**
> 
> The **Chris Config specialist** can help you design the optimal layer structure for your enterprise setup. Get help with:
> - Choosing layer priorities for your organizational hierarchy
> - Setting up Git authentication (GitHub tokens, SSH keys, private repos)
> - Designing team and department layer structures
> - Troubleshooting multi-team configuration conflicts

## ⚙️ Multi-Team Configuration

### Configuration File Structure

The system uses simple JSON or YAML configuration files. Here's a realistic multi-team setup:

```json
{
  "layers": [
    {
      "name": "embedded",
      "priority": 0,
      "source": { "type": "embedded" },
      "enabled": true
    },
    {
      "name": "company-standards",
      "priority": 25,
      "source": {
        "type": "git",
        "url": "https://github.com/yourcompany/bc-standards",
        "branch": "main"
      },
      "enabled": true,
      "auth": {
        "type": "token",
        "token_env_var": "GITHUB_TOKEN"
      }
    },
    {
      "name": "team-practices",
      "priority": 50,
      "source": {
        "type": "git", 
        "url": "https://github.com/yourcompany/team-bc-knowledge",
        "branch": "main"
      },
      "enabled": true,
      "auth": {
        "type": "token",
        "token_env_var": "GITHUB_TOKEN"
      }
    },
    {
      "name": "project-overrides",
      "priority": 100,
      "source": {
        "type": "local",
        "path": "./bc-code-intel-overrides"
      },
      "enabled": true
    }
  ],
  "cache": {
    "strategy": "moderate",
    "ttl": {
      "git": "1h",
      "local": "immediate",
      "embedded": "permanent"
    }
  }
}
```

### Layer Types Explained

#### 1. Embedded Layer (Built-in)
- **What it is**: The base BC knowledge that comes with the MCP server
- **Content**: 87+ topics across 24 domains, 14 specialist definitions
- **Priority**: Always 0 (lowest)
- **Use case**: Foundation knowledge everyone gets

#### 2. Company Standards Layer (Git Repository)
- **What it is**: Your organization's BC coding standards and patterns
- **Content**: Company-specific best practices, approved patterns, prohibited practices
- **Priority**: Typically 10-30
- **Use case**: Organization-wide standards that override defaults

#### 3. Team Practice Layer (Git Repository)  
- **What it is**: Team-specific approaches and specialized knowledge
- **Content**: Team workflow patterns, specialized domain knowledge
- **Priority**: Typically 40-60
- **Use case**: Team expertise that extends company standards

#### 4. Project Override Layer (Local Files)
- **What it is**: Project-specific customizations and experiments
- **Content**: Project requirements, temporary overrides, custom specialists
- **Priority**: Typically 100+ (highest)
- **Use case**: Project-specific needs that override everything else

## 🔐 Authentication & Security

### Git Repository Authentication

For private repositories, you need to configure authentication:

#### GitHub Token Authentication
```bash
# Set your GitHub token
export GITHUB_TOKEN="ghp_your_token_here"
```

```json
{
  "auth": {
    "type": "token",
    "token_env_var": "GITHUB_TOKEN"
  }
}
```

#### SSH Key Authentication
```json
{
  "auth": {
    "type": "ssh",
    "key_path": "~/.ssh/id_rsa"
  }
}
```

### Security Settings

Basic security configuration options:

```json
{
  "security": {
    "enable_authentication": false,
    "enable_rate_limiting": true,
    "max_requests_per_minute": 100,
    "enable_audit_logging": false
  }
}
```

**Note**: The security system is basic - this isn't enterprise-grade security, just simple rate limiting and optional logging.

## 🚀 Deployment Options

### VS Code MCP Integration (Most Common)

Most users integrate the MCP server through VS Code's `mcp.json` configuration. Here's how to configure enterprise layers:

#### Basic VS Code Setup with Company Standards

Create or update your VS Code `mcp.json`:

```json
{
  "mcpServers": {
    "bc-code-intelligence": {
      "command": "npx",
      "args": ["bc-code-intelligence-mcp"],
      "env": {
        "GITHUB_TOKEN": "your_github_token_here"
      }
    }
  }
}
```

Then create a configuration file in your project or user directory:

**Option 1: Project-specific (recommended)**
```bash
# In your BC project root
echo '{
  "layers": [
    {"name": "embedded", "priority": 0, "source": {"type": "embedded"}, "enabled": true},
    {"name": "company", "priority": 25, "source": {"type": "git", "url": "https://github.com/yourcompany/bc-standards"}, "enabled": true, "auth": {"type": "token", "token_env_var": "GITHUB_TOKEN"}},
    {"name": "project", "priority": 100, "source": {"type": "local", "path": "./bc-code-intel-overrides"}, "enabled": true}
  ]
}' > bc-code-intel-config.json
```

**Option 2: User-wide configuration**
```bash
# Windows (PowerShell/CMD)
echo '{
  "layers": [
    {"name": "embedded", "priority": 0, "source": {"type": "embedded"}, "enabled": true},
    {"name": "company", "priority": 25, "source": {"type": "git", "url": "https://github.com/yourcompany/bc-standards"}, "enabled": true, "auth": {"type": "token", "token_env_var": "GITHUB_TOKEN"}}
  ]
}' > %USERPROFILE%\bc-code-intel-config.json

# macOS/Linux
echo '{
  "layers": [
    {"name": "embedded", "priority": 0, "source": {"type": "embedded"}, "enabled": true},
    {"name": "company", "priority": 25, "source": {"type": "git", "url": "https://github.com/yourcompany/bc-standards"}, "enabled": true, "auth": {"type": "token", "token_env_var": "GITHUB_TOKEN"}}
  ]
}' > ~/bc-code-intel-config.json
```

#### VS Code Multi-Team Setup

For organizations with multiple teams, your `mcp.json` stays the same, but your config file includes team layers:

```json
{
  "layers": [
    {"name": "embedded", "priority": 0, "source": {"type": "embedded"}, "enabled": true},
    {"name": "company", "priority": 25, "source": {"type": "git", "url": "https://github.com/yourcompany/bc-standards"}, "enabled": true, "auth": {"type": "token", "token_env_var": "GITHUB_TOKEN"}},
    {"name": "team", "priority": 50, "source": {"type": "git", "url": "https://github.com/yourcompany/team-bc-knowledge"}, "enabled": true, "auth": {"type": "token", "token_env_var": "GITHUB_TOKEN"}},
    {"name": "project", "priority": 100, "source": {"type": "local", "path": "./bc-code-intel-overrides"}, "enabled": true}
  ]
}
```

#### Configuration File Discovery

The MCP server looks for configuration files in this order:
1. `./bc-code-intel-config.json` (current directory)
2. `./bc-code-intel-config.yaml` (current directory)
3. **Windows**: `%USERPROFILE%\bc-code-intel-config.json` (user home)
4. **Windows**: `%USERPROFILE%\bc-code-intel-config.yaml` (user home)
5. **macOS/Linux**: `~/bc-code-intel-config.json` (user home)
6. **macOS/Linux**: `~/bc-code-intel-config.yaml` (user home)

This allows project-specific configs to override user-wide defaults.

### Simple Single-Server Deployment

For direct command-line usage:

```bash
# Install the MCP server
npm install -g bc-code-intelligence-mcp

# Create config file
echo '{
  "layers": [
    {"name": "embedded", "priority": 0, "source": {"type": "embedded"}, "enabled": true},
    {"name": "company", "priority": 25, "source": {"type": "git", "url": "https://github.com/yourcompany/bc-standards"}, "enabled": true}
  ]
}' > bc-code-intel-config.json

# Run the server
bc-code-intelligence-mcp
```

### Team Shared Configuration

Put the configuration in your project repository:

```bash
# In your BC project repository
mkdir .bc-code-intel
cat > .bc-code-intel/config.json << EOF
{
  "layers": [
    {"name": "embedded", "priority": 0, "source": {"type": "embedded"}, "enabled": true},
    {"name": "company", "priority": 25, "source": {"type": "git", "url": "https://github.com/yourcompany/bc-standards"}, "enabled": true},
    {"name": "team", "priority": 50, "source": {"type": "git", "url": "https://github.com/yourcompany/team-knowledge"}, "enabled": true},
    {"name": "project", "priority": 100, "source": {"type": "local", "path": "./bc-code-intel-overrides"}, "enabled": true}
  ]
}
EOF

# Each developer gets the same configuration
git add .bc-code-intel/config.json
git commit -m "Add BC Code Intelligence configuration"
```

## 📊 Basic Usage Analytics

The system provides simple usage information:

```bash
# Check layer status
bc-code-intel --status

# Show loaded content
bc-code-intel --list-content

# Debug layer resolution
bc-code-intel --debug-layers
```

## 💰 Cost-Benefit Reality Check

### Realistic Implementation Costs
- **Software**: Free (open source)
- **Setup time**: 2-4 hours for basic multi-team setup
- **Maintenance**: Minimal - just updating Git repositories
- **Training**: 30 minutes per developer

### Realistic Benefits  
- **Consistent practices**: Teams follow the same BC patterns
- **Knowledge sharing**: Easy to share team discoveries
- **Onboarding**: New developers see team-specific guidance
- **Customization**: Projects can override anything when needed

### ROI Expectation
- **Small teams (2-5 devs)**: Pays for itself in first month
- **Medium teams (6-15 devs)**: 3-5x productivity improvement on BC questions
- **Large teams (15+ devs)**: Significant standardization and knowledge leverage

## 📋 Setup Checklist

### Basic Multi-Team Setup
- [ ] Create company BC standards repository  
- [ ] Define team knowledge repository structure
- [ ] Set up GitHub token for private repositories
- [ ] Create configuration file with layer priorities
- [ ] Test layer resolution with sample content
- [ ] Train team leads on knowledge contribution

### Content Creation
- [ ] Migrate existing BC standards to markdown format
- [ ] Create team-specific specialist definitions (optional)
- [ ] Document local coding patterns and decisions
- [ ] Set up project override directory structure
- [ ] Create contribution guidelines for team knowledge

### Testing & Validation
- [ ] Verify all layers load correctly
- [ ] Test authentication for private repositories  
- [ ] Validate knowledge resolution priorities
- [ ] Confirm MCP tools work with custom content
- [ ] Test hot reload for local overrides

## 🔧 Troubleshooting

### Common Issues

#### Layer Not Loading
```bash
# Debug layer loading
bc-code-intel --debug-layers
bc-code-intel --test-layer company-standards
```

**Common causes:**
- Invalid Git URL or authentication
- Wrong branch name in configuration
- Network connectivity issues
- Invalid JSON/YAML in config file

#### Knowledge Not Found
```bash
# Check what content is loaded
bc-code-intel --list-content --layer project
bc-code-intel --search-topic "your-topic"
```

**Common causes:**
- Content not in expected markdown format
- Missing YAML frontmatter in topic files
- Incorrect directory structure in repository
- Layer priorities not configured correctly

#### Authentication Failed
```bash
# Test authentication
export GITHUB_TOKEN="your_token"
bc-code-intel --test-auth
```

**Common causes:**
- Expired or invalid GitHub token
- Token doesn't have repository access
- SSH key not configured properly
- Repository is private but no auth configured

## 🔗 Related Documentation

- **[Basic Configuration](Basic-Configuration)** - Getting started with configuration
- **[Knowledge Overrides](Knowledge-Overrides)** - Creating custom content
- **[Quick Start](Quick-Start)** - Basic setup guide

---

*This guide covers the **actual capabilities** of the BC Code Intelligence MCP Server. For complex enterprise needs beyond these capabilities, consider the system as a foundation that could be extended.*