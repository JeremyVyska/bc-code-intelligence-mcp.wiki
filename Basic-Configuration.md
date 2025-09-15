# Basic Configuration

Essential configuration guide for the BC Knowledge Base MCP Server. Learn how to set up the server for your specific needs, from simple individual use to complex multi-team environments.

## 🚀 Configuration Levels

### Level 0: Zero Configuration (Default)
**Perfect for getting started immediately**

```bash
npm install -g bc-knowledgebase-mcp
bc-mcp
```

**What you get:**
- ✅ Embedded BC knowledge base (pre-configured topics)
- ✅ Automatic project override detection
- ✅ Basic methodology framework
- ✅ Latest BC version context (auto-detected)

### Level 1: Environment Variables  
**Great for consistent team environments**

```bash
# Set BC version context
export BC_VERSION="23.1"

# Point to company knowledge repository
export BCBP_KNOWLEDGE_URL="https://github.com/company/bc-knowledge"

# Enable debug mode
export BCBP_DEBUG=true

# Start server
bc-mcp
```

### Level 2: Configuration File
**Recommended for structured setups**

Create `.bcbp-config.json` in your project root:

```json
{
  "version_context": {
    "current_version": "23.1",
    "enforce_compatibility": true,
    "show_deprecation_warnings": true
  },
  "layers": [
    {
      "name": "embedded",
      "priority": 0,
      "source": { "type": "embedded" },
      "enabled": true
    },
    {
      "name": "project",
      "priority": 100,
      "source": { 
        "type": "local", 
        "location": "./bcbp-overrides" 
      },
      "enabled": true
    }
  ],
  "cache": {
    "strategy": "moderate",
    "ttl": "24h"
  }
}
```

### Level 3: Advanced Multi-Layer
**For enterprise and complex team setups**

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
      "source": { "type": "embedded" },
      "cache_duration": "7d"
    },
    {
      "name": "company",
      "priority": 20,
      "source": { 
        "type": "git",
        "location": "https://github.com/company/bc-knowledge",
        "branch": "main"
      },
      "auth": {
        "type": "token",
        "env_var": "GITHUB_TOKEN"
      },
      "cache_duration": "4h"
    },
    {
      "name": "team",
      "priority": 30,
      "source": { 
        "type": "local",
        "location": "/shared/team-bc-patterns" 
      },
      "patterns": ["performance/*", "testing/*"]
    },
    {
      "name": "project",
      "priority": 100,
      "source": { 
        "type": "local",
        "location": "./bcbp-overrides" 
      }
    }
  ],
  "merge_strategy": "smart",
  "cache": {
    "strategy": "aggressive",
    "max_size_mb": 500,
    "warm_on_start": true
  },
  "security": {
    "allow_remote": true,
    "require_https": true,
    "trusted_domains": ["github.com", "company.com"]
  }
}
```

## ⚙️ Configuration Options Reference

### Version Context Configuration

```json
{
  "version_context": {
    "current_version": "23.1",           // Your BC version
    "enforce_compatibility": true,       // Filter incompatible content
    "show_deprecation_warnings": true,   // Warn about deprecated patterns
    "include_preview_features": false,   // Include experimental features
    "minimum_version": "20.0",          // Project minimum BC version
    "maximum_version": "24.0"           // Project maximum BC version
  }
}
```

### Layer Configuration

```json
{
  "layers": [
    {
      "name": "layer-name",              // Unique identifier
      "priority": 50,                    // 0-100, higher wins conflicts
      "enabled": true,                   // Can be toggled on/off
      "source": {
        "type": "embedded|local|git|http|npm",
        "location": "path/url/package",
        "branch": "main",               // For git sources
        "subpath": "knowledge/",        // Path within source
        "auth": { /* auth config */ }   // Authentication if needed
      },
      "patterns": ["domain/*"],          // Optional: limit to patterns
      "version_filter": "20+",          // Optional: BC version filter
      "cache_duration": "24h",          // Cache timeout
      "cache_strategy": "moderate"      // Cache aggressiveness
    }
  ]
}
```

### Cache Configuration

```json
{
  "cache": {
    "strategy": "aggressive|moderate|minimal",
    "ttl": "24h",                      // Default time-to-live
    "max_size_mb": 100,               // Memory limit
    "warm_on_start": true,            // Pre-load on startup
    "compression": true,               // Compress cached content
    "directory": "~/.bcbp/cache"      // Cache storage location
  }
}
```

### Security Configuration

```json
{
  "security": {
    "allow_remote": true,              // Allow remote layer sources
    "require_https": true,             // Require HTTPS for remote
    "trusted_domains": [               // Allowed domain list
      "github.com",
      "company.com"
    ],
    "scan_external": true,             // Scan external content
    "max_layer_size": "50MB"          // Limit layer size
  }
}
```

## 🗂️ Directory Structure Patterns

### Individual Developer Setup
```
my-bc-project/
├── .bcbp-config.json             # Basic configuration
├── bcbp-overrides/               # Project-specific overrides
│   ├── domains/
│   │   └── performance/
│   │       └── my-sift-patterns.md
│   └── specialists/
│       └── my-code-reviewer.md
└── src/                          # Your BC source code
```

### Team Setup
```
team-project/
├── .bcbp-config.json             # Team configuration
├── bcbp-overrides/               # Project overrides
├── .bcbp/                        # Team shared knowledge
│   ├── domains/
│   ├── specialists/
│   └── methodologies/
├── docs/
│   └── knowledge-management.md   # Team knowledge guidelines
└── src/
```

### Enterprise Setup
```
enterprise-bc-solution/
├── .bcbp-config.json             # Multi-layer configuration
├── bcbp-overrides/               # Solution-specific
├── shared/
│   └── bc-knowledge/             # Division knowledge
├── corporate/
│   └── bc-standards/             # Company-wide standards
└── projects/
    ├── project-a/
    └── project-b/
