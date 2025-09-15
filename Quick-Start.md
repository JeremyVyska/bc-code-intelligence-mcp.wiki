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

## 🛠️ Essential MCP Tools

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

## 🔗 What's Next?

Now that you're familiar with the basics:

1. **[MCP Tools Reference](MCP-Tools-Reference)** - Master all available tools
2. **[Knowledge System](Knowledge-System)** - Understand the knowledge domains
3. **[Configuration Layers](Configuration-Layers)** - Customize for your environment
4. **[Specialists System](Specialists-System)** - Use AI personas effectively
5. **[Methodology Framework](Methodology-Framework)** - Master systematic workflows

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