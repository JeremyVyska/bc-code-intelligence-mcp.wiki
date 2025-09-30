# Knowledge Overrides

Hands-on guide to creating custom BC knowledge content that perfectly fits your organization's needs. Learn to write, structure, and maintain high-quality knowledge overrides that enhance the embedded knowledge base.

## 🎯 Getting Started with Knowledge Overrides

### What You'll Learn
- ✅ How to create well-structured knowledge topics
- ✅ YAML frontmatter best practices
- ✅ Markdown content organization
- ✅ Code example standards
- ✅ Cross-reference optimization
- ✅ Version compatibility management

### Prerequisites
- Basic understanding of Markdown
- Familiarity with BC development concepts
- Access to BC Knowledge Base MCP Server
- Text editor or IDE (VS Code recommended)

## 📝 Knowledge Topic Structure

### Complete Topic Template
```yaml
---
# Required Metadata
title: "Your Topic Title"
domain: "performance|api-design|security|etc"
bc_versions: "20+"
difficulty: "beginner|intermediate|advanced|expert"
tags: ["tag1", "tag2", "tag3"]

# Override Configuration (if applicable)
overrides: ["embedded-topic-id"]
merge_strategy: "replace|overlay|smart|append"

# Organization Context
organization_level: "company|team|project"
author: "your.email@company.com"
created: "2025-01-15"
last_modified: "2025-01-20"
review_cycle: "quarterly"

# Cross-References
related_topics: ["topic-id-1", "topic-id-2"]
prerequisites: ["prerequisite-topic-id"]
follow_up_topics: ["next-topic-id"]

# Content Classification
content_type: "pattern|guide|reference|troubleshooting"
audience: "developer|architect|admin|consultant"
estimated_reading_time: "5-10 minutes"
---

# Your Topic Title

Brief, compelling introduction that explains what this topic covers and why it matters for BC development.

## Overview
Clear explanation of the concept, pattern, or practice. Include:
- What it is
- When to use it
- Why it's important
- Key benefits

## Business Central Context
Specific BC platform considerations:
- How it integrates with BC architecture
- Platform-specific limitations or advantages
- Version compatibility notes
- Related BC features or modules

## Implementation
Step-by-step guidance with clear, actionable instructions:

### Prerequisites
- List any required setup
- Dependencies or tools needed
- Knowledge or skills assumed

### Step-by-Step Guide
1. **Step 1**: Detailed instruction
   ```al
   // Clear, compilable AL code example
   table 50100 ExampleTable
   {
       DataClassification = CustomerContent;
       
       fields
       {
           field(1; "Entry No."; Integer)
           {
               AutoIncrement = true;
           }
       }
   }
   ```

2. **Step 2**: Next instruction with explanation
   - Why this step is important
   - Common pitfalls to avoid
   - Expected outcomes

### Configuration Examples
```json
// Configuration file examples
{
  "setting": "value",
  "explanation": "Why this setting matters"
}
```

## Best Practices
Proven recommendations based on real-world experience:

### Do's ✅
- Use clear, descriptive naming conventions
- Implement proper error handling
- Follow BC coding standards
- Document your implementation

### Don'ts ❌
- Avoid hard-coded values
- Don't skip validation
- Never ignore security implications
- Don't overcomplicate simple solutions

## Anti-Patterns
Common mistakes and why to avoid them:

### Anti-Pattern: Direct Table Access
**Problem**: Bypassing business logic by directly accessing tables
```al
// ❌ Avoid this
Customer.FindFirst();
Customer.Name := 'New Name';
Customer.Modify();
```

**Why it's bad**: Skips validation, audit trails, and business rules

**Better approach**: Use proper APIs or codeunits
```al
// ✅ Do this instead
CustomerMgt.UpdateCustomerName(Customer."No.", 'New Name');
```

## Version Considerations
### BC Version Compatibility
- **Minimum Version**: BC 20.0
- **Optimal Version**: BC 23.0+
- **Breaking Changes**: None expected through BC 25

### Version-Specific Notes
{{#version_range "20..22"}}
#### BC 20-22 Implementation
- Use compatibility mode for older AL syntax
- Limited query object features
{{/version_range}}

{{#version_range "23+"}}
#### BC 23+ Enhanced Features
- Take advantage of improved query engine
- Use enhanced error handling capabilities
{{/version_range}}

## Troubleshooting
Common issues and solutions:

### Issue: Performance Problems
**Symptoms**: Slow execution, timeouts
**Diagnosis**: Check query patterns and data volume
**Solutions**:
1. Implement SetLoadFields for minimal data loading
2. Add appropriate filters early in processing
3. Use SIFT keys for aggregations

### Issue: Compilation Errors
**Symptoms**: AL compilation fails
**Diagnosis**: Version compatibility or syntax issues
**Solutions**:
1. Verify BC version compatibility
2. Check AL language syntax
3. Validate object dependencies

## Examples and Use Cases
Real-world scenarios where this pattern applies:

### Example 1: E-commerce Integration
**Scenario**: Integrating BC with online store
**Implementation**: [Detailed example with code]
**Benefits**: Automated order processing, real-time inventory

### Example 2: Reporting Optimization
**Scenario**: Improving large report performance
**Implementation**: [Step-by-step optimization]
**Results**: 70% performance improvement

## Measuring Success
How to validate that your implementation is working:

### Performance Metrics
- Response time: < 2 seconds
- Memory usage: < 50MB per operation
- Throughput: 1000+ records per minute

### Quality Indicators
- Zero compilation errors
- Passes all unit tests
- User acceptance criteria met

## Related Topics
- **[Prerequisites](prerequisite-topic)**: Foundation knowledge needed
- **[Related Pattern](related-pattern)**: Complementary approach
- **[Advanced Topics](advanced-topic)**: Next level concepts
- **[Troubleshooting Guide](troubleshooting)**: Problem-solving help

## Additional Resources
- [BC Documentation Link]
- [Community Examples]
- [Video Tutorial]
- [Sample Code Repository]

---

*This topic is part of the [Domain Name](domain-overview) knowledge domain.*
*Last updated: January 2025 | Applies to: BC 20+ | Difficulty: Intermediate*
```

