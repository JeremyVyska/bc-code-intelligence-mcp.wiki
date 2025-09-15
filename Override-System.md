# Override System

Master the art of customizing BC knowledge through the powerful override system. Learn how to create, manage, and optimize knowledge overrides that perfectly fit your organization's standards and requirements.

## 🎯 Override System Fundamentals

### What Are Knowledge Overrides?

Knowledge overrides allow you to:
- ✅ **Replace** embedded knowledge with company-specific guidelines
- ✅ **Enhance** existing topics with additional requirements
- ✅ **Merge** multiple knowledge sources intelligently
- ✅ **Version-control** your customizations
- ✅ **Layer** knowledge from team to enterprise level

### Override Declaration Methods

#### YAML Frontmatter Override
```yaml
---
title: "SIFT Technology - Company Standards"
overrides: 
  - "performance/sift-optimization.md"
  - pattern: "performance/sift-*.md"
    sections: ["best-practices", "implementation"]
merge_strategy: "overlay"
override_priority: 30
bc_versions: "20+"
---

# Company SIFT Standards

Our organization has specific SIFT implementation requirements...
```

#### File-Based Override
```
bcbp-overrides/
├── domains/
│   └── performance/
│       └── sift-optimization.md    # Overrides embedded version
```

#### Pattern-Based Override
```yaml
---
overrides:
  - pattern: "api-design/rest-*.md"  # All REST-related topics
  - pattern: "security/*"            # Entire security domain
  - pattern: "*/company-*"           # Company-specific topics
---
```

## 📝 Creating Effective Overrides

### Basic Override Structure
```yaml
---
# Override Metadata
title: "Topic Title"
domain: "performance"
overrides: ["embedded-topic-id"]
merge_strategy: "replace|overlay|smart|append"

# Version and Compatibility
bc_versions: "20+"
compatibility_notes: "Requires BC 20+ for new features"

# Organization Context
organization_level: "company|team|project"
approval_required: true
last_reviewed: "2025-01-15"

# Content Classification
tags: ["company-policy", "mandatory"]
difficulty: "intermediate"
---

# Your Override Content

## Overview
Brief explanation of why this override exists and when to use it.

## Company/Team Requirements
Specific requirements that differ from standard BC practices.

## Implementation Guidelines
Step-by-step guidance for your organization.

## Examples
Organization-specific code examples and patterns.

## Compliance Notes
Any regulatory or policy compliance requirements.
```

### Override Types and Use Cases

#### 1. Policy Replacement Override
**Use Case**: Company policy prohibits certain BC features

```yaml
---
title: "SIFT Technology - DISABLED"
overrides: ["performance/sift-*.md"]
merge_strategy: "replace"
organization_level: "company"
mandatory: true
---

# SIFT Technology - Company Policy

⚠️ **SIFT is DISABLED** in our BC environment due to database performance constraints.

## Alternative Approaches
- Manual aggregation with SetLoadFields
- Query objects for complex calculations
- Temporary tables for reporting

## Implementation Requirements
All developers must use approved aggregation patterns only.
```

#### 2. Enhancement Override
**Use Case**: Adding company-specific requirements to existing knowledge

```yaml
---
title: "API Design with Corporate Security"
overrides: ["api-design/rest-conventions.md"]
merge_strategy: "overlay"
sections_to_override: ["authentication", "error-handling"]
---

## Authentication (Corporate Requirements)
- OAuth 2.0 with PKCE mandatory
- Multi-factor authentication required
- Token rotation every 15 minutes
- Integration with corporate identity provider

## Error Handling (Corporate Standards)
- All errors logged to central monitoring
- No sensitive data in error messages
- Standardized error code format: CORP-XXX-YYY
```

#### 3. Version-Specific Override
**Use Case**: Different requirements for different BC versions

```yaml
---
title: "Report Performance - BC 23 Enhancements"
overrides: ["performance/report-optimization.md"]
bc_versions: "23+"
merge_strategy: "smart"
---

## BC 23+ Enhanced Features

### New Query Object Capabilities
BC 23 introduces enhanced Query objects with:
- Native aggregation functions
- Improved join performance
- Better memory management

### Implementation Pattern
```al
query 50100 "Enhanced Customer Analysis"
{
    QueryType = API;
    
    elements
    {
        dataitem(Customer; Customer)
        {
            column(CustomerNo; "No.")
            column(Name; Name)
            column(TotalSales; "Sales (LCY)")
            {
                Method = Sum;
            }
        }
    }
}
```
```

#### 4. Team Specialization Override
**Use Case**: Team-specific patterns and practices

