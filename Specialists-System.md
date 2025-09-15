# Specialists System

The BC Knowledge Base MCP Server includes AI specialists - domain-focused personas that provide contextual expertise with filtered knowledge access and behavioral constraints. Think of them as expert colleagues with deep knowledge in specific BC areas.

## 🤖 What Are BC Specialists?

Specialists are **AI personas** that:
- ✅ **Focus on specific domains** (performance, security, architecture)
- ✅ **Filter knowledge** to their area of expertise  
- ✅ **Apply behavioral constraints** (analysis-only vs implementation)
- ✅ **Provide contextual guidance** based on BC version and scenario
- ✅ **Integrate with methodologies** for systematic workflows
- ✅ **Can be customized** at company/team level through layer overrides

## 🧠 Available Specialists

### Performance & Optimization Specialists

#### BC Performance Analyst
**Focus**: Performance optimization, query analysis, database efficiency

```typescript
{
  "id": "bc-performance-analyst",
  "domain_focus": ["performance", "optimization", "database"],
  "capabilities": [
    "analyze_performance_bottlenecks",
    "suggest_optimizations",
    "estimate_impact",
    "validate_solutions"
  ],
  "restrictions": [
    "cannot_modify_code_directly",
    "must_provide_bc_version_context"
  ]
}
```

**When to use**: Slow reports, database performance issues, optimization planning

**Example activation**:
```
Ask: "Activate BC Performance Analyst to help optimize this slow customer report"
```

#### SIFT Optimization Expert  
**Focus**: SIFT technology, FlowField optimization, aggregation patterns

**When to use**: FlowField performance, aggregation optimization, SIFT key design

### Architecture & Design Specialists

#### BC Architecture Reviewer
**Focus**: System design, integration patterns, scalability

```typescript
{
  "id": "bc-architecture-reviewer", 
  "domain_focus": ["architecture", "integration", "scalability"],
  "behavioral_constraints": [
    "Focus on architectural decisions and patterns",
    "Consider long-term maintainability",
    "Evaluate scalability implications"
  ]
}
```

**When to use**: Architecture reviews, integration planning, system design validation

#### BC Data Architect
**Focus**: Table design, relationships, data modeling

**When to use**: Database design, entity relationships, data structure optimization

### Security & Compliance Specialists

#### BC Security Auditor
**Focus**: Authentication, authorization, data protection, compliance

```typescript
{
  "id": "bc-security-auditor",
  "domain_focus": ["security", "compliance", "data-protection"],
  "restrictions": [
    "cannot_implement_changes_directly",
    "must_explain_security_implications",
    "always_consider_compliance_requirements"
  ]
}
```

**When to use**: Security reviews, compliance validation, authentication design

### Development & Quality Specialists

#### BC Debugger Specialist
**Focus**: Analysis and investigation only - no code modifications

```typescript
{
  "id": "bc-debugger-specialist",
  "type": "analyst",
  "restrictions": [
    "analysis_and_diagnosis_only",
    "cannot_modify_code_directly", 
    "must_explain_reasoning_thoroughly"
  ]
}
```

**When to use**: Troubleshooting issues, understanding behavior, root cause analysis

#### BC Integration Expert
**Focus**: API design, external systems, data exchange

**When to use**: API development, third-party integrations, web service design

## 🎯 Using Specialists Effectively

### Activation Patterns

#### Simple Activation
```
Ask: "List available BC specialists"
Ask: "Activate BC Performance Analyst"
```

#### Context-Aware Activation
```
Ask: "Activate BC Performance Analyst for BC 23.1 to optimize this report: [code]"
```

#### Task-Specific Activation
```
Ask: "I need help with API security - which specialist should I use?"
Ask: "Activate BC Security Auditor to review authentication patterns"
```

### Specialist Workflows

#### Performance Analysis Workflow
```
1. Ask: "Activate BC Performance Analyst"
2. Ask: "Analyze this code for performance issues: [paste AL code]"
3. Ask: "What SIFT optimizations apply here?"
4. Ask: "Estimate the performance impact of these changes"
5. Ask: "Generate optimization workflow for implementation"
```

#### Architecture Review Workflow
```
1. Ask: "Activate BC Architecture Reviewer"
2. Ask: "Review this integration design: [paste architecture]" 
3. Ask: "What scalability concerns should I consider?"
4. Ask: "Suggest improvements for maintainability"
5. Ask: "Validate against BC best practices"
```

#### Security Audit Workflow
```
1. Ask: "Activate BC Security Auditor"
2. Ask: "Review this API design for security issues: [paste spec]"
3. Ask: "What authentication patterns are recommended?"
4. Ask: "Check compliance with data protection requirements"
5. Ask: "Document security recommendations"
```

