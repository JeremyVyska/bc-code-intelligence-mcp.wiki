# Quick Start Guide

Get productive with the BC Knowledge Base MCP Server in just 10 minutes! This guide walks you through the essential features and common workflows.

## 🎯 Your First 10 Minutes

### Step 1: Verify Installation (1 minute)

Open your MCP-compatible AI tool and verify the connection:

```
Ask: "List available BC topics about performance"
```

Expected response should include topics like:
- SIFT Technology Optimization
- Query Performance Patterns
- Database Access Best Practices

### Step 2: Explore Knowledge Domains (2 minutes)

Discover what knowledge is available:

```
Ask: "What BC knowledge domains are available?"
```

You'll see many domains such as:
- **Performance**: Optimization patterns and anti-patterns
- **API Design**: REST/OData best practices
- **Data Architecture**: Table design and relationships
- **Security**: Authentication and authorization
- **Architecture**: System design patterns

### Step 3: Get Context-Aware Help (3 minutes)

The MCP server understands your BC version context:

```
Ask: "What SIFT optimizations are available for BC 23?"
```

Try version-specific queries:
```
Ask: "Show me OData v4 features for BC 22 and later"
```

### Step 4: Use AI Specialists (2 minutes)

Activate domain-focused specialists:

```
Ask: "List available BC specialists"
```

Then activate one:
```
Ask: "Activate the BC Performance Analyst specialist"
```

### Step 5: Try Systematic Analysis (2 minutes)

Use methodology-driven workflows:

```
Ask: "Start a systematic performance analysis of my BC code"
```

The system will guide you through proven methodologies with step-by-step instructions.

## � **NEW in v1.0.0: Workflow Orchestration**

**Experience revolutionary workflow orchestration in just 5 minutes!**

### ⚡ Instant Workflow Discovery

In any MCP-compatible client, workflows appear automatically as **discoverable prompts**:

```
# Your client will show these workflow prompts:
- workflow_code_optimization
- workflow_architecture_review  
- workflow_security_audit
- workflow_performance_analysis
- workflow_integration_design
- workflow_upgrade_planning
- workflow_testing_strategy
- workflow_new_developer_onboarding
- workflow_pure_review
```

### 🚀 Start Your First Workflow (2 minutes)

**Try a Code Optimization Workflow:**

1. **Discover Workflow**: Look for `workflow_code_optimization` in your prompts
2. **Initiate**: Click or type the workflow prompt
3. **Provide Context**: 
   ```
   code_location: "src/CustomerExtension.al"
   bc_version: "23.1"
   ```

**Example Result**: 
```
# Code Optimization - Alex (Architect)

Welcome to the systematic BC code optimization workflow. I'm Alex, your solution architect guide.

## Architecture Analysis Phase
Let's start by analyzing the architectural impact of your CustomerExtension.al file...

### Current Context
- Code: src/CustomerExtension.al  
- BC Version: 23.1
- Workflow: Code Optimization Pipeline

### Next Steps
1. Review extension architecture for SIFT compliance
2. Analyze table relationships and data flow
3. Identify performance optimization opportunities

Would you like me to proceed with the architectural analysis?
```

### 👥 Meet Your AI Specialists (1 minute)

Each workflow involves **multiple specialist consultations**:

```
Ask: "Get specialist roster"
```

**Meet the Team:**
- **Alex (Architect)** - Solution design & patterns
- **Dean (Performance)** - SIFT analysis & optimization  
- **Sam (Developer)** - AL coding & implementation
- **Eva (Errors)** - Exception handling & testing
- **Roger (Reviewer)** - Code quality & maintainability
- **Seth (Security)** - Security analysis & compliance
- **Quinn (Tester)** - Testing strategies & validation
- **And 7 more specialists** covering every BC domain!

### 📊 Track Workflow Progress (1 minute)

**Check Your Workflow Status:**
```
Ask: "Get workflow status for workflow-abc123"
```

**Example Response:**
```json
{
  "workflow_id": "workflow-abc123",
  "type": "code-optimization", 
  "current_phase": 2,
  "total_phases": 6,
  "progress_percentage": 33,
  "current_specialist": "Dean (Performance)",
  "next_specialist": "Sam (Developer)",
  "constitutional_gates": {
    "extensibility_compliance": true,
    "performance_consideration": false,  // ← Still working on this
    "test_coverage_planned": false
  }
}
```

### ⚡ Advance Through Phases (1 minute)

**Complete a Phase and Move Forward:**
```
Ask: "Advance workflow workflow-abc123"
```

**With Phase Results:**
```
advance_workflow({
  workflow_id: "workflow-abc123",
  phase_results: "Identified 3 SIFT violations. Customer lookup needs table keys. Recommended SetLoadFields optimization.",
  specialist_notes: "Consider implementing SIFT compliance in next phase"
})
```

The workflow automatically moves to the next specialist with context preserved!

## �🛠️ Essential MCP Tools

### Knowledge Discovery Tools

#### `find_bc_topics`
Find knowledge by domain, tags, or keywords:

