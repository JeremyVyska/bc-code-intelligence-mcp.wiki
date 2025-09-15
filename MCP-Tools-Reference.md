# MCP Tools Reference

Complete reference for all Model Context Protocol tools provided by the BC Knowledge Base MCP Server. These tools give AI assistants intelligent access to Business Central knowledge, analysis capabilities, and systematic methodologies.

## 📋 Quick Reference

| Tool Category | Tools | Purpose |
|---------------|-------|---------|
| **Knowledge Discovery** | `find_bc_topics`, `get_topic_content` | Find and retrieve BC knowledge |
| **Code Analysis** | `analyze_code_patterns` | Analyze AL code for issues and patterns |
| **Methodology** | `load_methodology`, `get_optimization_workflow`, `get_phase_guidance`, `validate_completeness` | Systematic workflows and analysis |
| **Version Management** | `check_version_compatibility` | BC version-aware knowledge filtering |
| **Specialists** | `list_specialists`, `activate_specialist` | Domain-focused AI personas |

## 🔍 Knowledge Discovery Tools

### `find_bc_topics`

**Purpose**: Search and discover BC knowledge topics across all domains and layers.

**Input Parameters**:
```typescript
{
  query?: string;           // Search terms (optional)
  domain?: string;          // Domain filter (e.g., "performance")
  tags?: string[];          // Tag filters (e.g., ["sift", "optimization"])
  difficulty?: string;      // "beginner" | "intermediate" | "advanced" | "expert"
  bc_version?: string;      // BC version filter (e.g., "23+")
  limit?: number;           // Max results (default: 10)
  code_context?: string;    // Semantic search context
}
```

**Example Usage**:
```typescript
// Find performance topics
find_bc_topics({
  domain: "performance",
  difficulty: "intermediate",
  bc_version: "22+"
})

// Search by tags
find_bc_topics({
  tags: ["sift", "query-optimization"],
  limit: 15
})

// Semantic search
find_bc_topics({
  code_context: "slow report with flowfield calculations",
  domain: "performance"
})
```

**Response**:
```typescript
{
  topics: [
    {
      id: "sift-technology-fundamentals",
      title: "SIFT Technology Fundamentals",
      domain: "performance",
      difficulty: "intermediate",
      tags: ["sift", "performance", "database"],
      bc_versions: "14+",
      description: "Core concepts of SIFT technology...",
      source_layer: "embedded",
      has_samples: true
    }
  ],
  total_found: 23,
  search_metadata: {
    layers_searched: ["project", "company", "embedded"],
    version_filtered: true,
    semantic_match_score: 0.87
  }
}
```

### `get_topic_content`

**Purpose**: Retrieve complete content for a specific BC knowledge topic.

**Input Parameters**:
```typescript
{
  topic_id: string;         // Topic identifier (required)
  include_samples?: boolean; // Include code samples (default: true)
}
```

**Example Usage**:
```typescript
// Get SIFT optimization guide
get_topic_content({
  topic_id: "sift-technology-fundamentals",
  include_samples: true
})

// Get content without code samples
get_topic_content({
  topic_id: "api-design-rest-conventions"
})
```

**Response**:
```typescript
{
  topic: {
    id: "sift-technology-fundamentals",
    title: "SIFT Technology Fundamentals",
    content: "# SIFT Technology Fundamentals\n\n...",
    metadata: {
      domain: "performance",
      bc_versions: "14+",
      tags: ["sift", "performance"],
      difficulty: "intermediate",
      last_updated: "2025-01-15",
      source_layer: "embedded"
    },
    code_samples: [
      {
        language: "al",
        title: "Basic SIFT Implementation",
        code: "table 50100 CustomerSIFT..."
      }
    ],
    related_topics: [
      "query-optimization-patterns",
      "database-performance-best-practices"
    ]
  }
}
```

## 🔬 Code Analysis Tools

### `analyze_code_patterns`

**Purpose**: Analyze AL code for performance issues, anti-patterns, best practices, and optimization opportunities.

