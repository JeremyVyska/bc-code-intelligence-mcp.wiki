# Knowledge System

The BC Knowledge Base contains 87+ atomic topics across 24+ specialized domains, providing comprehensive coverage of Business Central development, optimization, and best practices. Each topic is designed to be focused, actionable, and version-aware.

## 📚 Knowledge Domains Overview

### 🚀 Performance & Optimization
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **Performance** | 12+ topics | Query optimization, SIFT technology, database performance |
| **Concurrency** | 5+ topics | Multi-user scenarios, locking, transaction handling |
| **Data Safety** | 8+ topics | Data integrity, validation, backup strategies |

**Key Topics:**
- SIFT Technology Fundamentals
- Query Performance Patterns  
- SetLoadFields Optimization
- FlowField Performance Best Practices
- Batch Processing Patterns

### 🏗️ Architecture & Design
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **Architecture** | 10+ topics | System design, scalability patterns, integration architecture |
| **Data Architecture** | 8+ topics | Table design, relationships, data modeling |
| **Data Modeling** | 6+ topics | Entity relationships, normalization, BC-specific patterns |

**Key Topics:**
- BC Architecture Patterns
- Table Design Best Practices
- Integration Architecture Guidelines
- Scalability Design Principles
- Microservice Patterns in BC

### 🔌 APIs & Integration
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **API Design** | 9+ topics | REST/OData patterns, endpoint design, versioning |
| **Deployment** | 7+ topics | DevOps, environment management, CI/CD |

**Key Topics:**
- OData API Best Practices
- REST Endpoint Design
- API Versioning Strategies
- Authentication Patterns
- Integration Testing Approaches

### 🛡️ Security & Compliance
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **Security** | 6+ topics | Authentication, authorization, data protection |
| **Error Prevention** | 5+ topics | Defensive programming, validation patterns |
| **Error Handling** | 4+ topics | Exception management, user experience |

**Key Topics:**
- BC Security Best Practices
- Role-Based Access Control
- Data Classification Patterns
- Input Validation Strategies
- Error Recovery Patterns

### 💻 Code Quality & Standards
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **Code Quality** | 8+ topics | Maintainability, readability, testing |
| **Code Style** | 6+ topics | Formatting, naming conventions, organization |
| **Code Formatting** | 4+ topics | Consistent code presentation |
| **Best Practices** | 10+ topics | General development guidelines |

**Key Topics:**
- AL Coding Standards
- Code Review Checklists
- Refactoring Patterns
- Testing Best Practices
- Documentation Guidelines

### 🔧 Development & Tools
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **Development Tools** | 5+ topics | IDE setup, debugging, profiling |
| **Debugging** | 7+ topics | Troubleshooting techniques, diagnostic tools |
| **Documentation** | 4+ topics | Technical writing, API documentation |

**Key Topics:**
- VS Code BC Development Setup
- Debugging Techniques
- Performance Profiling
- Technical Documentation Standards
- Code Generation Tools

### 📖 Language & Fundamentals  
| Domain | Topics | Focus Area |
|--------|--------|------------|
| **Language Fundamentals** | 6+ topics | Core AL concepts, language features |
| **Language Syntax** | 5+ topics | AL syntax patterns, language constructs |

**Key Topics:**
- AL Language Fundamentals
- Advanced AL Patterns
- Event-Driven Programming
- Interface Design Patterns
- Generic Programming in AL

## 🎯 Topic Structure and Quality

### Atomic Topic Design
Each knowledge topic follows a consistent, focused structure:

```markdown
---
title: "Topic Title"
domain: "performance"  
bc_versions: "14+"
difficulty: "intermediate"
tags: ["optimization", "database", "performance"]
related_topics: ["topic-id-1", "topic-id-2"]
---

# Topic Title

## Overview
Brief description and when to use this pattern.

## Business Central Context  
BC-specific considerations and platform integration.

## Implementation
Step-by-step guidance with AL code examples.

## Best Practices
Proven patterns and recommendations.

## Anti-Patterns
What to avoid and why.

## Version Considerations
BC version compatibility and evolution.

## Related Topics
Links to complementary knowledge.
```