```
# Performance-related topics
find_bc_topics(query="performance optimization", domain="performance")

# API design patterns
find_bc_topics(tags=["api", "rest"], bc_version="23+")

# Security best practices
find_bc_topics(domain="security", difficulty="intermediate")
```

#### `get_topic_content`
Get detailed content for specific topics:

```
# Get SIFT optimization guide
get_topic_content(topic_id="sift-technology-fundamentals")

# Include code samples
get_topic_content(topic_id="query-optimization-patterns", include_samples=true)
```

### Analysis Tools

#### `analyze_code_patterns`
Analyze AL code for issues and opportunities:

```
# Performance analysis
analyze_code_patterns(
  code_snippet="table 50100 CustomerAnalysis...",
  analysis_type="performance",
  bc_version="23.1"
)

# Architecture review
analyze_code_patterns(
  code_snippet="codeunit 50100 ProcessingEngine...",
  analysis_type="architecture"
)
```

### 🔄 **NEW: Workflow Orchestration Tools**

#### **MCP Prompts (Workflow Discovery)**
The easiest way to start workflows - they appear automatically in your client:

```
# Start workflows directly through prompts:
workflow_code_optimization({
  code_location: "src/MyExtension.al",
  bc_version: "23.1"
})

workflow_architecture_review({
  scope: "Complete sales module review"
})

workflow_security_audit({
  audit_scope: "Permission sets and data access"
})
```

#### `advance_workflow`
Progress your workflow to the next specialist phase:

```
# Complete current phase and advance
advance_workflow({
  workflow_id: "workflow-abc123",
  phase_results: "Completed performance analysis. Found 3 optimization opportunities.",
  specialist_notes: "Recommend focusing on query optimization first"
})
```

#### `get_workflow_status`
Check workflow progress and current specialist:

```
# Get complete workflow state
get_workflow_status({
  workflow_id: "workflow-abc123"
})

# Response shows current phase, specialist, progress %, constitutional gates
```

#### `get_workflow_guidance`
Get detailed guidance for your current workflow phase:

```
# Get specialist guidance for current phase
get_workflow_guidance({
  workflow_id: "workflow-abc123",
  detailed_context: "Working on Customer table extension with external API integration"
})
```

### Methodology Tools

#### `load_methodology`
Start systematic analysis workflows:

```
# Performance optimization workflow
load_methodology(user_request="optimize slow BC report performance")

# Architecture review workflow
load_methodology(user_request="review BC integration architecture")
```

#### `get_optimization_workflow`
Get step-by-step optimization guidance:

```
get_optimization_workflow(
  scenario="slow report with large dataset",
  target_performance="sub-5 second response"
)
```

## 🎬 Common Scenarios

### Scenario 1: Performance Optimization

**Goal**: Optimize a slow BC report

```
1. Ask: "Load performance optimization methodology"
2. Ask: "Analyze this report code for performance issues: [paste code]"
3. Ask: "Get optimization workflow for slow report with large dataset"
4. Ask: "What SIFT optimizations apply to this scenario?"
```

### Scenario 2: Code Review

**Goal**: Review AL code quality and best practices

```
1. Ask: "Activate BC Architecture Reviewer specialist"
2. Ask: "Analyze this codeunit for best practices: [paste code]"
3. Ask: "What BC 23 patterns should I consider?"
4. Ask: "Validate this approach against BC conventions"
```

### Scenario 3: API Design

**Goal**: Design BC API endpoints

```
1. Ask: "Find topics about OData API design"
2. Ask: "What are BC API security best practices?"
3. Ask: "Show me REST endpoint patterns for BC 22+"
4. Ask: "Analyze this API design: [paste specification]"
```

### Scenario 4: Troubleshooting

**Goal**: Debug BC performance issues

```
1. Ask: "Activate BC Debugger Specialist"
2. Ask: "What could cause slow page loading in BC?"
3. Ask: "Analyze this query pattern: [paste AL code]"
4. Ask: "Start systematic analysis phase for performance debugging"
```

## 🎛️ Configuration Quick Wins

### Set Your BC Version

Create `.bcbp-config.json`:

```json
{
  "version_context": {
    "current_version": "23.1"
  }
}
```

Or use environment variable:
```bash
export BC_VERSION="23.1"
```

### Enable Project Overrides

Create `./bcbp-overrides/` directory:

```
bcbp-overrides/
├── domains/
│   └── performance/
│       └── our-sift-rules.md
└── specialists/
    └── company-reviewer.md
```

### Add Company Knowledge

Reference your company's BC knowledge:

```json
{
  "layers": [
    {
      "name": "embedded",
      "priority": 0
    },
    {
      "name": "company",
      "priority": 20,
      "source": {
        "type": "git",
        "location": "https://github.com/company/bc-knowledge"
      }
    }
  ]
}
```

## 💡 Pro Tips

### 🎯 Effective Prompting

**✅ Good prompts:**
- "Analyze this AL code for BC 23 performance issues"
- "What SIFT patterns apply to high-volume tables?"
- "Review this API design for security best practices"

**❌ Avoid vague prompts:**
- "Help with BC"
- "Fix my code"
- "What should I do?"