**Input Parameters**:
```typescript
{
  code_snippet: string;     // AL code to analyze (required)
  analysis_type?: string;   // "performance" | "validation" | "architecture" | "general"
  bc_version?: string;      // BC version context
  suggest_topics?: boolean; // Include related topic suggestions (default: true)
}
```

**Example Usage**:
```typescript
// Performance analysis
analyze_code_patterns({
  code_snippet: `
    table 50100 CustomerAnalysis
    {
        DataClassification = CustomerContent;
        
        fields
        {
            field(1; "Customer No."; Code[20])
            {
                TableRelation = Customer."No.";
            }
            field(2; "Total Sales"; Decimal)
            {
                FieldClass = FlowField;
                CalcFormula = Sum("Sales Line".Amount WHERE("Sell-to Customer No." = FIELD("Customer No.")));
            }
        }
    }
  `,
  analysis_type: "performance",
  bc_version: "23.1"
})

// Architecture review
analyze_code_patterns({
  code_snippet: `
    codeunit 50100 ProcessingEngine
    {
        procedure ProcessCustomers()
        var
            Customer: Record Customer;
        begin
            Customer.SetRange(Blocked, Customer.Blocked::" ");
            if Customer.FindSet() then
                repeat
                    ProcessCustomer(Customer);
                until Customer.Next() = 0;
        end;
    }
  `,
  analysis_type: "architecture"
})
```

**Response**:
```typescript
{
  analysis_results: {
    issues: [
      {
        type: "performance",
        severity: "high",
        line_range: [12, 15],
        description: "FlowField without proper SIFT key support",
        recommendation: "Add SIFT key for Customer No. + Document Type + Document No.",
        related_topics: ["sift-technology-fundamentals", "flowfield-optimization"]
      }
    ],
    opportunities: [
      {
        type: "optimization",
        impact: "medium",
        description: "Consider using SetLoadFields for better performance",
        code_example: "Customer.SetLoadFields(\"No.\", Name, \"Customer Posting Group\");"
      }
    ],
    bc_version_compatibility: {
      compatible: true,
      version_warnings: [],
      modern_alternatives: [
        {
          pattern: "Query objects for complex calculations",
          available_since: "BC 20"
        }
      ]
    }
  },
  suggested_topics: [
    "query-optimization-patterns",
    "setloadfields-best-practices",
    "customer-performance-patterns"
  ]
}
```

## 📋 Methodology Tools

### `load_methodology`

**Purpose**: Load systematic analysis and optimization methodologies based on user intent.

**Input Parameters**:
```typescript
{
  user_request: string;     // Natural language description of goal (required)
  domain?: string;          // Technology domain (default: "business-central")
}
```

**Example Usage**:
```typescript
// Performance optimization workflow
load_methodology({
  user_request: "optimize slow BC report performance"
})

// Architecture review workflow  
load_methodology({
  user_request: "review BC integration architecture for scalability"
})

// Code quality assessment
load_methodology({
  user_request: "assess AL code quality and maintainability"
})
```

**Response**:
```typescript
{
  methodology: {
    name: "Performance Optimization Methodology",
    description: "Systematic approach to identifying and resolving BC performance issues",
    phases: [
      {
        name: "analysis",
        title: "Performance Analysis Phase",
        description: "Identify bottlenecks and performance issues",
        duration_estimate: "2-4 hours",
        deliverables: ["Performance baseline", "Bottleneck analysis", "Issue inventory"]
      },
      {
        name: "optimization",
        title: "Optimization Implementation Phase", 
        description: "Apply performance improvements",
        duration_estimate: "4-8 hours",
        deliverables: ["Optimized code", "Performance improvements", "Validation results"]
      }
    ],
    next_action: {
      phase: "analysis",
      step: "baseline-establishment",
      description: "Establish performance baseline measurements"
    }
  }
}
```

### `get_optimization_workflow`

**Purpose**: Generate step-by-step optimization workflows for specific BC scenarios.

**Input Parameters**:
```typescript
{
  scenario: string;                 // Performance scenario (required)
  target_performance?: string;      // Performance target
  constraints?: string[];           // Technical limitations
  current_approach?: string;        // Current implementation details
}
```