## 🏗️ Content Creation Best Practices

### Writing Effective Titles
```yaml
# ✅ Good titles - specific and actionable
title: "SIFT Technology Performance Optimization"
title: "REST API Authentication with OAuth 2.0"
title: "Query Object Implementation for Large Datasets"

# ❌ Avoid vague titles
title: "Performance Tips"
title: "API Stuff"
title: "Query Things"
```

### Choosing Appropriate Domains
```yaml
# Available domains with examples
domain: "performance"        # Optimization, SIFT, query tuning
domain: "api-design"        # REST, OData, authentication
domain: "security"          # Access control, data protection
domain: "architecture"      # System design, patterns
domain: "data-architecture" # Tables, relationships
domain: "debugging"         # Troubleshooting, diagnostics
domain: "best-practices"    # General guidelines
domain: "error-handling"    # Exception management
# ... 24+ domains available
```

### Difficulty Level Guidelines
```yaml
difficulty: "beginner"      # Basic concepts, getting started
# - Assumes minimal BC knowledge
# - Step-by-step instructions
# - Explains basic concepts
# - Simple examples

difficulty: "intermediate"  # Practical implementation
# - Assumes basic BC development knowledge
# - Real-world scenarios
# - Best practices focus
# - Moderate complexity examples

difficulty: "advanced"      # Complex patterns, optimization
# - Assumes solid BC experience
# - Performance considerations
# - Integration challenges
# - Complex business scenarios

difficulty: "expert"        # Cutting-edge, specialized
# - Assumes deep BC expertise
# - Advanced patterns
# - Platform limitations
# - Innovative solutions
```

### Effective Tagging Strategy
```yaml
# Performance-related tags
tags: ["sift", "optimization", "query-performance", "memory-management"]

# API and integration tags  
tags: ["rest", "odata", "authentication", "integration", "webhooks"]

# Architecture and design tags
tags: ["design-patterns", "microservices", "event-driven", "scalability"]

# Development process tags
tags: ["testing", "debugging", "devops", "code-review"]

# Business domain tags
tags: ["manufacturing", "retail", "financial", "healthcare"]

# Technical complexity tags
tags: ["advanced", "experimental", "deprecated", "migration-required"]
```

## 📋 YAML Frontmatter Reference

### Required Fields
```yaml
---
title: "Descriptive Topic Title"        # Required - clear, specific
domain: "performance"                   # Required - see domain list
bc_versions: "20+"                     # Required - version compatibility
difficulty: "intermediate"             # Required - complexity level
tags: ["tag1", "tag2"]                # Required - minimum 2 tags
---
```

