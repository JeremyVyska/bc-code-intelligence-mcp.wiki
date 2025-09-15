# Configuration Layers

Advanced configuration guide for setting up and managing multiple knowledge layers in the BC Knowledge Base MCP Server. Master the layer system to create flexible, scalable knowledge management for your organization.

## 🎯 Layer Configuration Concepts

### Layer Priority System
Layers use **numeric priorities** where higher numbers win conflicts:

```
Priority 100: Project Layer    (Always wins)
Priority 30:  Team Layer       (Overrides company and embedded)
Priority 20:  Company Layer    (Overrides embedded)
Priority 0:   Embedded Layer   (Fallback baseline)
```

### Layer Types by Source

#### Embedded Layer (Built-in)
```json
{
  "name": "embedded",
  "priority": 0,
  "source": { "type": "embedded" },
  "description": "Built-in BC knowledge base",
  "cache_strategy": "permanent"
}
```
- Always available as fallback
- 87+ topics across 24+ domains
- No authentication required
- Automatically updated with server versions

#### Local Directory Layer
```json
{
  "name": "project",
  "priority": 100,
  "source": { 
    "type": "local", 
    "location": "./bcbp-overrides" 
  },
  "watch_changes": true,
  "hot_reload": true
}
```
- Immediate file system updates
- Perfect for project-specific overrides
- No network dependencies
- Supports real-time editing

#### Git Repository Layer
```json
{
  "name": "company",
  "priority": 20,
  "source": { 
    "type": "git",
    "location": "https://github.com/company/bc-knowledge",
    "branch": "main",
    "subpath": "knowledge-base/",
    "fetch_strategy": "periodic"
  },
  "auth": {
    "type": "token",
    "env_var": "GITHUB_TOKEN"
  },
  "cache_duration": "4h",
  "auto_update": true
}
```
- Version-controlled knowledge
- Team collaboration enabled
- Automatic updates available
- Branch-based environments

#### HTTP/API Layer
```json
{
  "name": "corporate",
  "priority": 15,
  "source": { 
    "type": "http",
    "location": "https://api.company.com/bc-knowledge/",
    "headers": {
      "Authorization": "Bearer ${CORP_API_TOKEN}",
      "Content-Type": "application/json"
    },
    "timeout": "30s"
  },
  "cache_duration": "1h",
  "fallback_on_error": true
}
```
- Dynamic knowledge delivery
- API-driven content management
- Real-time updates possible
- Enterprise integration ready

#### NPM Package Layer
```json
{
  "name": "isv-patterns",
  "priority": 10,
  "source": { 
    "type": "npm",
    "location": "@isv-company/bc-patterns",
    "version": "^2.1.0",
    "registry": "https://npm.company.com"
  },
  "auto_upgrade": "minor",
  "cache_duration": "7d"
}
```
- Versioned knowledge packages
- Dependency management
- Semantic versioning support
- Private registry support

## ⚙️ Advanced Layer Configuration

### Conditional Layer Loading
```json
{
  "name": "development-patterns",
  "priority": 25,
  "source": { "type": "git", "location": "..." },
  "conditions": {
    "environment": ["development", "staging"],
    "bc_version": "23+",
    "features": ["preview", "experimental"]
  },
  "enabled": true
}
```

### Pattern-Based Filtering
```json
{
  "name": "security-team",
  "priority": 30,
  "source": { "type": "git", "location": "..." },
  "patterns": [
    "security/*",           // All security domain content
    "authentication/*",     // Authentication patterns
    "authorization/*",      // Authorization patterns
    "*/security-*"         // Security-related topics in any domain
  ],
  "exclude_patterns": [
    "security/deprecated/*" // Exclude deprecated security patterns
  ]
}
```

### Version-Aware Layer Filtering
```json
{
  "name": "legacy-support",
  "priority": 5,
  "source": { "type": "git", "location": "..." },
  "version_filter": "14..19",        // Only for BC 14-19
  "deprecation_warnings": true,
  "migration_suggestions": true
}
```

### Time-Based Layer Activation
```json
{
  "name": "maintenance-mode",
  "priority": 50,
  "source": { "type": "local", "location": "./maintenance-overrides" },
  "schedule": {
    "active_hours": "02:00-06:00",   // UTC maintenance window
    "timezone": "UTC",
    "days": ["sunday"]               // Weekly maintenance
  }
}
```