**Example Usage**:
```typescript
// Report optimization workflow
get_optimization_workflow({
  scenario: "slow report with large dataset",
  target_performance: "sub-5 second response time",
  constraints: ["Cannot modify base tables", "Must maintain backward compatibility"],
  current_approach: "Direct table joins with multiple FlowFields"
})
```

**Response**:
```typescript
{
  workflow: {
    title: "Large Dataset Report Optimization",
    estimated_effort: "6-12 hours",
    success_criteria: ["Response time < 5 seconds", "Memory usage optimized", "User experience improved"],
    steps: [
      {
        step: 1,
        title: "Analyze Current Performance",
        description: "Establish baseline and identify bottlenecks",
        actions: [
          "Run performance profiler on current report",
          "Identify slowest queries and operations", 
          "Document current response times"
        ],
        tools_to_use: ["BC performance toolkit", "SQL Server profiler"],
        duration: "1-2 hours"
      },
      {
        step: 2,
        title: "Optimize Data Access Patterns",
        description: "Improve query efficiency and reduce data volume",
        actions: [
          "Implement SetLoadFields for minimal data loading",
          "Add appropriate SIFT keys for FlowField calculations",
          "Consider Query objects for complex aggregations"
        ],
        bc_patterns: ["setloadfields-optimization", "sift-key-design", "query-objects"],
        duration: "3-4 hours"
      }
    ]
  }
}
```

### `get_phase_guidance`

**Purpose**: Get detailed instructions and checklists for specific methodology phases.

**Input Parameters**:
```typescript
{
  phase_name: string;       // Phase identifier (required)
  step?: string;           // Specific step within phase (optional)
}
```

**Example Usage**:
```typescript
// Get analysis phase guidance
get_phase_guidance({
  phase_name: "analysis"
})

// Get specific step guidance
get_phase_guidance({
  phase_name: "performance",
  step: "baseline-establishment"
})
```

### `validate_completeness`

**Purpose**: Check methodology completion against systematic framework and get next actions.

**Input Parameters**:
```typescript
{
  phase: string;                    // Current methodology phase (required)
  completed_items: string[];        // List of completed tasks
}
```

**Example Usage**:
```typescript
validate_completeness({
  phase: "analysis",
  completed_items: [
    "Performance baseline established",
    "Query patterns analyzed", 
    "SIFT key usage reviewed"
  ]
})
```

## 🔄 Version Management Tools

### `check_version_compatibility`

**Purpose**: Check if patterns, practices, or features are compatible with specific BC versions.

**Input Parameters**:
```typescript
{
  topic_id?: string;                // Topic to check (optional)
  feature_name?: string;            // Feature to check (optional)  
  bc_version: string;               // Target BC version (required)
  include_migration_paths?: boolean; // Include upgrade guidance (default: false)
}
```

**Example Usage**:
```typescript
// Check SIFT compatibility
check_version_compatibility({
  topic_id: "sift-technology-fundamentals",
  bc_version: "23.1",
  include_migration_paths: true
})

// Check feature availability
check_version_compatibility({
  feature_name: "OData v4 batch operations",
  bc_version: "21.0"
})
```

## 🤖 Specialist Tools

### `list_specialists`

**Purpose**: List available BC specialists for current context and requirements.

**Input Parameters**:
```typescript
{
  domain?: string;          // Domain filter (optional)
  task_type?: string;       // Type of task (optional)
  bc_version?: string;      // BC version context (optional)
}
```

**Example Usage**:
```typescript
// List performance specialists
list_specialists({
  domain: "performance",
  bc_version: "23+"
})

// List all available specialists
list_specialists()
```

### `activate_specialist`

**Purpose**: Activate a specialist for focused BC assistance with domain-filtered knowledge.

**Input Parameters**:
```typescript
{
  specialist_id: string;    // Specialist identifier (required)
  task_context?: string;    // Context for the specialist (optional)
  bc_version?: string;      // BC version context (optional)
}
```

**Example Usage**:
```typescript
// Activate performance analyst
activate_specialist({
  specialist_id: "bc-performance-analyst",
  task_context: "Optimize slow customer report",
  bc_version: "23.1"
})
```