### Optional Enhancement Fields
```yaml
---
# Content metadata
description: "Brief topic summary for search results"
estimated_reading_time: "5-10 minutes"
content_type: "pattern|guide|reference|troubleshooting"
audience: "developer|architect|admin|consultant"

# Organizational context
organization_level: "company|team|project"
author: "author.email@company.com"
created: "2025-01-15"
last_modified: "2025-01-20"
review_cycle: "quarterly|annually"
approval_required: true

# Cross-references
related_topics: ["topic-id-1", "topic-id-2"]
prerequisites: ["prerequisite-topic"]
follow_up_topics: ["advanced-topic"]
supersedes: ["old-topic-id"]

# Version and compatibility
platform_requirements:
  saas: "23.1+"
  onprem: "23.0+"
deprecation:
  deprecated_in: "24.0"
  replacement: "new-topic-id"

# Quality metrics
usage_metrics:
  monthly_views: 450
  effectiveness_score: 8.5
last_reviewed: "2025-01-10"
---
```

### Override-Specific Fields
```yaml
---
# Override configuration
overrides: ["embedded-topic-id"]
merge_strategy: "replace|overlay|smart|append"
override_priority: 30
sections_to_override: ["implementation", "best-practices"]
sections_to_preserve: ["overview", "examples"]

# Conditional overrides
override_conditions:
  environment: ["production"]
  bc_version: "23+"
  features: ["enhanced-query-engine"]

# Organization governance
governance:
  approval_required: true
  approvers: ["architecture-team"]
  change_management: "CHANGE-2025-001"
---
```

## 🎨 Markdown Content Best Practices

### Section Organization
```markdown
# Topic Title

## Overview (Required)
Brief introduction and context

## Business Central Context (Recommended)
BC-specific considerations and integration points

## Implementation (Core Content)
Step-by-step guidance with examples

### Prerequisites
What's needed before starting

### Step-by-Step Guide
Numbered steps with code examples

### Configuration
Settings and setup details

## Best Practices (Important)
Proven recommendations and guidelines

## Anti-Patterns (Valuable)
Common mistakes to avoid

## Version Considerations (If Applicable)
BC version-specific notes and compatibility

## Troubleshooting (Helpful)
Common issues and solutions

## Examples and Use Cases (Practical)
Real-world scenarios and implementations

## Related Topics (Navigation)
Links to related knowledge

## Additional Resources (Optional)
External links and references
```

### Code Example Standards
```markdown
### AL Code Examples
```al
// Always include context comments
table 50100 "Customer Analytics"
{
    // Purpose: Store customer performance metrics
    DataClassification = CustomerContent;
    
    fields
    {
        field(1; "Customer No."; Code[20])
        {
            // Links to standard Customer table
            TableRelation = Customer."No.";
            Caption = 'Customer No.';
        }
        
        field(10; "Total Sales Amount"; Decimal)
        {
            // Calculated via SIFT
            FieldClass = FlowField;
            CalcFormula = Sum("Sales Line".Amount WHERE("Sell-to Customer No." = FIELD("Customer No.")));
            Caption = 'Total Sales Amount';
        }
    }
    
    keys
    {
        key(PK; "Customer No.")
        {
            Clustered = true;
        }
        
        // SIFT key for performance
        key(SalesAnalysis; "Customer No.")
        {
            SumIndexFields = "Total Sales Amount";
        }
    }
}
```

### Configuration Examples
```json
// JSON configuration with explanatory comments
{
  "performance_settings": {
    "enable_sift": true,           // Enables SIFT optimization
    "max_records": 10000,         // Prevents memory issues
    "timeout_seconds": 30         // Query timeout protection
  },
  "cache_settings": {
    "enabled": true,
    "ttl_minutes": 15            // Cache expiration time
  }
}
```

### REST API Examples
```http
### Example API Request
POST /api/v2.0/companies({{company-id}})/customers
Content-Type: application/json
Authorization: Bearer {{access-token}}

{
  "number": "C001",
  "displayName": "Acme Corporation",
  "type": "Company",
  "email": "contact@acme.com"
}
```
```

