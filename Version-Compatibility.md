# Version Compatibility

Master BC version-aware knowledge management with the sophisticated version compatibility system. Ensure your knowledge base always provides accurate, version-appropriate guidance for your Business Central environment.

## 🎯 Version Compatibility Fundamentals

### Why Version Compatibility Matters

Business Central evolves rapidly with each release:
- ✅ **New features** require updated knowledge
- ✅ **Deprecated patterns** need migration guidance  
- ✅ **Breaking changes** require alternative approaches
- ✅ **Performance improvements** enable new optimizations
- ✅ **API changes** impact integration patterns

### Version Range Syntax

#### Basic Version Specifications
```yaml
bc_versions: "14+"          # Version 14 and all later versions
bc_versions: "20..23"       # Versions 20 through 23 (inclusive)
bc_versions: "23"           # Specific version only
bc_versions: "22.1..22.5"   # Minor version ranges
bc_versions: "14..19,22+"   # Complex ranges with gaps
```

#### Advanced Version Patterns
```yaml
# Feature-based compatibility
bc_versions: "20+"
requires_features: ["query-objects", "enhanced-apis"]

# Platform-specific versions
bc_versions: "23+"
platform_requirements:
  saas: "23.1+"
  onprem: "23.0+"
  hybrid: "23.2+"

# Conditional compatibility
bc_versions: "22+"
compatibility_notes: "Requires Business Central Wave 2 update"
fallback_versions: "20..21"
```

## 📊 Version Context Management

### Setting Version Context

#### Environment Variable
```bash
export BC_VERSION="23.1"
export BC_PLATFORM="saas"  # saas|onprem|hybrid
export BC_COUNTRY="US"     # Country localization
```

#### Configuration File
```json
{
  "version_context": {
    "current_version": "23.1",
    "platform": "saas",
    "country_code": "US",
    "enforce_compatibility": true,
    "show_deprecation_warnings": true,
    "include_preview_features": false,
    "migration_guidance": true
  }
}
```

#### Runtime Detection
```typescript
// Automatic version detection from project files
{
  "version_detection": {
    "sources": [
      "app.json",           // Primary: runtime version
      "al.json",           // AL extension settings  
      "workspace.json",    // VS Code workspace
      "launch.json"        // Debug configuration
    ],
    "fallback": "latest_stable"
  }
}
```

### Version Context Inheritance
```
Project Level:    BC 23.1 (highest priority)
    ↓
Team Level:       BC 22+ minimum
    ↓  
Company Level:    BC 20+ standard
    ↓
Embedded Level:   BC 14+ (broadest compatibility)
```

## 🔄 Version-Aware Knowledge Filtering

### Automatic Filtering
When version context is set, all knowledge queries automatically filter:

```typescript
// Query: find_bc_topics({ domain: "performance" })
// Context: BC 23.1

// Results automatically filtered to:
topics.filter(topic => 
  isVersionCompatible(topic.bc_versions, "23.1") &&
  !isDeprecated(topic, "23.1") &&
  !isRemovedIn(topic, "23.1")
)
```

### Version Compatibility Checking
```typescript
// Check specific topic compatibility
check_version_compatibility({
  topic_id: "sift-technology-fundamentals",
  bc_version: "23.1",
  include_migration_paths: true
})

// Response:
{
  compatible: true,
  compatibility_level: "full",        // full|partial|deprecated|removed
  version_warnings: [],
  deprecation_info: null,
  migration_available: false,
  alternatives: []
}
```

### Version-Specific Content Sections
```yaml
---
title: "SIFT Technology Evolution"
bc_versions: "14+"
---

# SIFT Technology Implementation

## Core Concepts (All Versions)
Basic SIFT principles that apply across all BC versions...

## BC 14-19 Implementation
{{#version_range "14..19"}}
### Classic SIFT Pattern
```al
table 50100 CustomerSIFT
{
    fields
    {
        field(1; "Customer No."; Code[20]) { }
        field(2; "Document Type"; Enum "Sales Document Type") { }
    }
    
    keys
    {
        key(Key1; "Customer No.")
        {
            Clustered = true;
        }
        key(Key2; "Customer No.", "Document Type")
        {
            SumIndexFields = Amount;
        }
    }
}
```
{{/version_range}}

## BC 20+ Enhanced Features  
{{#version_range "20+"}}
### Modern SIFT with Improvements
```al
table 50100 CustomerSIFT
{
    fields
    {
        field(1; "Customer No."; Code[20]) { }
        field(2; "Document Type"; Enum "Sales Document Type") { }
    }
    
    keys
    {
        key(Key1; "Customer No.")
        {
            Clustered = true;
        }
        key(Key2; "Customer No.", "Document Type")
        {
            SumIndexFields = Amount;
            // BC 20+ enhancement: Improved indexing
            OptimizeForSpeed = true;
        }
    }
}
```
{{/version_range}}
```

## 📈 Version Evolution Tracking