## 🎯 Tool Usage Patterns

### Discovery → Analysis → Action Pattern

```typescript
// 1. Discover relevant knowledge
const topics = await find_bc_topics({
  domain: "performance",
  code_context: "slow report processing"
});

// 2. Get detailed content
const guidance = await get_topic_content({
  topic_id: topics[0].id,
  include_samples: true
});

// 3. Analyze your code
const analysis = await analyze_code_patterns({
  code_snippet: myReportCode,
  analysis_type: "performance"
});

// 4. Get optimization workflow
const workflow = await get_optimization_workflow({
  scenario: "slow report with large dataset"
});
```

### Systematic Methodology Pattern

```typescript
// 1. Load methodology
const methodology = await load_methodology({
  user_request: "optimize BC performance issues"
});

// 2. Get phase guidance
const guidance = await get_phase_guidance({
  phase_name: methodology.next_action.phase
});

// 3. Execute phase tasks
// ... perform analysis work ...

// 4. Validate completion
const validation = await validate_completeness({
  phase: "analysis",
  completed_items: completedTasks
});
```

### Specialist-Driven Pattern

```typescript
// 1. List available specialists
const specialists = await list_specialists({
  domain: "performance"
});

// 2. Activate appropriate specialist
await activate_specialist({
  specialist_id: "bc-performance-analyst",
  task_context: "Report optimization"
});

// 3. Use specialist's filtered knowledge and guidance
// Specialist now provides focused assistance
```

## 🔧 Tool Configuration

### Version Context
Set BC version for all tools:

```json
{
  "version_context": {
    "current_version": "23.1",
    "enforce_compatibility": true
  }
}
```

### Layer Filtering
Control which layers tools search:

```json
{
  "tool_settings": {
    "find_bc_topics": {
      "search_layers": ["project", "company", "embedded"],
      "show_layer_info": true
    },
    "analyze_code_patterns": {
      "suggest_related_topics": true,
      "include_version_warnings": true
    }
  }
}
```

## 🚀 Advanced Usage

### Combining Tools for Complex Analysis

```typescript
// Comprehensive performance analysis workflow
async function performanceAnalysis(code: string) {
  // 1. Find relevant methodology
  const methodology = await load_methodology({
    user_request: "comprehensive performance analysis"
  });
  
  // 2. Activate specialist
  await activate_specialist({
    specialist_id: "bc-performance-analyst"
  });
  
  // 3. Analyze code
  const codeAnalysis = await analyze_code_patterns({
    code_snippet: code,
    analysis_type: "performance"
  });
  
  // 4. Get related knowledge
  const relatedTopics = await Promise.all(
    codeAnalysis.suggested_topics.map(id =>
      get_topic_content({ topic_id: id })
    )
  );
  
  // 5. Generate optimization workflow
  const workflow = await get_optimization_workflow({
    scenario: "performance bottlenecks identified",
    current_approach: "Based on code analysis results"
  });
  
  return {
    methodology,
    codeAnalysis,
    relatedTopics,
    workflow
  };
}
```

## 📊 Tool Performance and Limits

### Response Times
- **Knowledge tools**: < 100ms for cached content
- **Analysis tools**: < 2s for code analysis
- **Methodology tools**: < 500ms for workflow generation

### Content Limits
- **Code analysis**: Up to 10,000 lines of AL code
- **Search results**: Default 10, max 100 results
- **Content size**: Individual topics up to 50KB

### Rate Limiting
- **Per session**: 1000 requests per hour
- **Complex analysis**: 100 requests per hour
- **Methodology loading**: 50 requests per hour

## 🔗 Related Documentation

- **[Knowledge System](Knowledge-System)** - Understanding BC knowledge domains
- **[Specialists System](Specialists-System)** - Working with AI personas
- **[Methodology Framework](Methodology-Framework)** - Systematic workflows
- **[Layer System Overview](Layer-System-Overview)** - Multi-layer knowledge access

---

*Ready to dive deeper? Explore the [Knowledge System](Knowledge-System) to understand the 24+ BC domains available through these tools.*