## 🔄 Layer Merge Strategies

### Replace Strategy (Default)
```json
{
  "merge_strategy": "replace",
  "description": "Higher layer completely replaces lower layer content"
}
```

**Use cases:**
- Complete policy overrides
- Replacement of deprecated patterns
- Company-specific alternatives

**Example:**
```yaml
# Company layer completely replaces embedded SIFT guidance
---
title: "SIFT Technology - Company Policy"
merge_strategy: "replace"
---
# SIFT Disabled
SIFT is completely disabled in our environment.
Use manual aggregation instead.
```

### Overlay Strategy
```json
{
  "merge_strategy": "overlay",
  "overlay_rules": {
    "preserve_sections": ["overview", "examples"],
    "replace_sections": ["best-practices", "company-requirements"],
    "merge_sections": ["related-topics"]
  }
}
```

**Use cases:**
- Enhancing existing content
- Adding company-specific sections
- Preserving core knowledge while customizing practices

**Example:**
```yaml
# Team layer overlays additional requirements
---
title: "API Design with Team Standards"
merge_strategy: "overlay"
sections_to_override: ["authentication", "error-handling"]
---
## Authentication (Team Override)
- OAuth 2.0 with PKCE required
- JWT tokens must expire in 15 minutes

[Other sections preserved from lower layers]
```

### Smart Strategy
```json
{
  "merge_strategy": "smart",
  "smart_rules": {
    "lists": "merge",              // Combine list items
    "code_blocks": "replace",      // Replace code completely
    "warnings": "accumulate",      // Stack warnings
    "examples": "supplement"       // Add to existing examples
  }
}
```

**Use cases:**
- Intelligent content combination
- Adding examples without losing existing ones
- Accumulating warnings and notes

### Append Strategy
```json
{
  "merge_strategy": "append",
  "append_rules": {
    "sections": ["company-notes", "team-addendum"],
    "separator": "\n---\n## Additional Information\n"
  }
}
```

**Use cases:**
- Adding supplementary information
- Company disclaimers
- Additional examples or notes

## 🏗️ Layer Architecture Patterns

### Single Organization Pattern
```json
{
  "description": "Small to medium organization with unified standards",
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "organization", "priority": 20 },
    { "name": "project", "priority": 100 }
  ],
  "complexity": "low",
  "maintenance": "minimal"
}
```

### Multi-Division Enterprise Pattern
```json
{
  "description": "Large enterprise with division autonomy",
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "corporate", "priority": 10 },
    { "name": "division", "priority": 20 },
    { "name": "team", "priority": 30 },
    { "name": "project", "priority": 100 }
  ],
  "complexity": "high",
  "governance": "structured"
}
```

### ISV/Partner Pattern
```json
{
  "description": "Software vendor with customer customizations",
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "isv-product", "priority": 10 },
    { "name": "customer-industry", "priority": 20 },
    { "name": "customer-specific", "priority": 30 },
    { "name": "deployment", "priority": 100 }
  ],
  "scalability": "multi-tenant"
}
```

### Consultant Pattern
```json
{
  "description": "BC consultant working with multiple clients",
  "layers": [
    { "name": "embedded", "priority": 0 },
    { "name": "professional-library", "priority": 10 },
    { "name": "client-standards", "priority": 20 },
    { "name": "engagement-specific", "priority": 100 }
  ],
  "flexibility": "maximum"
}
```

## 🔧 Layer Management Operations

### Layer Health Monitoring
```bash
# Check all layers status
bc-mcp --check-layers

# Monitor layer performance
bc-mcp --layer-metrics

# Validate layer accessibility
bc-mcp --validate-all-layers
```

### Layer Cache Management
```bash
# Clear cache for specific layer
bc-mcp --clear-cache --layer company

# Rebuild all layer caches
bc-mcp --rebuild-cache

# Show cache statistics
bc-mcp --cache-stats
```

### Layer Content Inspection
```bash
# Show layer resolution for topic
bc-mcp --trace-topic "performance/sift-optimization"

# List content by layer
bc-mcp --list-layer-content company

# Show override conflicts
bc-mcp --show-conflicts
```

### Layer Synchronization
```bash
# Force refresh remote layers
bc-mcp --sync-layers

# Update specific layer
bc-mcp --update-layer company

# Auto-sync on schedule
bc-mcp --enable-auto-sync --interval 4h
```