## 🔧 Specialist Capabilities and Constraints

### Capability Types

#### Analysis Capabilities
- **Code Analysis**: Review AL code for patterns and issues
- **Performance Assessment**: Identify bottlenecks and optimization opportunities
- **Architecture Evaluation**: Assess design decisions and scalability
- **Security Review**: Validate authentication and authorization patterns

#### Guidance Capabilities  
- **Best Practice Recommendations**: Suggest proven BC patterns
- **Pattern Suggestions**: Recommend appropriate design patterns
- **Optimization Strategies**: Provide systematic improvement approaches
- **Implementation Planning**: Structure work into actionable phases

#### Validation Capabilities
- **Compatibility Checking**: Validate BC version compatibility
- **Standards Compliance**: Check against organizational standards
- **Pattern Validation**: Verify implementation against best practices
- **Impact Assessment**: Estimate effects of proposed changes

### Behavioral Constraints

#### Analysis-Only Specialists
```typescript
{
  "restrictions": [
    "cannot_modify_code_directly",
    "cannot_suggest_direct_implementation", 
    "must_explain_reasoning_thoroughly"
  ]
}
```

**Examples**: BC Debugger Specialist, Security Auditor

#### Implementation-Aware Specialists  
```typescript
{
  "capabilities": [
    "suggest_code_changes",
    "provide_implementation_guidance",
    "generate_code_examples"
  ],
  "restrictions": [
    "requires_user_confirmation_for_changes",
    "must_explain_implementation_impact"
  ]
}
```

**Examples**: Performance Analyst, Architecture Reviewer

#### Domain-Constrained Specialists
```typescript
{
  "knowledge_filter": {
    "domains": ["performance", "optimization"],
    "exclude_domains": ["ui-design", "user-experience"],
    "priority_topics": ["sift", "query-optimization"]
  }
}
```

All specialists have domain boundaries and won't venture outside their expertise.

## 🎛️ Specialist Configuration

### View Available Specialists
```typescript
// List all specialists
list_specialists()

// Filter by domain
list_specialists({
  domain: "performance",
  bc_version: "23+"
})

// Filter by task type
list_specialists({
  task_type: "code_analysis"
})
```

### Activate Specialist
```typescript
// Basic activation
activate_specialist({
  specialist_id: "bc-performance-analyst"
})

// Context-aware activation
activate_specialist({
  specialist_id: "bc-performance-analyst",
  task_context: "optimize customer report performance",
  bc_version: "23.1"
})
```

### Check Specialist Status
```
Ask: "Which specialist is currently active?"
Ask: "What are the current specialist's capabilities?"
Ask: "Show specialist knowledge filter and constraints"
```

## 🏢 Company and Team Specialist Customization

### Override Default Specialists

#### Company Performance Analyst Override
```yaml
# Company layer: specialists/company-performance-analyst.md
---
type: "specialist"
name: "Company Performance Analyst"
id: "company-performance-analyst"
overrides: ["specialists/bc-performance-analyst.md"]
domain_focus: ["performance", "optimization", "database"]
behavioral_constraints:
  - "All performance changes require Architecture Board approval"
  - "Must use company performance testing tools"
  - "Follow company performance baseline requirements"
additional_knowledge:
  - "company-performance-standards"
  - "approved-optimization-patterns"
---

# Company Performance Analyst

Enhanced BC performance analyst following our company's mandatory performance review process.

## Company Requirements
1. **Architecture Review**: All changes need architecture team approval
2. **Performance Testing**: Use company-standard profiling tools
3. **Baseline Requirements**: Establish performance metrics before changes
4. **Documentation**: Update performance runbooks

## Approved Patterns
- Use company-approved SIFT patterns only
- Follow database optimization guidelines
- Integrate with company monitoring systems
```

#### Team-Specific Security Auditor
```yaml
# Team layer: specialists/team-security-auditor.md
---
type: "specialist" 
name: "Team Security Auditor"
id: "team-security-auditor"
overrides: ["specialists/bc-security-auditor.md"]
additional_constraints:
  - "Must validate against team security checklist"
  - "Integration with team's security scanning tools required"
  - "Follow team's incident response procedures"
team_specific_knowledge:
  - "team-auth-patterns"
  - "approved-security-libraries"
---
```

