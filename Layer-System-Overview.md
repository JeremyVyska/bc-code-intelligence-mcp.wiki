# Layer System Overview

The BC Knowledge Base MCP Server uses a sophisticated **layered architecture** that enables zero-configuration usage while supporting complete customization at personal, team, company, and project levels.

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
│  Layer 5: Project-Local Overrides      │ ← 🥇 Highest Priority (Always Wins)
│  (./bcbp-overrides/ in project root)   │
├─────────────────────────────────────────┤
│  Layer 4: Personal Customizations      │ ← 🥈 Your personal BC patterns
│  (User's fork or local modifications)  │
├─────────────────────────────────────────┤
│  Layer 3: Team/Department Standards    │ ← 🥉 Team-specific practices
│  (Team repository or shared drive)     │
├─────────────────────────────────────────┤
│  Layer 2: Company/Organization Rules   │ ← 🏢 Corporate standards
│  (Corporate knowledge repository)      │
├─────────────────────────────────────────┤
│  Layer 1: Industry/Partner Patterns    │ ← 🏭 ISV or partner knowledge
│  (ISV or partner knowledge bases)      │
├─────────────────────────────────────────┤
│  Layer 0: Embedded BC Knowledge Base   │ ← 🛡️ Fallback (Default)
│  (Ships with MCP server package)       │
└─────────────────────────────────────────┘
```

## 🚀 Progressive Complexity

### Level 1: Zero Configuration 
**Perfect for individual developers and getting started**

```bash
npm install bc-knowledgebase-mcp
```

Uses embedded knowledge + automatic project override detection.

### Level 2: Environment Variable
**Great for consistent team environments**

```bash
export BCBP_KNOWLEDGE_URL="https://github.com/company/bc-knowledge"
```

### Level 3: Configuration File
**Ideal for structured team setups**

```json
{
  "layers": [
    {
      "name": "embedded",
      "priority": 0,
      "source": { "type": "embedded" }
    },
    {
      "name": "company",
      "priority": 20,
      "source": { 
        "type": "git", 
        "location": "https://github.com/company/bc-knowledge" 
      }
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

### Level 4: Advanced Enterprise
**For complex multi-team organizations**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "industry", "priority": 10, "patterns": ["compliance/*"] },
    { "name": "company", "priority": 20 },
    { "name": "division", "priority": 25 },
    { "name": "team", "priority": 30, "patterns": ["performance/*"] },
    { "name": "personal", "priority": 40 },
    { "name": "project", "priority": 100 }
  ],
  "merge_strategy": "smart",
  "cache_policy": "aggressive"
}
```

## 🔍 How Layer Resolution Works

### Resolution Process

1. **Query arrives**: `get_topic_content("performance/sift-optimization")`
2. **Check highest priority layers first**: Project → Team → Company → Embedded
3. **Apply overrides**: If project has override, use it; otherwise continue down
4. **Merge content**: Combine or replace based on merge strategy
5. **Return result**: Final content with source layer information

### Example Resolution

```typescript
// Query: "performance/sift-optimization"

// Project Layer (Priority 100): 
//   ❌ No override found

// Team Layer (Priority 30):
//   ✅ Found: "performance/sift-disabled.md"
//   📋 Override rule: Replace embedded SIFT content
//   ⚠️  Company policy: SIFT disabled for this team

// Result: Team override returned
//   Source: "team-layer"
//   Content: "SIFT is disabled per company policy..."
```

## 📂 Layer Source Types

### Embedded Layer
**Built into the MCP server package**

```json
{
  "name": "embedded",
  "priority": 0,
  "source": { "type": "embedded" },
  "description": "Default BC knowledge base (87+ topics)"
}
```

### Local Directory Layer
**Files on your local filesystem**

```json
{
  "name": "project",
  "priority": 100,
  "source": { 
    "type": "local", 
    "location": "./bcbp-overrides" 
  }
}
```

Directory structure:
```
bcbp-overrides/
├── domains/
│   ├── performance/
│   │   └── our-sift-rules.md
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
  "priority": 20,
  "source": { 
    "type": "git",
    "location": "https://github.com/company/bc-knowledge",
    "branch": "main",
    "subpath": "knowledge-base/"
  },
  "auth": {
    "type": "token",
    "env_var": "GITHUB_TOKEN"
  }
}
```

### HTTP Endpoint Layer
**Web-hosted knowledge**

```json
{
  "name": "industry",
  "priority": 10,
  "source": { 
    "type": "http",
    "location": "https://api.company.com/bc-knowledge/",
    "headers": {
      "Authorization": "Bearer ${API_TOKEN}"
    }
  }
}
```

### NPM Package Layer
**Published npm packages**

```json
{
  "name": "isv-patterns",
  "priority": 15,
  "source": { 
    "type": "npm",
    "location": "@isv-company/bc-patterns",
    "version": "^2.1.0"
  }
}
```

## ⚙️ Layer Configuration Options

### Pattern Filtering
**Apply layers only to specific domains or patterns**

```json
{
  "name": "security-team",
  "priority": 30,
  "patterns": [
    "security/*",
    "authentication/*", 
    "authorization/*"
  ],
  "source": { "type": "git", "location": "..." }
}
```

### Version Compatibility
**Layer-specific BC version requirements**

```json
{
  "name": "legacy-patterns",
  "priority": 10,
  "version_filter": "14..19",
  "source": { "type": "git", "location": "..." }
}
```

### Cache Configuration
**Layer-specific caching behavior**

```json
{
  "name": "remote-knowledge",
  "priority": 20,
  "cache_duration": "24h",
  "cache_strategy": "aggressive",
  "source": { "type": "git", "location": "..." }
}
```

### Conditional Loading
**Load layers based on conditions**

```json
{
  "name": "dev-patterns",
  "priority": 25,
  "conditions": {
    "environment": "development",
    "bc_version": "23+",
    "features": ["preview"]
  },
  "source": { "type": "local", "location": "./dev-overrides" }
}
```

## 🔄 Merge Strategies

### Replace Strategy (Default)
**Higher layer completely replaces lower layer**

```yaml
# Team layer: performance/sift-disabled.md
---
merge_strategy: "replace"
---
# SIFT Disabled - Team Policy
SIFT is completely disabled for this team.
```

### Overlay Strategy  
**Merge specific sections while keeping others**

```yaml
# Company layer: performance/sift-enhanced.md
---
merge_strategy: "overlay"
sections_to_override: ["best-practices", "anti-patterns"]
---
# Company SIFT Enhancement
## Best Practices (Company-Specific)
[Override this section]