## 🛡️ Layer Security and Authentication

### GitHub Authentication
```json
{
  "auth": {
    "type": "token",
    "env_var": "GITHUB_TOKEN"
  }
}
```

```bash
# Set GitHub token
export GITHUB_TOKEN="ghp_xxxxxxxxxxxx"

# Verify token access
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user
```

### SSH Authentication
```json
{
  "auth": {
    "type": "ssh",
    "key_file": "~/.ssh/id_rsa",
    "passphrase_env": "SSH_PASSPHRASE"
  }
}
```

### Corporate API Authentication
```json
{
  "auth": {
    "type": "oauth",
    "client_id": "${CORP_CLIENT_ID}",
    "client_secret": "${CORP_CLIENT_SECRET}",
    "token_endpoint": "https://auth.company.com/oauth/token"
  }
}
```

### Multi-Factor Authentication
```json
{
  "auth": {
    "type": "mfa",
    "primary": {
      "type": "token",
      "env_var": "PRIMARY_TOKEN"
    },
    "secondary": {
      "type": "totp",
      "secret_env": "TOTP_SECRET"
    }
  }
}
```

## 📊 Layer Performance Optimization

### Cache Configuration
```json
{
  "cache": {
    "strategy": "aggressive",
    "per_layer_settings": {
      "embedded": {
        "strategy": "permanent",
        "preload": true
      },
      "company": {
        "ttl": "4h",
        "compression": true,
        "background_refresh": true
      },
      "project": {
        "strategy": "hot_reload",
        "watch_files": true
      }
    }
  }
}
```

### Parallel Loading
```json
{
  "loading": {
    "parallel_layers": true,
    "max_concurrent": 5,
    "timeout_per_layer": "30s",
    "retry_attempts": 3,
    "exponential_backoff": true
  }
}
```

### Content Optimization
```json
{
  "optimization": {
    "compress_content": true,
    "deduplicate_topics": true,
    "lazy_load_samples": true,
    "index_for_search": true
  }
}
```

## 🚨 Common Layer Configuration Issues

### Issue: Layer Loading Failures
**Symptoms**: Layers not loading, falling back to embedded

**Diagnosis:**
```bash
bc-mcp --test-layer company --verbose
```

**Solutions:**
- Check authentication credentials
- Verify network connectivity
- Validate source URLs/paths
- Review timeout settings

### Issue: Override Conflicts
**Symptoms**: Unexpected content, merge conflicts

**Diagnosis:**
```bash
bc-mcp --show-conflicts --topic "performance/sift-optimization"
```

**Solutions:**
- Review layer priorities
- Clarify merge strategies
- Use explicit override declarations
- Document intended behavior

### Issue: Performance Problems
**Symptoms**: Slow startup, delayed responses

**Diagnosis:**
```bash
bc-mcp --benchmark-layers --profile
```

**Solutions:**
- Optimize cache settings
- Reduce layer count
- Use local mirrors for remote content
- Enable parallel loading

### Issue: Authentication Failures
**Symptoms**: 401/403 errors, layer access denied

**Diagnosis:**
```bash
bc-mcp --test-auth --layer company
```

**Solutions:**
- Refresh authentication tokens
- Check token permissions
- Verify network access
- Use alternative auth methods

## 🔄 Layer Migration Strategies

### Adding New Layers
1. **Plan layer hierarchy** and priorities
2. **Test with low priority** initially
3. **Validate content compatibility**
4. **Gradually increase priority**
5. **Monitor for conflicts**

### Retiring Old Layers
1. **Mark layer as deprecated**
2. **Reduce priority gradually**
3. **Monitor usage metrics**
4. **Provide migration guidance**
5. **Remove when usage drops**

### Layer Content Migration
1. **Export existing overrides**
2. **Map to new layer structure**
3. **Test migration in staging**
4. **Validate all references**
5. **Deploy with rollback plan**

## 🔗 Related Documentation

- **[Layer System Overview](Layer-System-Overview)** - Understanding the architecture
- **[Basic Configuration](Basic-Configuration)** - Getting started with layers
- **[Override System](Override-System)** - Creating content overrides
- **[Enterprise Configuration](Enterprise-Configuration)** - Large-scale deployments

---

*Master the layer system with [Override System](Override-System) to learn how to create effective content customizations.*