### Cross-Reference Best Practices
```markdown
## Effective Cross-References

### Internal Topic Links
- **[Related Pattern](topic-id)**: Brief description of relationship
- **[Prerequisites](prereq-topic)**: Foundation knowledge needed
- **[Advanced Topics](advanced-topic)**: Next level concepts

### Domain Navigation
- **[Performance Domain](performance-overview)**: All performance topics
- **[API Design Patterns](api-design-overview)**: API-related knowledge

### External References
- **[BC Documentation](https://docs.microsoft.com/dynamics365/business-central/)**: Official reference
- **[AL Language Reference](https://docs.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-al-overview)**: Language syntax
```

## 🔧 Topic Development Workflow

### 1. Planning Phase
```markdown
## Topic Planning Checklist
- [ ] Identify knowledge gap or override need
- [ ] Define target audience and use case
- [ ] Research existing related topics
- [ ] Plan topic scope and depth
- [ ] Choose appropriate domain and tags
- [ ] Determine BC version compatibility
```

### 2. Content Creation Phase
```markdown
## Content Creation Checklist
- [ ] Write compelling title and overview
- [ ] Create YAML frontmatter with all required fields
- [ ] Develop step-by-step implementation guide
- [ ] Include practical code examples
- [ ] Add best practices and anti-patterns
- [ ] Write troubleshooting section
- [ ] Add cross-references to related topics
```

### 3. Quality Assurance Phase
```markdown
## Quality Review Checklist
- [ ] YAML frontmatter syntax valid
- [ ] Markdown renders correctly
- [ ] Code examples compile successfully
- [ ] Cross-references resolve correctly
- [ ] Content accuracy verified
- [ ] Writing clarity and flow reviewed
- [ ] Version compatibility confirmed
```

### 4. Testing and Validation
```bash
# Validate topic structure
bc-mcp --validate-topic ./new-topic.md

# Test code examples
bc-mcp --compile-examples ./new-topic.md

# Check cross-references
bc-mcp --validate-references ./new-topic.md

# Preview in knowledge base
bc-mcp --preview-topic ./new-topic.md
```

### 5. Deployment and Monitoring
```markdown
## Deployment Checklist
- [ ] Deploy to appropriate layer (project/team/company)
- [ ] Monitor for override conflicts
- [ ] Gather user feedback
- [ ] Track usage metrics
- [ ] Schedule regular reviews
```

## 📊 Quality Metrics and Standards

### Content Quality Indicators
```typescript
interface TopicQuality {
  completeness_score: number;      // 0-100, section coverage
  clarity_score: number;          // 0-100, readability metrics
  example_quality: number;        // 0-100, code example quality
  cross_reference_density: number; // Links per 1000 words
  version_currency: number;       // How up-to-date with BC
}
```

### Maintenance Standards
```yaml
# Quality gates for topic updates
quality_standards:
  minimum_completeness: 80
  required_sections: ["overview", "implementation", "best-practices"]
  code_example_requirement: true
  cross_reference_minimum: 3
  review_cycle_compliance: true
  version_compatibility_current: true
```

## 🛠️ Tools and Resources

### Recommended Development Tools
- **VS Code**: With Markdown and YAML extensions
- **AL Language Extension**: For AL code validation
- **Markdown Preview**: For content review
- **YAML Validator**: For frontmatter validation
- **Git**: For version control and collaboration

### Content Templates
```bash
# Generate topic template
bc-mcp --create-template --domain performance --type pattern

# Generate override template
bc-mcp --create-override --target "embedded-topic-id"

# Generate domain overview template
bc-mcp --create-domain-overview --domain "custom-domain"
```

### Validation Tools
```bash
# Comprehensive topic validation
bc-mcp --validate-topic ./topic.md --strict

# Check domain compliance
bc-mcp --validate-domain ./domain-topics/

# Verify BC version compatibility
bc-mcp --check-bc-compatibility ./topic.md --version 23.1
```

## 🔗 Related Documentation

- **[Override System](Override-System)** - Understanding override mechanics
- **[Enterprise Configuration](Enterprise-Configuration)** - Setting up multi-team layer architecture
- **[Version Compatibility](Version-Compatibility)** - Managing BC version requirements
- **[Specialists System](Specialists-System)** - Understanding built-in AI personas

---

*Ready to learn about specialists? Continue to [Specialists System](Specialists-System) to understand the built-in AI personas.*