```yaml
---
title: "Performance Testing - Mobile Team Standards"
overrides: ["testing/performance-testing.md"]
merge_strategy: "overlay"
organization_level: "team"
team: "mobile-development"
---

## Mobile Team Performance Requirements

### Device Testing Matrix
- iOS: iPhone 12+, iPad Pro
- Android: Samsung Galaxy S21+, Pixel 6+
- Network: 3G, 4G, WiFi scenarios

### Performance Baselines
- Page load: < 2 seconds on 4G
- API response: < 500ms average
- Memory usage: < 100MB per session

### Testing Tools
- Xamarin.UITest for automation
- Azure DevOps for CI/CD integration
- Custom performance monitoring dashboard
```

## 🔄 Merge Strategies Deep Dive

### Replace Strategy
**Complete replacement of lower layer content**

```yaml
---
merge_strategy: "replace"
---
```

**Best for:**
- Policy overrides
- Complete rewrites
- Deprecated pattern replacements

**Example Result:**
```
Lower Layer: "Use SIFT for performance optimization..."
Higher Layer: "SIFT is disabled. Use manual aggregation..."
Final Result: "SIFT is disabled. Use manual aggregation..." (complete replacement)
```

### Overlay Strategy
**Selective section replacement with preservation**

```yaml
---
merge_strategy: "overlay"
sections_to_override: ["implementation", "best-practices"]
sections_to_preserve: ["overview", "examples"]
---
```

**Best for:**
- Adding company requirements
- Enhancing existing guidance
- Partial customization

**Example Result:**
```
Lower Layer: Overview + Implementation + Examples
Higher Layer: Company Implementation + Company Best Practices  
Final Result: Overview + Company Implementation + Examples + Company Best Practices
```

### Smart Strategy
**Intelligent content merging based on content type**

```yaml
---
merge_strategy: "smart"
smart_rules:
  lists: "merge"              # Combine list items
  code_blocks: "replace"      # Replace code completely
  warnings: "accumulate"      # Stack all warnings
  examples: "supplement"      # Add to existing examples
---
```

**Best for:**
- Adding examples without losing existing ones
- Accumulating warnings and notes
- Intelligent content combination

### Append Strategy
**Add content to the end**

```yaml
---
merge_strategy: "append"
separator: "\n---\n## Additional Corporate Requirements\n"
---
```

**Best for:**
- Corporate disclaimers
- Additional requirements
- Supplementary information

## 🏗️ Override Organization Patterns

### Project-Level Overrides
```
project-root/
├── bcbp-overrides/
│   ├── domains/
│   │   ├── performance/
│   │   │   └── project-sift-rules.md
│   │   └── security/
│   │       └── client-auth-requirements.md
│   ├── specialists/
│   │   └── project-reviewer.md
│   └── config.yaml
```

### Team-Level Overrides
```
shared-team-space/
├── bc-knowledge/
│   ├── domains/
│   │   ├── api-design/
│   │   │   └── team-rest-standards.md
│   │   └── testing/
│   │       └── team-performance-baselines.md
│   ├── methodologies/
│   │   └── team-code-review-process.md
│   └── README.md
```

### Company-Level Overrides
```
corporate-bc-standards/
├── knowledge-base/
│   ├── domains/
│   │   ├── security/
│   │   │   ├── corporate-authentication.md
│   │   │   └── data-classification.md
│   │   ├── compliance/
│   │   │   ├── sox-requirements.md
│   │   │   └── gdpr-compliance.md
│   │   └── architecture/
│   │       └── enterprise-patterns.md
│   ├── specialists/
│   │   ├── corporate-security-auditor.md
│   │   └── compliance-reviewer.md
│   └── governance/
│       └── knowledge-approval-process.md
```

## 🎨 Advanced Override Techniques

### Conditional Overrides
```yaml
---
title: "Environment-Specific Performance Rules"
overrides: ["performance/optimization-guidelines.md"]
conditions:
  environment: ["production"]
  bc_version: "22+"
  features: ["high-volume"]
---

# Production Performance Requirements

## High-Volume Environment Rules
When processing > 10,000 records:
- Mandatory: SetLoadFields usage
- Required: Batch processing with commit intervals
- Forbidden: Real-time FlowField calculations
```

### Cascading Overrides
```yaml
---
title: "Security - Financial Services"
overrides: ["security/authentication-patterns.md"]
extends: ["compliance/financial-regulations.md"]
merge_strategy: "smart"
---

# Financial Services Security Requirements

## Enhanced Authentication
Building on corporate authentication standards with:
- Additional PCI DSS compliance
- Enhanced audit logging
- Regulatory reporting integration
```

### Dynamic Override Content
```yaml
---
title: "API Rate Limits - Environment Aware"
overrides: ["api-design/rate-limiting.md"]
variables:
  - name: "environment_type"
    source: "env:ENVIRONMENT"
  - name: "client_tier"
    source: "config:client.tier"
---

# Dynamic Rate Limiting

## Environment-Specific Limits
- Development: {{dev_rate_limit}} requests/minute
- Staging: {{staging_rate_limit}} requests/minute  
- Production: {{prod_rate_limit}} requests/minute

## Client Tier Adjustments
{{#if client_tier == "premium"}}
- Premium: 5x standard rate limits
- Enhanced monitoring included
{{/if}}
```