### Quality Standards
Every topic maintains:
- ✅ **BC Version Awareness**: Clear compatibility ranges
- ✅ **Practical Examples**: Real AL code samples
- ✅ **Context Sensitivity**: When and why to apply
- ✅ **Cross-References**: Links to related topics
- ✅ **Measurable Outcomes**: Expected benefits and results

## 🔍 Knowledge Discovery Patterns

### By Domain
```typescript
// Find all performance topics
find_bc_topics({ domain: "performance" })

// Security-focused knowledge
find_bc_topics({ domain: "security", difficulty: "advanced" })
```

### By BC Version
```typescript
// Modern BC features (v20+)
find_bc_topics({ bc_version: "20+", tags: ["new-features"] })

// Legacy compatibility patterns
find_bc_topics({ bc_version: "14..19", domain: "migration" })
```

### By Use Case
```typescript
// API development knowledge
find_bc_topics({ 
  tags: ["api", "integration"], 
  code_context: "building REST endpoints" 
})

// Performance optimization
find_bc_topics({
  code_context: "slow report performance",
  domain: "performance"
})
```

### By Difficulty Level
```typescript
// Beginner-friendly topics
find_bc_topics({ difficulty: "beginner", domain: "best-practices" })

// Expert-level patterns
find_bc_topics({ difficulty: "expert", tags: ["advanced"] })
```

## 🏷️ Tagging System

### Performance Tags
- `optimization` - Performance improvement patterns
- `sift` - SIFT technology related
- `query-optimization` - Database query improvements
- `memory-management` - Memory usage patterns
- `scalability` - High-volume scenarios

### Architecture Tags  
- `design-patterns` - Architectural patterns
- `integration` - System integration approaches
- `microservices` - Service-oriented patterns
- `event-driven` - Event-based architectures
- `data-modeling` - Data structure design

### Development Tags
- `al-language` - AL language features
- `debugging` - Troubleshooting techniques
- `testing` - Quality assurance patterns
- `devops` - Development operations
- `tooling` - Development tools and setup

### BC Platform Tags
- `flowfields` - FlowField-specific patterns
- `reports` - Report development
- `pages` - Page development  
- `codeunits` - Business logic patterns
- `tables` - Data structure patterns

## 📊 Knowledge Metrics and Quality

### Topic Completeness
- **Coverage Score**: Comprehensive treatment of subject
- **Example Quality**: Practical, working code samples
- **Cross-Reference Density**: Links to related knowledge
- **Version Currency**: Up-to-date with latest BC versions

### Usage Analytics
- **Popularity**: Most frequently accessed topics
- **Effectiveness**: Topics that solve real problems
- **Currency**: Recently updated or validated topics
- **Community Feedback**: User ratings and contributions

### Domain Health
```typescript
// Example domain health metrics
{
  "performance": {
    "topic_count": 12,
    "coverage_score": 0.92,
    "avg_difficulty": "intermediate",
    "bc_version_coverage": "14+",
    "last_updated": "2025-01-15",
    "related_domains": ["data-architecture", "api-design"]
  }
}
```

## 🔄 Knowledge Evolution

### Continuous Updates
- **BC Version Tracking**: Knowledge evolves with platform updates
- **Pattern Validation**: Regular validation against current best practices
- **Community Contributions**: Integration of proven field patterns
- **Anti-Pattern Detection**: Identification and documentation of problem patterns

### Version-Aware Content
```yaml
# Example version evolution
---
title: "SIFT Technology Patterns"
bc_versions: "14+"
version_history:
  - version: "14-19"
    notes: "Classic SIFT implementation"
  - version: "20+"
    notes: "Enhanced SIFT with improved performance"
    breaking_changes: ["SIFT key syntax updates"]
  - version: "23+"
    notes: "New SIFT optimization features"
    new_features: ["Automatic SIFT suggestion"]
---
```