### Feature Introduction Timeline
```yaml
---
title: "Query Objects Evolution"
feature_timeline:
  introduced: "20.0"
  enhanced: "21.0"
  matured: "22.0"
  recommended: "23.0+"
---

## Query Objects Feature Evolution

### BC 20.0 - Initial Introduction
- Basic query object functionality
- Simple data retrieval patterns
- Limited aggregation support

### BC 21.0 - Enhanced Capabilities
- Improved join performance
- Additional aggregation functions
- Better error handling

### BC 22.0 - Performance Maturation
- Optimized execution engine
- Enhanced memory management
- Production-ready stability

### BC 23.0+ - Recommended Usage
- Full feature set available
- Performance optimizations complete
- Preferred over traditional approaches
```

### Deprecation Management
```yaml
---
title: "Classic Report Patterns - Deprecated"
bc_versions: "14..21"
deprecation:
  deprecated_in: "22.0"
  removal_planned: "25.0"
  replacement: "modern-report-patterns"
  migration_guide: "report-modernization-guide"
  urgency: "medium"
---

# Classic Report Patterns (DEPRECATED)

⚠️ **DEPRECATED as of BC 22.0** - Will be removed in BC 25.0

## Migration Required
This pattern is deprecated. Please migrate to:
- [Modern Report Patterns](modern-report-patterns.md)
- [Query-Based Reporting](query-based-reporting.md)

## Migration Timeline
- **BC 22-24**: Deprecated but functional
- **BC 25+**: Removed, will cause compilation errors
```

### Breaking Changes Documentation
```yaml
---
title: "API Breaking Changes - BC 23"
bc_versions: "23+"
breaking_changes:
  - version: "23.0"
    change_type: "api_signature"
    affected_apis: ["customer_api", "item_api"]
    migration_required: true
    impact: "high"
---

# BC 23 Breaking Changes

## API Signature Changes

### Customer API Changes
**Breaking Change**: Customer API endpoint signature modified

**Old Pattern (BC 22 and earlier):**
```http
GET /api/v2.0/companies({id})/customers
Accept: application/json
```

**New Pattern (BC 23+):**
```http
GET /api/v2.0/companies({id})/customers
Accept: application/json
Authorization: Bearer {token}  // Now required
API-Version: 2.0               // Now required
```

### Migration Steps
1. Update all API calls to include Authorization header
2. Add API-Version header to requests
3. Update error handling for new response codes
4. Test thoroughly in BC 23 environment
```

## 🔧 Version-Aware Override System

### Version-Specific Overrides
```yaml
---
title: "Performance Patterns - BC 23 Optimized"
overrides: ["performance/optimization-patterns.md"]
bc_versions: "23+"
override_conditions:
  version_minimum: "23.0"
  features_required: ["enhanced-query-engine"]
---

# BC 23+ Performance Optimizations

## New in BC 23
Take advantage of enhanced query engine with:

### Optimized Query Objects
```al
query 50100 "Enhanced Customer Performance"
{
    QueryType = Normal;
    ReadState = ReadUncommitted;  // BC 23+ feature
    
    elements
    {
        dataitem(Customer; Customer)
        {
            column(CustomerNo; "No.")
            column(Name; Name)
            column(TotalSales; "Sales (LCY)")
            {
                Method = Sum;
                // BC 23+ enhanced aggregation
                OptimizeForLargeDatasets = true;
            }
        }
    }
}
```
```

### Conditional Overrides by Version
```yaml
---
title: "Integration Patterns - Version Aware"
overrides:
  - target: "integration/api-patterns.md"
    when_version: "20..22"
    strategy: "overlay"
  - target: "integration/api-patterns.md"  
    when_version: "23+"
    strategy: "replace"
bc_versions: "20+"
---

## Version-Specific Integration Guidance

{{#version_range "20..22"}}
### BC 20-22 Integration Pattern
Use traditional API approaches with careful error handling...
{{/version_range}}

{{#version_range "23+"}}
### BC 23+ Modern Integration Pattern  
Leverage new authentication and enhanced error responses...
{{/version_range}}
```

## 📋 Version Compatibility Patterns

### Multi-Version Support Pattern
```yaml
---
title: "Cross-Version Compatible Pattern"
bc_versions: "18+"
compatibility_strategy: "adaptive"
---

# Cross-Version SIFT Implementation

## Adaptive Pattern for BC 18+

### Version Detection
```al
local procedure GetBCVersion(): Text
var
    ApplicationSystemConstants: Codeunit "Application System Constants";
begin
    exit(ApplicationSystemConstants.ApplicationVersion());
end;

local procedure IsModernBC(): Boolean
begin
    exit(GetBCMajorVersion() >= 20);
end;
```

### Adaptive Implementation
```al
local procedure ImplementSIFTPattern()
begin
    if IsModernBC() then
        ImplementModernSIFT()
    else
        ImplementClassicSIFT();
end;
```
```