```

## 🔧 Configuration Discovery Order

The MCP server searches for configuration in this priority order:

1. **Command Line Arguments** (highest)
   ```bash
   bc-mcp --config /path/to/config.json --version 23.1
   ```

2. **Environment Variables**
   ```bash
   export BCBP_CONFIG_PATH="/path/to/config.json"
   export BC_VERSION="23.1"
   export BCBP_KNOWLEDGE_URL="https://github.com/company/knowledge"
   ```

3. **Project Configuration Files**
   ```
   ./.bcbp-config.json      # JSON format
   ./.bcbp-config.yaml      # YAML format  
   ./bcbp.config.js         # JavaScript format
   ./bcbp-overrides/config.yaml
   ```

4. **User Configuration**
   ```
   ~/.bcbp/config.json      # User home directory
   ~/.config/bcbp/config.json
   ```

5. **System Configuration**
   ```
   /etc/bcbp/config.json    # Linux/Mac system-wide
   %ProgramData%\bcbp\config.json  # Windows system-wide
   ```

6. **Embedded Defaults** (lowest)

## 🎛️ Runtime Configuration

### Environment Variable Reference

```bash
# Core Settings
BC_VERSION="23.1"                    # BC version context
BCBP_CONFIG_PATH="/path/to/config"   # Configuration file location
BCBP_DEBUG=true                      # Enable debug logging

# Knowledge Sources
BCBP_KNOWLEDGE_URL="https://..."     # Remote knowledge repository
BCBP_EMBEDDED_DISABLED=false        # Disable embedded knowledge
BCBP_PROJECT_OVERRIDES=true         # Enable project overrides

# Cache Settings
BCBP_CACHE_DIR="~/.bcbp/cache"      # Cache directory
BCBP_CACHE_TTL="24h"                # Cache time-to-live
BCBP_CACHE_DISABLED=false           # Disable all caching

# Network Settings
BCBP_HTTP_TIMEOUT="30s"             # HTTP request timeout
BCBP_MAX_CONCURRENT_LOADS=5         # Parallel layer loading limit

# Security Settings
GITHUB_TOKEN="ghp_xxx"              # GitHub authentication
BCBP_ALLOW_INSECURE=false          # Allow HTTP (not HTTPS)
```

### Command Line Options

```bash
# Basic usage
bc-mcp                              # Use default configuration
bc-mcp --port 3000                  # Specify port
bc-mcp --config config.json         # Use specific config file

# Knowledge options
bc-mcp --version 23.1               # Set BC version
bc-mcp --no-embedded                # Disable embedded knowledge
bc-mcp --knowledge-url https://...  # Remote knowledge source

# Cache options
bc-mcp --no-cache                   # Disable caching
bc-mcp --clear-cache                # Clear cache before start
bc-mcp --warm-cache                 # Pre-load cache on startup

# Debug options
bc-mcp --debug                      # Enable debug logging
bc-mcp --trace-layers               # Trace layer resolution
bc-mcp --validate-config            # Validate configuration only