### Deprecation Management
```yaml
---
title: "Legacy Pattern - Classic Report Design"
bc_versions: "14..19"
deprecation:
  deprecated_in: "20"
  replacement: "modern-report-patterns"
  migration_guide: "report-modernization-guide"
  end_of_life: "25"
---
```

## 🎨 Knowledge Customization

### Layer Override System
Organizations can customize knowledge at multiple levels:

```
Project Layer (Priority 100):
├── domains/performance/our-sift-rules.md
└── domains/security/company-auth-patterns.md

Company Layer (Priority 20):  
├── domains/api-design/corporate-standards.md
└── domains/deployment/our-devops-process.md

Embedded Layer (Priority 0):
└── Complete default knowledge base
```

### Override Examples

#### Company-Specific Performance Rules
```yaml
# Company override: performance/sift-disabled.md
---
title: "SIFT Technology - Disabled"
overrides: ["performance/sift-*.md"]
bc_versions: "14+"
---

# SIFT Technology - Company Policy

⚠️ **SIFT is disabled in our BC environment** due to database performance constraints.

## Alternative Patterns
- Manual aggregation with optimized loops
- Temporary tables for complex calculations
- Query objects for reporting scenarios
```

#### Team-Specific API Standards
```yaml
# Team override: api-design/team-conventions.md  
---
title: "Team API Conventions"
overrides: ["api-design/rest-conventions.md"]
sections_override: ["naming", "authentication"]
---

# Team API Design Standards

## Naming Conventions (Team-Specific)
- All endpoints must use kebab-case
- Version prefix: /api/v2/
- Resource naming: plural nouns

## Authentication (Team-Specific)  
- OAuth 2.0 with PKCE required
- JWT tokens with 15-minute expiry
- Refresh token rotation mandatory
```

## 🔍 Knowledge Validation

### Quality Assurance
- **Syntax Validation**: AL code samples compile successfully  
- **BC Version Testing**: Patterns validated against target versions
- **Cross-Reference Integrity**: All topic links resolve correctly
- **Content Freshness**: Regular review and update cycles

### Automated Checks
```typescript
interface KnowledgeValidation {
  syntax_check: boolean;        // AL code compiles
  version_compatibility: boolean; // BC version requirements met
  cross_references: boolean;    // All links valid
  completeness_score: number;   // Content completeness (0-1)
  freshness_score: number;      // How current is content (0-1)
}
```

## 🔗 Integration with MCP Tools

### Discovery Integration
```typescript
// Find topics by semantic similarity
find_bc_topics({
  code_context: "I have a slow report that processes customer data",
  domain: "performance"
});
// Returns: SIFT optimization, query patterns, report performance topics
```

### Analysis Integration  
```typescript
// Analyze code and get relevant knowledge
analyze_code_patterns({
  code_snippet: reportCode,
  analysis_type: "performance"
});
// Automatically suggests relevant topics based on code patterns
```

### Methodology Integration
```typescript
// Load systematic approach based on knowledge domains
load_methodology({
  user_request: "optimize database performance"
});
// Uses performance domain knowledge to structure methodology
```

## 📈 Future Knowledge Expansion

### Planned Domains
- **AI Integration**: BC Copilot development patterns
- **Cloud Optimization**: BC SaaS-specific optimizations  
- **Mobile Development**: BC mobile app patterns
- **Power Platform**: Integration with Power Apps/Automate
- **Advanced Analytics**: Business Intelligence patterns

### Community Contributions
- **Pattern Submission**: Community-validated patterns
- **Use Case Studies**: Real-world implementation examples
- **Regional Variations**: Localization-specific patterns
- **Industry Specializations**: Vertical-specific knowledge

## 🔗 Related Documentation

- **[MCP Tools Reference](MCP-Tools-Reference)** - Tools for accessing knowledge
- **[Layer System Overview](Layer-System-Overview)** - Knowledge customization system
- **[Knowledge Overrides](Knowledge-Overrides)** - Creating custom content
- **[Version Compatibility](Version-Compatibility)** - BC version management

---

*Explore the full knowledge system using the [MCP Tools Reference](MCP-Tools-Reference) to discover and access the 87+ topics across these domains.*