### Version Migration Overrides
```yaml
---
title: "Migration Guide - BC 19 to 23"
overrides: ["migration/version-upgrade-patterns.md"]
migration:
  from_version: "19"
  to_version: "23"
  breaking_changes: true
  automated_tools: ["bc-migration-helper"]
---

# BC 19 → 23 Migration Override

## Breaking Changes Impact
- SIFT key syntax changes
- New permission system
- API endpoint updates

## Organization-Specific Migration Steps
1. Update corporate SIFT patterns first
2. Test with staging environment
3. Deploy during maintenance window
4. Validate all integrations
```

## 🔍 Override Management and Governance

### Override Approval Workflow
```yaml
---
title: "Corporate API Standards"
overrides: ["api-design/corporate-standards.md"]
governance:
  approval_required: true
  approvers: ["architecture-team", "security-team"]
  review_cycle: "quarterly"
  change_management: "CHANGE-2025-001"
---
```

### Override Tracking and Metrics
```yaml
---
override_metadata:
  created: "2025-01-15"
  author: "john.smith@company.com"
  last_modified: "2025-01-20"
  usage_metrics:
    views_per_month: 450
    effectiveness_score: 8.5
  compliance:
    last_audit: "2025-01-10"
    next_review: "2025-04-10"
---
```

### Override Validation Rules
```typescript
interface OverrideValidation {
  syntax_check: boolean;        // YAML and Markdown valid
  content_completeness: boolean; // Required sections present
  example_quality: boolean;     // Code examples compile
  compliance_check: boolean;    // Meets org standards
  approval_status: string;      // approved|pending|rejected
}
```

## 🛠️ Override Development Workflow

### 1. Override Planning Phase
```bash
# Identify knowledge gap or policy requirement
# Document business justification
# Plan override scope and impact
# Get stakeholder alignment
```

### 2. Override Creation Phase
```bash
# Create override file with proper structure
# Write clear, actionable content
# Include relevant examples and code
# Test override in development environment
```

### 3. Override Testing Phase
```bash
# Validate override loads correctly
bc-mcp --test-override ./new-override.md

# Check merge behavior
bc-mcp --preview-merge "topic-id" --layer project

# Verify no conflicts
bc-mcp --check-conflicts --include-override ./new-override.md
```

### 4. Override Deployment Phase
```bash
# Deploy to appropriate layer
# Monitor for issues
# Gather user feedback
# Measure effectiveness
```

### 5. Override Maintenance Phase
```bash
# Regular review and updates
# Version compatibility checks
# Usage metrics analysis
# Continuous improvement
```

## 🚨 Common Override Pitfalls and Solutions

### Pitfall: Override Conflicts
**Problem**: Multiple overrides targeting the same content

**Solution**: 
- Use clear priority levels
- Document override intentions
- Implement conflict detection
- Regular override audits

### Pitfall: Orphaned Overrides
**Problem**: Overrides targeting non-existent content

**Solution**:
- Validate override targets
- Monitor embedded knowledge changes
- Implement broken reference detection
- Regular cleanup processes

### Pitfall: Override Explosion
**Problem**: Too many small, specific overrides

**Solution**:
- Consolidate related overrides
- Use pattern-based overrides
- Create domain-level overrides
- Regular override consolidation

### Pitfall: Stale Content
**Problem**: Overrides becoming outdated

**Solution**:
- Implement review cycles
- Version compatibility monitoring
- Automated staleness detection
- Regular content updates

## 🔧 Override Debugging and Troubleshooting

### Debug Override Resolution
```bash
# Trace how a topic gets resolved
bc-mcp --trace-resolution "performance/sift-optimization"

# Show all overrides for a topic
bc-mcp --show-overrides "performance/sift-optimization"

# Test specific override
bc-mcp --test-override ./bcbp-overrides/domains/performance/sift.md
```

### Validate Override Syntax
```bash
# Check YAML frontmatter
bc-mcp --validate-yaml ./override.md

# Check markdown syntax
bc-mcp --validate-markdown ./override.md

# Full override validation
bc-mcp --validate-override ./override.md
```

### Override Performance Analysis
```bash
# Show override processing time
bc-mcp --profile-overrides

# Analyze override cache efficiency
bc-mcp --override-cache-stats

# Monitor override memory usage
bc-mcp --override-memory-profile
```

## 🔗 Related Documentation

- **[Configuration Layers](Configuration-Layers)** - Setting up layer architecture
- **[Knowledge Overrides](Knowledge-Overrides)** - Content creation guide
- **[Version Compatibility](Version-Compatibility)** - Managing BC version differences
- **[Enterprise Configuration](Enterprise-Configuration)** - Large-scale override management

---

*Ready to implement overrides? Continue to [Knowledge Overrides](Knowledge-Overrides) for hands-on content creation guidance.*