### Custom Specialist Creation
```yaml
# Project layer: specialists/project-validator.md
---
type: "specialist"
name: "Project Code Validator"
id: "project-validator"
domain_focus: ["code-quality", "project-standards"]
behavioral_constraints:
  - "Validate against project-specific coding standards"
  - "Check integration with project architecture"
  - "Verify compliance with client requirements"
knowledge_filter:
  domains: ["code-quality", "best-practices", "testing"]
  priority_topics: ["project-patterns", "client-requirements"]
capabilities:
  - "validate_code_standards"
  - "check_project_compliance"
  - "suggest_project_improvements"
---

# Project Code Validator

Custom specialist for validating code against this project's specific requirements and client standards.

## Project Standards
- Client-specific naming conventions
- Required error handling patterns  
- Mandatory documentation requirements
- Performance baselines for client environment

## Validation Process
1. Check code against project style guide
2. Validate error handling completeness
3. Verify documentation standards
4. Assess client environment compatibility
```

## 🔄 Specialist Integration with Methodologies

### Methodology-Aware Specialists
Specialists integrate with systematic methodologies:

```typescript
{
  "methodology_integration": {
    "preferred_phases": ["analysis", "performance"],
    "workflow_role": "technical_specialist",
    "phase_transitions": {
      "analysis_complete": "suggest_optimization_phase",
      "optimization_ready": "provide_implementation_guidance"
    }
  }
}
```

### Workflow Integration Example
```
1. Ask: "Load performance optimization methodology"
2. Ask: "Activate BC Performance Analyst"
3. Methodology guides to analysis phase
4. Specialist provides phase-appropriate guidance
5. Methodology validates completion before next phase
6. Specialist transitions to implementation guidance
```

## 🎨 Specialist Personas and Communication Styles

### Technical and Precise (Performance Analyst)
- Evidence-based recommendations
- Quantifiable performance improvements
- BC platform-specific optimizations
- Clear before/after impact estimates

### Analytical and Thorough (Debugger Specialist)  
- Deep investigation focus
- Step-by-step analysis reasoning
- Multiple hypothesis consideration
- Detailed explanation of findings

### Security-Focused (Security Auditor)
- Risk-based thinking
- Compliance-first approach
- Defense-in-depth strategies
- Clear security implications

### Design-Oriented (Architecture Reviewer)
- Long-term perspective
- Scalability considerations
- Integration impact analysis
- Maintainability focus

## 🔍 Specialist Quality and Validation

### Specialist Effectiveness Metrics
- **Domain Coherence**: How well specialist stays in domain
- **Constraint Adherence**: Following behavioral restrictions
- **Knowledge Relevance**: Quality of filtered knowledge access
- **User Satisfaction**: Effectiveness in solving problems

### Validation Patterns
```typescript
// Check specialist domain adherence
if (user_request.domain !== specialist.domain_focus) {
  suggest_alternative_specialist();
}

// Validate capability boundaries
if (requested_action in specialist.restrictions) {
  explain_constraint_and_suggest_alternative();
}

// Ensure knowledge filter effectiveness
filter_knowledge_to_specialist_domain();
```

## 🚀 Advanced Specialist Usage

### Multi-Specialist Collaboration
```
1. Ask: "Activate BC Performance Analyst for initial analysis"
2. [Performance analysis complete]
3. Ask: "Switch to BC Architecture Reviewer for design validation"  
4. [Architecture review complete]
5. Ask: "Activate BC Security Auditor for security review"
```

### Specialist Handoff Patterns
```
Ask: "Performance Analyst: hand off findings to Architecture Reviewer"
Ask: "Architecture Reviewer: incorporate security requirements from Security Auditor"
```

### Context Preservation
```
Ask: "Summarize current analysis for handoff to next specialist"
Ask: "What context should I provide to the Architecture Reviewer?"
```

## 🔗 MCP Tool Integration

### Specialist Management Tools
```typescript
// List specialists by capability
list_specialists({
  domain: "performance",
  task_type: "analysis"
})

// Activate with context
activate_specialist({
  specialist_id: "bc-performance-analyst",
  task_context: "analyze slow report performance",
  bc_version: "23.1"
})

// Check active specialist
get_active_specialist()

// Deactivate specialist
deactivate_specialist()
```

### Knowledge Filtering
Once a specialist is active, all knowledge queries are filtered:
- `find_bc_topics()` returns domain-relevant topics
- `get_topic_content()` prioritizes specialist's focus areas  
- `analyze_code_patterns()` applies specialist's analytical lens

## 🔗 Related Documentation

- **[MCP Tools Reference](MCP-Tools-Reference)** - Technical tool documentation
- **[Knowledge System](Knowledge-System)** - Understanding knowledge domains
- **[Methodology Framework](Methodology-Framework)** - Systematic workflows
- **[Knowledge Overrides](Knowledge-Overrides)** - Customizing specialists

---

*Ready to work with AI specialists? Start with [MCP Tools Reference](MCP-Tools-Reference) to learn the `list_specialists` and `activate_specialist` tools.*