### Progressive Enhancement Pattern
```yaml
---
title: "Progressive API Enhancement"
bc_versions: "19+"
enhancement_strategy: "progressive"
---

# Progressive API Implementation

## Base Implementation (BC 19+)
```al
// Basic API that works across all supported versions
[ApiPage]
page 50100 "Customer API"
{
    APIPublisher = 'company';
    APIGroup = 'customers';
    APIVersion = 'v1.0';
    // ... basic implementation
}
```

## Enhanced Implementation (BC 22+)
```al
// Enhanced version with new features
{{#version_range "22+"}}
[ApiPage]
page 50101 "Customer API Enhanced"
{
    APIPublisher = 'company';
    APIGroup = 'customers';
    APIVersion = 'v2.0';
    
    // BC 22+ enhanced features
    DelayedInsert = true;
    ODataKeyFields = SystemId;
    // ... enhanced implementation
}
{{/version_range}}
```
```

## 🛠️ Version Management Tools

### Version Detection Tools
```bash
# Detect BC version from project
bc-mcp --detect-version

# Show version compatibility for all topics
bc-mcp --compatibility-report

# Check specific topic version requirements
bc-mcp --check-topic-version "sift-optimization" --target-version "23.1"
```

### Migration Planning Tools
```bash
# Generate migration plan
bc-mcp --migration-plan --from "22.0" --to "23.1"

# Show breaking changes
bc-mcp --breaking-changes --version "23.0"

# Find deprecated patterns
bc-mcp --find-deprecated --target-version "23.1"
```

### Version Validation Tools
```bash
# Validate all knowledge for version
bc-mcp --validate-version "23.1"

# Check version consistency
bc-mcp --check-version-consistency

# Show version coverage gaps
bc-mcp --version-coverage-report
```

## 📊 Version Analytics and Reporting

### Version Usage Analytics
```typescript
interface VersionAnalytics {
  version_distribution: {
    "22.0": 15,    // 15% of users
    "22.1": 25,    // 25% of users  
    "23.0": 45,    // 45% of users
    "23.1": 15     // 15% of users
  },
  knowledge_access_by_version: {
    "23.1": ["modern-patterns", "new-features"],
    "22.0": ["compatibility-guides", "migration-prep"]
  },
  deprecation_impact: {
    "deprecated_topics_accessed": 125,
    "migration_guides_viewed": 89,
    "users_affected": 34
  }
}
```

### Version Compatibility Dashboard
```typescript
interface CompatibilityDashboard {
  overall_health: {
    compatible_topics: 156,
    deprecated_topics: 12,
    version_conflicts: 2,
    migration_required: 8
  },
  version_specific_metrics: {
    "23.1": {
      unique_topics: 45,
      enhanced_topics: 23,
      deprecated_replacements: 7
    }
  },
  update_recommendations: [
    "Update SIFT patterns for BC 23 performance improvements",
    "Migrate to Query objects for better reporting"
  ]
}
```

## 🚨 Version Compatibility Challenges

### Challenge: Version Fragmentation
**Problem**: Supporting multiple BC versions simultaneously

**Solutions**:
- Use version ranges instead of specific versions
- Implement progressive enhancement patterns
- Provide migration paths between versions
- Maintain compatibility matrices

### Challenge: Deprecation Management
**Problem**: Managing deprecated features and migration

**Solutions**:
- Clear deprecation timelines
- Migration guidance and tools
- Gradual deprecation warnings
- Alternative pattern recommendations

### Challenge: Feature Detection
**Problem**: Determining available features at runtime

**Solutions**:
- Version detection utilities
- Feature flag patterns
- Capability-based design
- Graceful degradation

### Challenge: Breaking Changes
**Problem**: Handling incompatible changes between versions

**Solutions**:
- Version-specific overrides
- Breaking change documentation
- Migration automation tools
- Comprehensive testing across versions

## 🔄 Version Migration Workflows

### Planning Migration
1. **Assess Current State**
   - Inventory current BC version
   - Identify custom patterns and overrides
   - Document dependencies and integrations

2. **Analyze Target Version**
   - Review breaking changes
   - Identify new opportunities  
   - Plan enhancement adoption

3. **Create Migration Plan**
   - Prioritize migration tasks
   - Establish testing strategy
   - Define rollback procedures

### Executing Migration
1. **Prepare Environment**
   - Set up BC target version
   - Update development tools
   - Configure version context

2. **Update Knowledge Base**
   - Update version specifications
   - Add new patterns and features
   - Deprecate obsolete practices

3. **Validate and Test**
   - Test knowledge compatibility
   - Validate override behavior
   - Verify version filtering

### Post-Migration Optimization
1. **Leverage New Features**
   - Adopt version-specific optimizations
   - Update patterns for new capabilities
   - Enhance existing implementations

2. **Monitor and Refine**
   - Track usage patterns
   - Gather feedback
   - Continuous improvement

## 🔗 Related Documentation

- **[Layer System Overview](Layer-System-Overview)** - Understanding version context inheritance
- **[Enterprise Configuration](Enterprise-Configuration)** - Setting up version-aware multi-team layers
- **[Override System](Override-System)** - Creating version-specific overrides
- **[Knowledge System](Knowledge-System)** - Version-aware knowledge structure

---

*Master version compatibility with the [Knowledge Overrides](Knowledge-Overrides) guide to create version-aware custom content.*