## Anti-Patterns (Company-Specific)  
[Override this section]

[Other sections from embedded layer preserved]
```

### Smart Strategy
**Intelligent merging based on content type**

```yaml
# Project layer: api-design/enhanced-security.md
---
merge_strategy: "smart"
---
# Enhanced Security Requirements

## Additional Requirements (Merged)
- Multi-factor authentication required
- Rate limiting mandatory

[Existing requirements from lower layers preserved and merged]
```

## 🎯 Real-World Layer Examples

### ISV Scenario
**Software vendor with customer deployments**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { 
      "name": "isv-product", 
      "priority": 10,
      "source": { "type": "npm", "location": "@isv/bc-patterns" }
    },
    { 
      "name": "customer-specific", 
      "priority": 20,
      "source": { "type": "git", "location": "${CUSTOMER_REPO}" }
    },
    { 
      "name": "deployment", 
      "priority": 100,
      "source": { "type": "local", "location": "./deployment-overrides" }
    }
  ]
}
```

### Enterprise Multi-Team
**Large organization with multiple BC teams**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "enterprise-standards", "priority": 10 },
    { "name": "division-patterns", "priority": 20 },
    { "name": "team-specializations", "priority": 30 },
    { "name": "personal-preferences", "priority": 40 },
    { "name": "project-requirements", "priority": 100 }
  ]
}
```

### Consultant Setup
**BC consultant working with multiple clients**

```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { 
      "name": "personal-library", 
      "priority": 10,
      "source": { "type": "local", "location": "~/bc-patterns" }
    },
    { 
      "name": "client-standards", 
      "priority": 20,
      "source": { "type": "git", "location": "${CLIENT_KNOWLEDGE_REPO}" }
    },
    { 
      "name": "project-specific", 
      "priority": 100,
      "source": { "type": "local", "location": "./project-overrides" }
    }
  ]
}
```

## 🔍 Layer Inspection and Debugging

### View Active Layers
```bash
# Show current layer configuration
bc-mcp --show-layers

# Show layer resolution for specific topic
bc-mcp --trace-resolution "performance/sift-optimization"
```

### Debug Layer Loading
```bash
# Debug layer loading issues
DEBUG=bcbp:layers bc-mcp

# Validate layer configuration
bc-mcp --validate-layers
```

### Layer Health Check
```bash
# Check all layers are accessible
bc-mcp --health-check-layers

# Test layer resolution performance
bc-mcp --benchmark-layers
```

## 🛡️ Layer Security and Best Practices

### Security Considerations
- **Validate sources**: Only load from trusted repositories
- **Use authentication**: Secure access to private knowledge
- **Scan content**: Check for malicious or inappropriate content
- **Limit permissions**: Restrict what layers can override

### Best Practices
- **Start simple**: Begin with embedded + project layers
- **Layer gradually**: Add organizational layers as needed
- **Document overrides**: Clearly explain why overrides exist
- **Version control**: Keep layer configurations in git
- **Test changes**: Validate layer configurations before deployment

### Anti-Patterns to Avoid
- ❌ **Too many layers**: More than 5-6 layers becomes complex
- ❌ **Circular dependencies**: Layer A depends on Layer B depends on Layer A
- ❌ **Conflicting priorities**: Multiple layers with same priority
- ❌ **Overly specific patterns**: Create maintainability issues
- ❌ **No fallback**: Always ensure embedded layer is available

## 🔗 Related Documentation

- **[Configuration Layers](Configuration-Layers)** - Detailed configuration guide
- **[Override System](Override-System)** - How to create effective overrides
- **[Knowledge Overrides](Knowledge-Overrides)** - Content creation guide
- **[Enterprise Configuration](Enterprise-Configuration)** - Multi-team setups
- **[Troubleshooting](Troubleshooting)** - Common layer issues

---

*Understanding layers is key to maximizing the MCP server's flexibility. Continue to [Configuration Layers](Configuration-Layers) for detailed setup instructions.*