# Health and testing
bc-mcp --health-check               # Run health check
bc-mcp --test-layers                # Test all layer sources
bc-mcp --benchmark                  # Performance benchmark
```

## 📋 Configuration Validation

### Validate Configuration
```bash
# Validate configuration file
bc-mcp --validate-config

# Test layer accessibility
bc-mcp --test-layers

# Show resolved configuration
bc-mcp --show-config
```

### Configuration Health Check
```bash
bc-mcp --health-check
```

Expected output:
```
🔍 BC Knowledge Base MCP Server Configuration Health Check

✅ Configuration file: .bcbp-config.json (valid)
✅ BC version context: 23.1 (compatible)
✅ Embedded layer: Available (87 topics)
✅ Company layer: Accessible (45 additional topics)
✅ Project layer: Found (3 overrides)
✅ Cache: Initialized (250MB available)
✅ Authentication: GitHub token valid
✅ Network: All remote sources accessible

📊 Layer Resolution Summary:
  - Total topics: 135
  - Overrides: 3
  - Version filtered: 8 deprecated topics hidden
  - Cache hit rate: 94%

🎉 Configuration is healthy and optimal!
```

## 🚨 Common Configuration Issues

### Issue: Layers Not Loading
**Symptoms**: Missing knowledge, unexpected fallbacks to embedded

**Solutions**:
```bash
# Check layer accessibility
bc-mcp --test-layers

# Debug layer loading
DEBUG=bcbp:layers bc-mcp

# Validate layer sources
bc-mcp --validate-config
```

### Issue: Authentication Failures
**Symptoms**: Git layer loading fails, 401/403 errors

**Solutions**:
```bash
# Check GitHub token
echo $GITHUB_TOKEN

# Test token validity
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user

# Use SSH instead of HTTPS
{
  "source": {
    "type": "git",
    "location": "git@github.com:company/knowledge.git"
  }
}
```

### Issue: Cache Problems
**Symptoms**: Slow performance, outdated content

**Solutions**:
```bash
# Clear cache
bc-mcp --clear-cache

# Disable cache temporarily
bc-mcp --no-cache

# Check cache size
du -sh ~/.bcbp/cache
```

### Issue: Version Compatibility
**Symptoms**: No topics found, version warnings

**Solutions**:
```json
{
  "version_context": {
    "current_version": "23.1",
    "enforce_compatibility": false,  // Temporarily disable
    "show_deprecation_warnings": true
  }
}
```

## 🔗 Configuration Examples by Use Case

### Solo Developer
```json
{
  "version_context": { "current_version": "23.1" },
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "project", "priority": 100, "source": { "type": "local", "location": "./overrides" }}
  ]
}
```

### Small Team (2-5 developers)
```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "team", "priority": 30, "source": { "type": "git", "location": "https://github.com/team/bc-knowledge" }},
    { "name": "project", "priority": 100, "source": { "type": "local", "location": "./overrides" }}
  ]
}
```

### Enterprise Department
```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "corporate", "priority": 10, "source": { "type": "git", "location": "https://corp.com/bc-standards" }},
    { "name": "division", "priority": 20, "source": { "type": "git", "location": "https://corp.com/division-bc" }},
    { "name": "team", "priority": 30, "source": { "type": "local", "location": "/shared/team-knowledge" }},
    { "name": "project", "priority": 100, "source": { "type": "local", "location": "./overrides" }}
  ]
}
```

### ISV/Consultant
```json
{
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "professional", "priority": 10, "source": { "type": "local", "location": "~/bc-patterns" }},
    { "name": "client", "priority": 20, "source": { "type": "git", "location": "${CLIENT_KNOWLEDGE_REPO}" }},
    { "name": "project", "priority": 100, "source": { "type": "local", "location": "./client-overrides" }}
  ]
}
```

## ⏭️ Next Steps

After basic configuration:

1. **[Layer System Overview](Layer-System-Overview)** - Understand the layer architecture
2. **[Knowledge Overrides](Knowledge-Overrides)** - Create custom content
3. **[Specialists System](Specialists-System)** - Configure AI personas
4. **[Enterprise Configuration](Enterprise-Configuration)** - Advanced multi-team setups

## 🔗 Related Documentation

- **[Installation Guide](Installation-Guide)** - Getting the server installed
- **[Quick Start](Quick-Start)** - First steps with the server
- **[Configuration Layers](Configuration-Layers)** - Advanced layer configuration
- **[Troubleshooting](Troubleshooting)** - Solving configuration issues

---

*Configuration complete? Continue to [Knowledge Overrides](Knowledge-Overrides) to learn how to customize the knowledge base for your specific needs.*