### 🔍 Leverage Specialists

- Use **Performance Analyst** for optimization work
- Use **Architecture Reviewer** for design decisions  
- Use **Security Auditor** for compliance reviews
- Use **Debugger Specialist** for investigation-only tasks

### 📋 Systematic Workflows

- Start with **methodology loading** for complex tasks
- Follow **phase-by-phase** guidance
- Use **validation tools** to check completeness
- **Document findings** as you progress

### 🔄 Version Awareness

- Always specify your BC version for accurate guidance
- Check **version compatibility** for new patterns
- Use **migration guides** when upgrading
- Consider **deprecation warnings** for future planning

## 🚀 Advanced Quick Starts

### For Development Teams

```json
{
  "team_config": {
    "layers": ["embedded", "company", "team", "project"],
    "specialists": ["performance-analyst", "security-auditor"],
    "methodologies": ["code-review", "performance-optimization"],
    "version_enforcement": "strict"
  }
}
```

### For Consultants

```json
{
  "consultant_config": {
    "layers": ["embedded", "personal-library", "client-standards"],
    "knowledge_priority": "flexibility",
    "methodology_enforcement": "guided"
  }
}
```

### For ISVs

```json
{
  "isv_config": {
    "layers": ["embedded", "isv-patterns", "product-specific"],
    "bc_versions": "18+",
    "compliance_mode": "strict"
  }
}
```

## 🎯 **Common Workflow Scenarios**

### **Scenario 1: Code Optimization** ⚡
**When**: Your BC code is running slowly
**Workflow**: `workflow_code_optimization`
**Specialists**: Alex → Dean → Sam → Eva → Roger
**Outcome**: Optimized code with SIFT compliance

```
1. workflow_code_optimization({ code_location: "src/SlowReport.al" })
2. Alex analyzes architecture impact
3. Dean identifies SIFT violations  
4. Sam recommends coding improvements
5. Eva adds error handling
6. Roger validates maintainability
```

### **Scenario 2: New Developer Onboarding** 👨‍💻
**When**: New team member joins BC development
**Workflow**: `workflow_new_developer_onboarding` *(Fixed in v1.0.1)*
**Specialists**: Maya → Sam → Alex → Dean → Quinn → Roger  
**Outcome**: Structured 6-phase learning path with BC fundamentals through code review

```
workflow_new_developer_onboarding({
  experience_level: "intermediate",
  focus_area: "development"
})
```
*Note: This workflow had routing issues in v1.0.0 - fully resolved in v1.0.1*

### **Scenario 3: Pre-Production Review** 🔍
**When**: Need comprehensive solution analysis before deployment
**Workflow**: `workflow_pure_review`
**Specialists**: All specialists (review-only mode)
**Outcome**: Complete assessment without code changes

```
workflow_pure_review({
  review_target: "Complete sales module",
  review_depth: "comprehensive"
})
```

### **Scenario 4: Security Compliance** 🔒
**When**: Preparing for security audit or compliance review
**Workflow**: `workflow_security_audit`
**Specialists**: Seth → Alex → Sam → Quinn
**Outcome**: Security-compliant solution with documentation

```
workflow_security_audit({
  audit_scope: "Permission sets, data access, API security"
})
```

### **Scenario 5: BC Version Upgrade** 🚀
**When**: Planning migration to newer BC version
**Workflow**: `workflow_upgrade_planning`
**Specialists**: Logan → Alex → Dean → Seth
**Outcome**: Risk-assessed upgrade plan with migration strategy

```
workflow_upgrade_planning({
  current_version: "20.4",
  target_version: "23.1"
})
```

## 🔗 What's Next?

**Master Workflow Orchestration:**

1. **[Specialists System](Specialists-System)** - Meet all 14 specialists and their expertise
2. **[Methodology Framework](Methodology-Framework)** - Understand constitutional gates and validation
3. **[Common Scenarios](Common-Scenarios)** - Explore real-world workflow examples
4. **[Best Practices](Best-Practices)** - Maximize workflow effectiveness

**Explore Advanced Features:**

5. **[MCP Tools Reference](MCP-Tools-Reference)** - Master all available tools and prompts
6. **[Knowledge System](Knowledge-System)** - Understand the BC knowledge domains
7. **[Configuration Layers](Configuration-Layers)** - Customize for your environment
8. **[Architecture Deep Dive](Architecture-Deep-Dive)** - Understand the workflow orchestration engine

## 📞 Getting Help

**Quick questions?** Ask directly in your AI tool:
```
Ask: "How do I configure BC version context?"
Ask: "What specialists are available for API design?"
Ask: "Show me the systematic analysis methodology"
```

**Need deeper help?**
- [Troubleshooting Guide](Troubleshooting)
- [Community Discussions](https://github.com/your-org/bc-knowledgebase-mcp/discussions)
- [GitHub Issues](https://github.com/your-org/bc-knowledgebase-mcp/issues)

---

*Ready for more? Continue to [MCP Tools Reference](MCP-Tools-Reference) for comprehensive tool documentation.*