# Layer System Overview

The BC Code Intelligence MCP Server uses a **simple layered architecture** that enables zero-configuration usage while supporting customization at team, company, and project levels.

## 🎯 What Are Knowledge Layers?

Knowledge layers are **progressive override systems** that allow you to:

- ✅ **Start immediately** with embedded defaults
- ✅ **Add company standards** without losing embedded knowledge  
- ✅ **Customize for teams** with specialized patterns
- ✅ **Override per project** with specific requirements
- ✅ **Maintain compatibility** across BC versions

## 🏗️ Layer Hierarchy

Layers are resolved from **highest to lowest priority**, with higher layers overriding lower ones:

```
┌─────────────────────────────────────────┐
│  Project-Local Overrides (Priority 100) │ ← 🥇 Highest Priority (Always Wins)
│  (./bc-code-intel-overrides/)           │
├─────────────────────────────────────────┤
│  Team Standards (Priority 50)          │ ← � Team-specific practices
│  (Team Git repository)                 │
├─────────────────────────────────────────┤
│  Company Standards (Priority 25)       │ ← 🥉 Corporate standards
│  (Company Git repository)              │
├─────────────────────────────────────────┤
│  Embedded BC Knowledge (Priority 0)    │ ← 🛡️ Fallback (Default)
│  (Ships with MCP server package)       │
└─────────────────────────────────────────┘
```

## 🚀 Getting Started

> 🆕 **v1.5.3 Configuration Enhancement**
> 
> You can now use BOTH user-level (`~/.bc-code-intel/config.json`) and project-level (`bc-code-intel-config.json`) configuration files. They merge intelligently with project configs taking priority over user configs at the same priority level.
> 
> For help with your specific configuration scenario, ask the **Chris Config specialist**.

### Zero Configuration (Instant Start)
**Perfect for individual developers**

```bash
npm install -g bc-code-intelligence-mcp
bc-code-intelligence-mcp
```

Uses embedded knowledge only - just works out of the box.

### Basic Team Setup
**Add a company knowledge repository**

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
      "name": "company",
      "priority": 25,
      "source": { 
        "type": "git", 
        "url": "https://github.com/company/bc-knowledge" 
      },
      "enabled": true,
      "auth": {
        "type": "token",
        "token_env_var": "GITHUB_TOKEN"
      }
    },
    {
      "name": "project",
      "priority": 100,
      "source": { 
        "type": "local", 
        "path": "./bc-code-intel-overrides" 
      },
      "enabled": true
    }
  ]
}
```

### Multi-Team Organization
**For organizations with multiple teams**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0, "source": { "type": "embedded" }, "enabled": true },
    { 
      "name": "company", 
      "priority": 25, 
      "source": { "type": "git", "url": "https://github.com/company/bc-standards" },
      "enabled": true,
      "auth": { "type": "token", "token_env_var": "GITHUB_TOKEN" }
    },
    { 
      "name": "team", 
      "priority": 50, 
      "source": { "type": "git", "url": "https://github.com/company/team-patterns" },
      "enabled": true,
      "auth": { "type": "token", "token_env_var": "GITHUB_TOKEN" }
    },
    { 
      "name": "project", 
      "priority": 100, 
      "source": { "type": "local", "path": "./bc-code-intel-overrides" },
      "enabled": true
    }
  ]
}
```

## 🔍 How Layer Resolution Works

### Resolution Process

1. **Query arrives**: `search_topics("performance optimization")`
2. **Check highest priority layers first**: Project → Team → Company → Embedded
3. **Apply overrides**: If project has override, use it; otherwise continue down
4. **Return result**: Final content with source layer information

### Example Resolution

```typescript
// Query: "performance/caching-strategies"

// Project Layer (Priority 100): 
//   ❌ No override found in ./bc-code-intel-overrides/

// Team Layer (Priority 50):
//   ✅ Found: "domains/performance/team-caching.md"
//   📋 Team-specific caching approach for our architecture

// Result: Team override returned
//   Source: "team"
//   Content: "For our specific architecture, use appropriate caching..."
```

## 📂 Layer Source Types

### Embedded Layer
**Built into the MCP server package**

```json
{
  "name": "embedded",
  "priority": 0,
  "source": { "type": "embedded" },
  "enabled": true
}
```
- 87+ BC topics across 24 domains
- 14 specialist definitions
- Always available as fallback

### Local Directory Layer
**Files on your local filesystem**

```json
{
  "name": "project",
  "priority": 100,
  "source": { 
    "type": "local", 
    "path": "./bc-code-intel-overrides" 
  },
  "enabled": true
}
```

Directory structure:
```
bc-code-intel-overrides/
├── domains/
│   ├── performance/
│   │   └── our-caching-strategy.md
│   └── security/
│       └── company-auth.md
├── specialists/
│   └── company-reviewer.md
└── methodologies/
    └── our-validation.md
```

### Git Repository Layer
**Remote git repositories**

```json
{
  "name": "company",
  "priority": 25,
  "source": { 
    "type": "git",
    "url": "https://github.com/company/bc-knowledge",
    "branch": "main"
  },
  "enabled": true,
  "auth": {
    "type": "token",
    "token_env_var": "GITHUB_TOKEN"
  }
}
```

## ⚙️ Layer Configuration Options

### Authentication Options

#### GitHub Token Authentication
```bash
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

### Cache Configuration
**Control how layers are cached**

```json
{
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

### Layer Priority Rules
- **Higher numbers override lower numbers**
- **Project layers typically use priority 100+**
- **Team layers typically use priority 40-60**
- **Company layers typically use priority 10-30**
- **Embedded layer always uses priority 0**

## 🔄 How Content Override Works

### Simple Override (Default)
**Higher layer completely replaces lower layer content**

```yaml
# Team layer: domains/performance/team-caching.md
---
title: "Team Caching Strategy"
domain: "performance"
---
# Our Team's Caching Approach
We use appropriate caching strategies for our specific architecture needs.
```

### Content Structure
**All layers use the same markdown format**

```yaml
# Any layer: domains/api-design/rest-patterns.md
---
title: "REST API Patterns"
domain: "api-design"
bc_versions: "18+"
tags: ["api", "rest", "company-specific"]
---
# Company REST Standards
[Content here...]
```

## 🎯 Real-World Examples

### Small Team Setup
**Simple company + project overrides**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0, "source": { "type": "embedded" }, "enabled": true },
    { 
      "name": "company", 
      "priority": 25, 
      "source": { "type": "git", "url": "https://github.com/company/bc-standards" },
      "enabled": true,
      "auth": { "type": "token", "token_env_var": "GITHUB_TOKEN" }
    },
    { 
      "name": "project", 
      "priority": 100, 
      "source": { "type": "local", "path": "./bc-code-intel-overrides" },
      "enabled": true
    }
  ]
}
```

### Multi-Team Organization
**Company → Team → Project hierarchy**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0, "source": { "type": "embedded" }, "enabled": true },
    { 
      "name": "company-standards", 
      "priority": 20,
      "source": { "type": "git", "url": "https://github.com/company/bc-enterprise-standards" },
      "enabled": true,
      "auth": { "type": "token", "token_env_var": "GITHUB_TOKEN" }
    },
    { 
      "name": "team-patterns", 
      "priority": 50,
      "source": { "type": "git", "url": "https://github.com/company/manufacturing-team-bc" },
      "enabled": true,
      "auth": { "type": "token", "token_env_var": "GITHUB_TOKEN" }
    },
    { 
      "name": "project-customizations", 
      "priority": 100,
      "source": { "type": "local", "path": "./bc-code-intel-overrides" },
      "enabled": true
    }
  ]
}
```

## 🔍 Layer Inspection and Debugging

### Check Layer Status
```bash
# Check current configuration and layer status
bc-code-intel --status

# Debug layer loading
bc-code-intel --debug-layers

# Test specific layer
bc-code-intel --test-layer company-standards
```

### View Layer Content
```bash
# List all loaded content
bc-code-intel --list-content

# Show content from specific layer  
bc-code-intel --list-content --layer team

# Search for specific topic
bc-code-intel --search-topic "caching strategies"
```

## 🛡️ Best Practices

### Security Considerations
- **Validate sources**: Only load from trusted repositories
- **Use authentication**: Secure access to private knowledge
- **Limit permissions**: Use read-only tokens when possible

### Configuration Best Practices
- **Start simple**: Begin with embedded + project layers
- **Add gradually**: Add organizational layers as needed
- **Document overrides**: Clearly explain why overrides exist
- **Version control**: Keep layer configurations in git
- **Test changes**: Validate layer configurations before sharing

### Anti-Patterns to Avoid
- ❌ **Too many layers**: More than 4-5 layers becomes complex
- ❌ **Conflicting priorities**: Multiple layers with same priority
- ❌ **No fallback**: Always ensure embedded layer is available
- ❌ **Complex authentication**: Keep auth simple and documented

## 🔗 Related Documentation

- **[Enterprise Configuration](Enterprise-Configuration)** - Detailed layer configuration guide
- **[Override System](Override-System)** - How to create effective overrides
- **[Knowledge Overrides](Knowledge-Overrides)** - Content creation guide
- **[Troubleshooting](Troubleshooting)** - Common layer issues

---

*Understanding layers is key to maximizing the MCP server's flexibility. Continue to [Enterprise Configuration](Enterprise-Configuration) for detailed setup instructions.*