# MCP Tools Reference

Complete reference for all Model Context Protocol tools provided by the BC Code Intelligence MCP Server. Experience **Enhanced Developer Workflows** with **smart discovery**, **seamless handoffs**, and **20+ intelligent tools** for enhanced development workflows.

> **🎯 Enhanced Developer Workflows**: 20+ MCP tools including specialist discovery, context-preserving handoffs, agent onboarding, and comprehensive BC knowledge access.

## 🎯 Tool Categories Overview

### 🤖 Specialist Discovery Tools (3 tools)
**Smart specialist routing and discovery**
- **discover_specialists** - Intelligent specialist recommendations based on query analysis
- **browse_specialists** - Browse available specialists by category or domain
- **get_specialist_info** - Detailed information about specific specialists

### 🔄 Specialist Consultation Tools (3 tools)  
**Direct specialist engagement and advice**
- **suggest_specialist** - Get specialist recommendations for questions
- **get_specialist_advice** - Engage specialists in conversation with context
- **list_specialists** - List all available specialists with filtering

### 🚀 Agent Onboarding Tools (3 tools)
**Natural team introductions for coding agents**
- **introduce_bc_specialists** - Natural team introduction optimized for agents
- **get_specialist_introduction** - Get formatted specialist introductions
- **suggest_next_specialist** - Context-aware next specialist suggestions

### 🌉 Specialist Handoff Tools (3 tools)
**Context-preserving specialist transitions**
- **handoff_to_specialist** - Transfer conversation with full context preservation
- **bring_in_specialist** - Bring additional specialist into existing conversation
- **get_handoff_summary** - Generate handoff summaries and session analytics

### 📚 Core Knowledge Tools (9 tools)
**BC knowledge discovery and retrieval**
- **find_bc_knowledge** - Universal BC knowledge search
- **get_bc_knowledge** - Retrieve specific BC topics
- **search_knowledge** - Advanced knowledge search with filtering
- **get_topic** - Get detailed topic information
- **list_domains** - Browse knowledge domains
- **search_topics** - Search within specific domains
- **get_methodology** - Access development methodologies
- **get_workflow_phase** - Get specific workflow phase guidance
- **validate_bc_pattern** - Validate BC patterns and practices

### 🔄 Workflow Orchestration Tools (6 tools)
**Structured development workflows**
- **workflow_code_optimization** - Code optimization workflows
- **workflow_architecture_review** - Architecture review processes
- **workflow_security_audit** - Security audit workflows  
- **workflow_performance_analysis** - Performance analysis workflows
- **workflow_integration_design** - Integration design workflows
- **workflow_testing_strategy** - Testing strategy workflows

---

## 🤖 Specialist Discovery Tools

### discover_specialists
**Intelligent specialist routing based on query analysis**

```json
{
  "name": "discover_specialists",
  "description": "Get intelligent specialist recommendations based on query analysis with confidence scoring",
  "parameters": {
    "query": "Query or problem description to find relevant specialists",
    "max_suggestions": "Maximum number of specialist suggestions (default: 3)",
    "include_examples": "Include example queries for each specialist (default: true)"
  }
}
```

**Usage Example:**
```json
{
  "query": "My AL code is running slowly when processing large datasets",
  "max_suggestions": 2,
  "include_examples": true
}
```

**Returns:** Ranked list of specialists with confidence scores, expertise explanations, and example scenarios.

### browse_specialists
**Browse available specialists by category or domain**

```json
{
  "name": "browse_specialists",
  "description": "Browse all available specialists with optional filtering by domain/category",
  "parameters": {
    "category": "Filter by domain/category (optional)",
    "include_details": "Include detailed specialist information (default: false)"
  }
}
```

### get_specialist_info
**Detailed information about specific specialists**

```json
{
  "name": "get_specialist_info", 
  "description": "Get comprehensive information about a specific specialist",
  "parameters": {
    "specialist_id": "ID of the specialist (e.g., 'dean-debug')",
    "include_examples": "Include example scenarios and usage (default: true)"
  }
}
```

---

## 🔄 Specialist Consultation Tools

### suggest_specialist
**Get specialist recommendations for questions**

```json
{
  "name": "suggest_specialist",
  "description": "Get specialist recommendations based on a development question",
  "parameters": {
    "question": "Development question or challenge (min 10 characters)",
    "context": "Additional context about the problem (optional)"
  }
}
```

### get_specialist_advice
**Engage specialists in conversation with context**

```json
{
  "name": "get_specialist_advice",
  "description": "Get advice from a specific specialist with conversation context",
  "parameters": {
    "specialist_id": "ID of the specialist to consult",
    "message": "Message or question for the specialist",
    "session_id": "Session ID for multi-turn conversations (optional)",
    "problem_context": "Overall problem being solved (optional)"
  }
}
```

### list_specialists
**List all available specialists with filtering**

```json
{
  "name": "list_specialists",
  "description": "List all available BC specialists with optional filtering",
  "parameters": {
    "domain": "Filter by domain (e.g., 'performance', 'security') (optional)",
    "expertise": "Filter by expertise area (optional)"
  }
}
```

---

## 🚀 Agent Onboarding Tools

### introduce_bc_specialists
**Natural team introduction optimized for agents**

```json
{
  "name": "introduce_bc_specialists",
  "description": "Get a natural team introduction to BC specialists optimized for coding agents",
  "parameters": {
    "context": "Current development context or project type (optional)",
    "focus_areas": "Areas of interest or immediate needs (optional)"
  }
}
```

### get_specialist_introduction  
**Get formatted specialist introductions**

```json
{
  "name": "get_specialist_introduction",
  "description": "Get a formatted introduction for specific specialists",
  "parameters": {
    "specialist_ids": "List of specialist IDs to introduce",
    "include_scenarios": "Include usage scenarios (default: true)"
  }
}
```

### suggest_next_specialist
**Context-aware next specialist suggestions**

```json
{
  "name": "suggest_next_specialist",
  "description": "Get context-aware suggestions for the next specialist to engage",
  "parameters": {
    "current_work": "Description of current development work",
    "previous_specialists": "List of previously consulted specialists (optional)"
  }
}
```

---

## 🌉 Specialist Handoff Tools

### handoff_to_specialist
**Transfer conversation with full context preservation**

```json
{
  "name": "handoff_to_specialist", 
  "description": "Hand off conversation to another specialist with full context",
  "parameters": {
    "target_specialist_id": "ID of specialist to hand off to",
    "handoff_type": "Type of handoff: transfer, consultation, collaboration, escalation",
    "context_summary": "Summary of current conversation context",
    "reason": "Reason for the handoff",
    "session_id": "Current session ID (optional)"
  }
}
```

### bring_in_specialist
**Bring additional specialist into existing conversation**

```json
{
  "name": "bring_in_specialist",
  "description": "Bring an additional specialist into the current conversation",
  "parameters": {
    "specialist_id": "ID of specialist to bring in",
    "context": "Why this specialist is needed",
    "session_id": "Current session ID (optional)"
  }
}
```

### get_handoff_summary
**Generate handoff summaries and session analytics**

```json
{
  "name": "get_handoff_summary",
  "description": "Get summary of specialist handoffs and session analytics",
  "parameters": {
    "session_id": "Session ID to analyze (optional - defaults to current)",
    "include_recommendations": "Include next steps recommendations (default: true)"
  }
}
```

---

## 📚 Core Knowledge Tools

### find_bc_knowledge
**Universal BC knowledge search**

```json
{
  "name": "find_bc_knowledge",
  "description": "Search BC knowledge topics, specialists, or workflows",
  "parameters": {
    "query": "Search query or question about BC development",
    "search_type": "Type of search: topics, specialists, workflows, all (default: all)",
    "bc_version": "Business Central version (e.g., 'BC22', 'BC20') (optional)",
    "limit": "Maximum number of results (default: 10)"
  }
}
```

### get_bc_knowledge
**Retrieve specific BC topics**

```json
{
  "name": "get_bc_knowledge",
  "description": "Get detailed information about specific BC knowledge topics",
  "parameters": {
    "topic": "Specific topic name or keyword",
    "bc_version": "Business Central version compatibility (optional)",
    "include_examples": "Include code examples (default: true)"
  }
}
```

### search_knowledge
**Advanced knowledge search with filtering**

```json
{
  "name": "search_knowledge",
  "description": "Advanced search with domain and version filtering",
  "parameters": {
    "query": "Search query",
    "domains": "Domains to search in (array)",
    "bc_versions": "BC versions to filter by (array)", 
    "limit": "Maximum results (default: 10)"
  }
}
```

---

## 🎯 Best Practices for Tool Usage

### � Specialist Workflow Pattern
1. **Discover** → Use `discover_specialists` for intelligent routing
2. **Consult** → Use `get_specialist_advice` for conversations
3. **Handoff** → Use `handoff_to_specialist` for transitions
4. **Summarize** → Use `get_handoff_summary` for analytics

### 🧠 Knowledge Discovery Pattern  
1. **Search** → Use `find_bc_knowledge` for broad discovery
2. **Retrieve** → Use `get_bc_knowledge` for specific topics
3. **Validate** → Use `validate_bc_pattern` for best practices

### 🚀 Agent Onboarding Pattern
1. **Introduce** → Use `introduce_bc_specialists` first
2. **Suggest** → Use `suggest_next_specialist` for guidance  
3. **Engage** → Use `get_specialist_advice` for conversations

---

## 🎭 14 Available BC Specialists

**Core Development Specialists:**
- **alex-architect** - Solution Design & Requirements Expert
- **sam-coder** - Expert Development Accelerator  
- **dean-debug** - Performance & Troubleshooting Specialist
- **eva-errors** - Error Handling & Exception Management

**Quality & Security Specialists:**
- **quinn-tester** - Testing Strategy & Validation Expert
- **roger-reviewer** - Code Quality & Standards Guardian
- **seth-security** - Security & Permission Management

**Integration & Architecture Specialists:**
- **jordan-bridge** - Integration & Extensibility Architect
- **logan-legacy** - Code Archaeology & System Analysis

**User Experience & Business Specialists:**
- **uma-ux** - User Experience & Interface Design
- **morgan-market** - AppSource & ISV Business Expert

**Knowledge & Learning Specialists:**
- **taylor-docs** - Documentation & Knowledge Management
- **maya-mentor** - Teaching-Focused Development Guide
- **casey-copilot** - AI-Enhanced Development Coach

---

## � Version History

### v1.3.0 - Enhanced Developer Workflows
- Added 5 new workflow prompts for full developer lifecycle coverage
- Enhanced prompt system with external MCP tool discovery guidance
- Improved onboarding experience with enhanced specialist consultation
- Dynamic specialist discovery system for increased extensibility

### v1.2.0 - Complete Specialist Bundle
- Added 9 new specialist-focused tools (discovery, onboarding, handoffs)
- Enhanced specialist consultation with context preservation
- Intelligent specialist routing and recommendations
- Agent-optimized onboarding and team introductions

### v1.1.x - Previous Releases
- Core knowledge tools and workflow orchestration
- Basic specialist consultation
- Layer-based knowledge architecture

| **🤖 `ask_bc_expert`** | Ask any BC question with auto-specialist selection | Smart routing with onboarding detection || **🤖 `ask_bc_expert`** | Ask any BC question with auto-specialist selection | Smart routing with onboarding detection |

| **⚙️ `analyze_al_code`** | Code analysis with workflow recommendations | Workspace analysis + improvement suggestions || **⚙️ `analyze_al_code`** | Code analysis with workflow recommendations | Workspace analysis + improvement suggestions |

| **📖 `get_bc_topic`** | Get detailed topic content with samples | Complete knowledge retrieval || **📖 `get_bc_topic`** | Get detailed topic content with samples | Complete knowledge retrieval |

| **🚀 `start_bc_workflow`** | Start any BC development workflow | Replaces 9 individual workflow prompts || **🚀 `start_bc_workflow`** | Start any BC development workflow | Replaces 9 individual workflow prompts |

| **➡️ `advance_workflow`** | Progress to next workflow phase | Continuation of active workflows || **➡️ `advance_workflow`** | Progress to next workflow phase | Continuation of active workflows |

| **❓ `get_workflow_help`** | Workflow guidance and status | Phase assistance and methodology || **❓ `get_workflow_help`** | Workflow guidance and status | Phase assistance and methodology |

| **🆘 `get_bc_help`** | Meta-tool for context analysis | Suggests next actions and tools || **🆘 `get_bc_help`** | Meta-tool for context analysis | Suggests next actions and tools |



## 🎯 Intelligent Tool Routing## � Workflow Orchestration Tools



### Smart Workflow Detection### 🎯 Constitutional Specialist System



The `ask_bc_expert` tool includes intelligent routing that detects common scenarios:**14 AI Specialists** with **constitutional authority** and **domain expertise**:The BCKB MCP Server provides a complete workflow orchestration system with persona-driven development pipelines. These tools enable structured, methodical approaches to BC development challenges.



```typescript- **Absolute Authority**: BC Security Auditor overrides all other recommendations for security

// Onboarding Detection Examples

"I took over this BC app and need help"- **Quality Gates**: Constitutional constraints enforced throughout workflow execution  ### MCP Prompts (Workflow Initiation)

"New to Business Central development"  

"Inherited legacy BC codebase"- **Multi-Specialist Coordination**: Automatic collaboration for complex challenges

// Auto-triggers: developer-onboarding workflow

- **Systematic Validation**: Proven methodologies with constitutional compliance checking**9 Discoverable Workflow Prompts** - Use these prompts in any MCP-compatible client to start guided workflows:

// Performance Issues

"App is running slowly"

"Performance problems with large datasets"

// Auto-routes to: BC Performance Analyst + performance-analysis workflow## 📋 Quick Reference| Prompt Name | Purpose | Key Parameters |

```

|-------------|---------|----------------|

### Constitutional Specialist System

| Tool Category | Tools | Purpose || `workflow_code_optimization` | Systematic code optimization with performance analysis | `code_location` |

**14 AI Specialists** with **constitutional authority** and **domain expertise**:

|---------------|-------|---------|| `workflow_architecture_review` | Comprehensive solution architecture evaluation | `scope` |

- **Absolute Authority**: BC Security Auditor overrides all other recommendations for security

- **Quality Gates**: Constitutional constraints enforced throughout workflow execution  | **🔄 Workflow Orchestration** | `advance_workflow`, `get_workflow_status`, `get_workflow_guidance` | Constitutional governance with specialist coordination || `workflow_security_audit` | Security analysis and compliance verification | `audit_scope` |

- **Multi-Specialist Coordination**: Automatic collaboration for complex challenges

- **Systematic Validation**: Proven methodologies with constitutional compliance checking| **🎯 MCP Prompts** | 9 universal workflow prompts | Client-agnostic constitutional workflow initiation || `workflow_performance_analysis` | Performance bottleneck identification | `performance_concern` |



---| **👥 Specialist Consultation** | `consult_bc_specialist`, `get_specialist_roster` | AI persona consultation with constitutional authority || `workflow_integration_design` | Robust integration pattern development | `integration_type` |



## 🔍 Core Tools Reference| **⚖️ Constitutional Engine** | `validate_constitutional_compliance`, `get_constitutional_status` | Quality gate enforcement and governance validation || `workflow_upgrade_planning` | BC version upgrade with risk assessment | `current_version`, `target_version` |



### 1. `find_bc_knowledge`| **🔍 Knowledge Discovery** | `find_bc_topics`, `get_topic_content` | Find and retrieve BC knowledge with version compatibility || `workflow_testing_strategy` | Comprehensive testing approach development | `testing_scope` |



**Purpose**: Universal BC knowledge discovery - search topics, specialists, or workflows.| **🔧 Code Analysis** | `analyze_code_patterns`, `get_optimization_workflow` | Constitutional code analysis with specialist validation || `workflow_new_developer_onboarding` | Structured developer guidance | `experience_level`, `focus_area` |



**Input Parameters**:| **📋 Methodology** | `load_methodology`, `get_phase_guidance`, `validate_completeness` | Systematic workflows with constitutional gates || `workflow_pure_review` | Analysis-only workflow without changes | `review_target`, `review_depth` |

```typescript

{| **⚙️ System Management** | `get_layer_info`, `get_configuration_status`, `get_system_analytics` | Layer-based specialist configuration and monitoring |

  query: string;                    // Required: Search query or question

  search_type?: 'topics' | 'specialists' | 'workflows' | 'all';  // Default: 'all'### `advance_workflow`

  bc_version?: string;              // Optional: BC version filter

  limit?: number;                   // Default: 10## 🎯 MCP Prompts: Universal Workflow Interface

}

```**Purpose**: Progress a workflow session to the next phase with current phase results.



**Output**: Search results with relevance scores, specialist recommendations, and suggested workflows.The revolutionary **9 MCP Prompts** provide client-agnostic access to constitutional governance workflows. Use these prompts in any MCP-compatible client to experience systematic, specialist-driven development with constitutional validation.



**Example Usage**:**Input Parameters**:

```typescript

find_bc_knowledge({### Core MCP Prompts```typescript

  query: "SIFT technology performance optimization",

  search_type: "topics",{

  bc_version: "BC22"

})| Prompt | Specialist Leader | Constitutional Authority | Purpose |  workflow_id: string;        // Required: ID of the workflow session



find_bc_knowledge({|--------|------------------|-------------------------|---------|  phase_results?: string;     // Summary of work completed in current phase

  query: "Who can help with API design patterns?",

  search_type: "specialists"| **`Analyze Performance`** | BC Performance Analyst | Performance standards enforcement | Constitutional performance optimization with safety validation |  specialist_notes?: string;  // Additional notes from current phase specialist

})

```| **`Conduct Security Review`** | BC Security Auditor | **Absolute security authority** | Security analysis with constitutional compliance enforcement |}



### 2. `ask_bc_expert`| **`Review Architecture`** | BC Solutions Architect | Architectural integrity validation | Comprehensive architecture assessment with constitutional standards |```



**Purpose**: Ask any BC question with automatic specialist selection and smart onboarding detection.| **`Code Quality Assessment`** | BC Code Quality Specialist | Quality standards enforcement | Constitutional code quality validation and improvement |



**Input Parameters**:| **`Error Analysis`** | BC Debugging Specialist | Error resolution authority | Systematic error investigation with root cause analysis |**Output**: Workflow status with updated phase information, progress percentage, and next actions.

```typescript

{| **`API Design Review`** | BC API Designer | API standards enforcement | RESTful API design with security and documentation validation |

  question: string;                 // Required: Your BC development question

  context?: string;                 // Optional: Project/code context| **`Data Architecture Review`** | BC Database Architect | Data safety authority | Database design with constitutional safety guarantees |**Example Usage**:

  preferred_specialist?: string;    // Optional: specific specialist

}| **`Integration Strategy`** | BC Integration Specialist | Integration pattern authority | Robust integration design with best practices enforcement |```typescript

```

| **`Development Guidance`** | Context-based selection | Multi-specialist coordination | Adaptive specialist selection based on development context |advance_workflow({

**Smart Features**:

- **Onboarding Detection**: Phrases like "took over this app" auto-start onboarding workflow  workflow_id: "workflow-abc123",

- **Auto-Specialist Selection**: Routes questions to appropriate domain experts

- **Workflow Suggestions**: Recommends systematic workflows based on question type### MCP Prompt Usage Patterns  phase_results: "Completed performance analysis. Identified 3 SIFT violations in table extension. Recommended query optimization for customer lookup.",



**Example Usage**:  specialist_notes: "Consider implementing table keys for better performance"

```typescript

ask_bc_expert({#### 1. Performance Analysis with Constitutional Validation})

  question: "I took over this BC app and it's running slowly",

  context: "Legacy BC19 app with customer extensions"```yaml```

})

// Auto-detects: Onboarding scenario + Performance issuesprompt: "Analyze Performance: Customer list page loading slowly in production"

// Routes to: Developer onboarding workflow + BC Performance Analyst

### `get_workflow_status`

ask_bc_expert({

  question: "How do I implement secure API endpoints?",specialist_activation:

  context: "Building REST API for external integration"

})  primary: "BC Performance Analyst"**Purpose**: Get current status and progress of a workflow session.

// Routes to: BC Security Auditor + BC API Designer

```  supporting: ["BC Database Architect", "BC Code Quality Specialist"]



### 3. `analyze_al_code`  **Input Parameters**:



**Purpose**: Comprehensive AL code analysis with workflow recommendations.constitutional_gates:```typescript



**Input Parameters**:  - "Performance baselines established"{

```typescript

{  - "Database safety validated"  workflow_id: string;  // Required: ID of the workflow session to check

  code: string;                     // Required: AL code or "workspace"

  analysis_type?: 'performance' | 'quality' | 'security' | 'patterns' | 'comprehensive';  - "Code quality maintained"}

  bc_version?: string;              // Optional: version-specific analysis

  suggest_workflows?: boolean;      // Default: true  - "Measurable improvements verified"```

}

```



**Analysis Types**:expected_workflow:**Output**: Complete workflow state including current phase, specialists, progress, constitutional gates, and methodology validation results.

- **Performance**: SIFT optimization, SetLoadFields usage, query patterns

- **Quality**: Code structure, best practices, maintainability  phase_1: "Performance baseline establishment (constitutional requirement)"

- **Security**: Security patterns, permission validation

- **Patterns**: Design patterns, architectural analysis  phase_2: "Systematic bottleneck identification"**Example Usage**:

- **Comprehensive**: All analysis types combined

  phase_3: "Multi-specialist optimization coordination"```typescript

**Example Usage**:

```typescript  phase_4: "Constitutional validation and approval"get_workflow_status({

analyze_al_code({

  code: "workspace",```  workflow_id: "workflow-abc123"

  analysis_type: "performance",

  bc_version: "BC22"})

})

#### 2. Security Review with Absolute Constitutional Authority```

analyze_al_code({

  code: ````yaml

    trigger OnInsert()

    beginprompt: "Conduct Security Review: API endpoints flagged in security scan"**Response Structure**:

        Customer.FindSet();

        while Customer.Next() do begin```typescript

            // Process without SetLoadFields

        end;specialist_activation:{

    end;

  `,  primary: "BC Security Auditor (ABSOLUTE AUTHORITY)"  workflow_id: string;

  analysis_type: "comprehensive"

})  supporting: ["BC API Designer", "BC Code Quality Specialist"]  type: string;                    // e.g., "code-optimization"

```

    current_phase: number;           // Current phase index

### 4. `get_bc_topic`

constitutional_hierarchy:  total_phases: number;            // Total phases in pipeline

**Purpose**: Get detailed content for a specific BC knowledge topic with examples and best practices.

  security_override: "BC Security Auditor constitutional authority overrides all other recommendations"  progress_percentage: number;     // Completion percentage

**Input Parameters**:

```typescript  compliance_mandate: "Security constitutional constraints cannot be bypassed"  status: "active" | "paused" | "completed" | "cancelled";

{

  topic_id: string;                 // Required: Topic identifier  risk_assessment: "Comprehensive security risk evaluation required"  current_specialist: {            // Current phase specialist

  include_samples?: boolean;        // Default: true

}    id: string;

```

expected_workflow:    name: string;

**Example Usage**:

```typescript  phase_1: "Security threat assessment (constitutional requirement)"    specialization: string;

get_bc_topic({

  topic_id: "sift-technology-fundamentals",  phase_2: "Vulnerability analysis with constitutional standards"  };

  include_samples: true

})  phase_3: "Risk mitigation with constitutional approval"  next_specialist?: {              // Next phase specialist (if any)



get_bc_topic({  phase_4: "Compliance validation and security gate enforcement"    id: string;

  topic_id: "fielderror-validation-patterns"

})```    name: string;

```

    specialization: string;

### 5. `start_bc_workflow`

#### 3. Architecture Review with Integrity Validation  };

**Purpose**: Start any BC development workflow - replaces the previous 9 individual workflow prompts.

```yaml  constitutional_gates: {          // BC development compliance

**Input Parameters**:

```typescriptprompt: "Review Architecture: Legacy extension modernization for BC 24"    extensibility_compliance: boolean;

{

  workflow_type: 'code-optimization' | 'architecture-review' | 'security-audit' |     performance_consideration: boolean;

                 'performance-analysis' | 'integration-design' | 'upgrade-planning' | 

                 'testing-strategy' | 'developer-onboarding' | 'pure-review';specialist_activation:    test_coverage_planned: boolean;

  context: string;                  // Required: Project context

  bc_version?: string;              // Optional: BC version  primary: "BC Solutions Architect"    // ... additional gates

  additional_info?: object;         // Optional: workflow-specific context

}  supporting: ["BC Security Auditor", "BC Performance Analyst", "BC Database Architect"]  };

```

    methodology_state: {             // Integration with methodologies

**Available Workflows**:

- **`code-optimization`**: Systematic code improvement with performance analysisconstitutional_constraints:    current_phase_methodology: string;

- **`architecture-review`**: Comprehensive solution architecture evaluation

- **`security-audit`**: Security analysis and compliance verification  architectural_principles: "System design must align with constitutional architectural standards"    validation_results: Array<...>;

- **`performance-analysis`**: Performance bottleneck identification

- **`integration-design`**: Robust integration pattern development  integration_impact: "Integration implications must be constitutionally assessed"  }

- **`upgrade-planning`**: BC version upgrade with risk assessment

- **`testing-strategy`**: Comprehensive testing approach development  long_term_maintainability: "Architectural decisions require constitutional future-proofing"}

- **`developer-onboarding`**: Structured developer guidance

- **`pure-review`**: Analysis-only workflow without changes```



**Example Usage**:expected_workflow:

```typescript

start_bc_workflow({  phase_1: "Architectural assessment with constitutional standards"### `get_workflow_guidance`

  workflow_type: "performance-analysis",

  context: "Customer list page loading slowly in production",  phase_2: "Multi-specialist coordination for comprehensive review"

  bc_version: "BC22"

})  phase_3: "Modernization strategy with constitutional validation"**Purpose**: Get detailed guidance for the current workflow phase with specialist consultation.



start_bc_workflow({  phase_4: "Implementation roadmap with constitutional approval gates"

  workflow_type: "developer-onboarding",

  context: "New team member with C# background, no BC experience",```**Input Parameters**:

  additional_info: {

    experience_level: "beginner",```typescript

    focus_area: "extension_development"

  }## 🔄 Workflow Orchestration Tools{

})

```  workflow_id: string;           // Required: ID of the workflow session



### 6. `advance_workflow`Constitutional governance tools for managing specialist-driven development workflows with systematic validation and quality gates.  detailed_context?: string;     // Additional context for more specific guidance



**Purpose**: Progress to the next phase of an active workflow with your results and feedback.}



**Input Parameters**:### `advance_workflow````

```typescript

{

  workflow_id: string;              // Required: Workflow session ID

  phase_results: string;            // Required: Results from current phase**Purpose**: Progress a constitutional workflow session to the next phase with constitutional validation.**Output**: Comprehensive phase guidance including specialist advice, methodology framework, and specific action items.

  next_focus?: string;              // Optional: specific focus for next phase

}

```

**Input Parameters**:**Example Usage**:

**Example Usage**:

```typescript```typescript```typescript

advance_workflow({

  workflow_id: "workflow-abc123",{get_workflow_guidance({

  phase_results: "Completed performance analysis. Identified 3 SIFT violations in Customer table extension. Query optimization needed for customer lookup.",

  next_focus: "SetLoadFields implementation"  workflow_id: string;                // Required: ID of the constitutional workflow session  workflow_id: "workflow-abc123",

})

```  phase_results?: string;             // Summary of work completed with constitutional compliance  detailed_context: "Working with custom sales document extension with integration to external pricing API"



### 7. `get_workflow_help`  specialist_notes?: string;          // Constitutional specialist insights and recommendations})



**Purpose**: Get guidance for current workflow phase, check status, or understand next steps.  constitutional_compliance?: {       // Constitutional validation results```



**Input Parameters**:    constraints_satisfied: boolean;

```typescript

{    quality_gates_passed: boolean;**Guidance Structure**:

  workflow_id?: string;             // Optional: specific workflow (lists all if omitted)

  help_type?: 'status' | 'guidance' | 'next-steps' | 'methodology';  // Default: 'guidance'    specialist_approval: boolean;- **Phase Overview**: Current phase title and objectives

}

```  };- **Specialist Guidance**: Persona-specific consultation and recommendations



**Help Types**:}- **Methodology Framework**: Structured approach and validation criteria

- **`status`**: Current workflow state and progress

- **`guidance`**: Detailed guidance for current phase```- **Project Context**: Tailored advice based on your specific requirements

- **`next-steps`**: What to do next in the workflow

- **`methodology`**: Understand the workflow methodology- **Progress Tracking**: Current phase status and next steps



**Example Usage**:**Output**: Constitutional workflow status with updated phase information, specialist coordination, and constitutional gate validation.- **Constitutional Compliance**: BC development best practices checkpoints

```typescript

get_workflow_help({

  workflow_id: "workflow-abc123",

  help_type: "guidance"**Example Usage**:## 🎯 Workflow Pipeline Details

})

```typescript

get_workflow_help() // Lists all active workflows

```advance_workflow({### Pipeline Specialist Sequences



### 8. `get_bc_help`  workflow_id: "workflow-perf-abc123",



**Purpose**: Meta-tool that analyzes your current context and suggests what BC tools or workflows to use next.  phase_results: "Completed constitutional performance analysis. Identified 3 SIFT violations in table extension. BC Database Architect validated data safety. Recommended query optimization approved by constitutional constraints.",Each workflow follows a carefully designed sequence of specialist consultations:



**Input Parameters**:  specialist_notes: "BC Performance Analyst: Table keys implementation required for constitutional compliance. BC Database Architect: Data integrity maintained throughout optimization.",

```typescript

{  constitutional_compliance: {**Code Optimization Pipeline**:

  current_situation: string;        // Required: Description of your situation

  workspace_context?: string;      // Optional: AL workspace information    constraints_satisfied: true,1. **Alex (Architect)** - Architecture impact analysis

}

```    quality_gates_passed: true,2. **Dean (Performance)** - Performance assessment and SIFT analysis  



**Example Usage**:    specialist_approval: true3. **Sam (Developer)** - Implementation strategy and coding approach

```typescript

get_bc_help({  }4. **Eva (Error Handling)** - Exception management and defensive programming

  current_situation: "I have a BC app with performance issues but don't know where to start",

  workspace_context: "BC20 app with 15 table extensions"})5. **Roger (Reviewer)** - Code quality gates and maintainability

})

```6. **Quinn (Tester)** - Testing strategy and validation approach

get_bc_help({

  current_situation: "Need to review code quality before production deployment"

})

```### `get_workflow_status`**Architecture Review Pipeline**:



---1. **Alex (Architect)** - Architectural coherence and design patterns



## 🎯 Workflow Migration Guide**Purpose**: Get current constitutional governance status and progress of a workflow session with specialist coordination details.2. **Logan (Legacy)** - Legacy pattern assessment and technical debt



### From v1.0.1 to v1.0.23. **Seth (Security)** - Security architecture and compliance



The 9 individual workflow prompts have been consolidated into the `start_bc_workflow` tool:**Input Parameters**:4. **Jordan (Integration)** - API design and integration patterns



| Old Prompt | New Workflow Type |```typescript5. **Roger (Reviewer)** - Design review and maintainability assessment

|-----------|------------------|

| `workflow_code_optimization` | `start_bc_workflow({ workflow_type: "code-optimization" })` |{

| `workflow_architecture_review` | `start_bc_workflow({ workflow_type: "architecture-review" })` |

| `workflow_security_audit` | `start_bc_workflow({ workflow_type: "security-audit" })` |  workflow_id: string;  // Required: ID of the constitutional workflow session to check### Constitutional Gates

| `workflow_performance_analysis` | `start_bc_workflow({ workflow_type: "performance-analysis" })` |

| `workflow_integration_design` | `start_bc_workflow({ workflow_type: "integration-design" })` |}

| `workflow_upgrade_planning` | `start_bc_workflow({ workflow_type: "upgrade-planning" })` |

| `workflow_testing_strategy` | `start_bc_workflow({ workflow_type: "testing-strategy" })` |```All workflows enforce BC development constitutional principles:

| `workflow_new_developer_onboarding` | `start_bc_workflow({ workflow_type: "developer-onboarding" })` |

| `workflow_pure_review` | `start_bc_workflow({ workflow_type: "pure-review" })` |



### Tool Consolidation Benefits**Output**: Complete constitutional workflow state including current phase, specialist authority, constitutional compliance, and methodology validation results.- **Article I**: Extensibility First (app-based development)



1. **Improved AI Discovery**: 8 tools vs 19 tools - easier for AI agents to understand and use- **Article II**: Performance by Design (SIFT compliance)

2. **Smart Routing**: `ask_bc_expert` automatically detects intent and routes appropriately

3. **Simplified Interface**: One workflow starter instead of 9 separate tools**Example Usage**:- **Article III**: Test-Driven Development (quality gates)

4. **Enhanced Usability**: `get_bc_help` provides contextual guidance

5. **Preserved Functionality**: All previous capabilities maintained through intelligent delegation```typescript- **Article IV**: Security by Default (permission models)



---get_workflow_status({- **Article V**: Documentation-Driven (living documentation)



## 🛡️ Constitutional Governance  workflow_id: "workflow-security-xyz789"- **Article VI**: Version Compatibility (BC version awareness)



### Specialist Authority Matrix})- **Article VII**: Integration-First Design (API patterns)



| Specialist | Constitutional Authority | Override Rights |```

|-----------|------------------------|----------------|

| **BC Security Auditor** | **Absolute** - Security decisions override all others | All security matters |## 👥 Specialist Consultation Tools

| **BC Performance Analyst** | Domain authority - Performance standards | Performance-related decisions |

| **BC Database Architect** | Domain authority - Data safety | Database design and safety |**Response Structure**:

| **BC Code Quality Specialist** | Domain authority - Quality standards | Code quality and maintainability |

| **Other Specialists** | Domain expertise | Specific domain recommendations |```typescript### `consult_bc_specialist`



### Quality Gates{



All workflows include constitutional validation:  workflow_id: string;**Purpose**: Get direct consultation from a specific BC specialist persona with their domain expertise and communication style.



1. **Security Gate**: BC Security Auditor validates all security implications  type: string;                         // e.g., "security-review"

2. **Performance Gate**: Performance impact assessment required

3. **Quality Gate**: Code quality standards enforcement  current_phase: number;                // Current phase index**Input Parameters**:

4. **Safety Gate**: Data safety and integrity validation

  total_phases: number;                 // Total phases in constitutional pipeline```typescript

---

  progress_percentage: number;          // Constitutional completion percentage{

## 📊 Usage Analytics

  status: "active" | "paused" | "completed" | "constitutional_blocked";  specialist_id?: string;    // Specific specialist ID (optional)

The MCP server tracks usage patterns to improve tool effectiveness:

    question: string;          // Question or consultation request

- **Tool Usage Frequency**: Most used tools and workflows

- **Specialist Consultation Patterns**: Which specialists are consulted for different scenarios  current_specialist: {                 // Current constitutional authority  code_context?: string;     // Code context for analysis (optional)

- **Workflow Success Rates**: Completion rates and user satisfaction

- **Constitutional Override Frequency**: How often constitutional authority is exercised    id: string;}



Use `get_bc_help({ current_situation: "Show usage analytics" })` to see your usage patterns.    name: string;```



---    specialization: string;



## 🔧 Configuration and Customization    constitutional_authority: "absolute" | "domain" | "advisory";**Available Specialists**:



### Layer System Integration  };- `alex-architect` - Solution architecture and design patterns



The 8-tool interface works seamlessly with the layer-based configuration system:  - `dean-debug` - Performance optimization and SIFT analysis



- **Embedded Layer**: Base 8-tool interface with constitutional governance  next_specialist?: {                   // Next phase constitutional authority- `sam-coder` - AL development and coding best practices

- **Company Layer**: Custom tool behaviors and specialist configurations

- **Team Layer**: Team-specific workflow preferences    id: string;- `eva-errors` - Error handling and defensive programming

- **Project Layer**: Project-specific tool routing and specialist selection

    name: string;- `logan-legacy` - Legacy system analysis and modernization

### Custom Specialist Configuration

    specialization: string;- `roger-reviewer` - Code quality and maintainability assessment

Tools can be configured to prefer specific specialists or workflow patterns based on your layer configuration.

    constitutional_authority: "absolute" | "domain" | "advisory";- `quinn-tester` - Testing strategies and quality assurance

---

  };- `seth-security` - Security analysis and compliance

## 🚀 Getting Started

  - `taylor-docs` - Documentation and knowledge management

### Quick Start for New Users

  constitutional_governance: {          // 1.0.0 constitutional enforcement- `uma-ux` - User experience and interface design

1. **Start Here**: `ask_bc_expert({ question: "I'm new to BC development and need guidance" })`

2. **Code Analysis**: `analyze_al_code({ code: "workspace", analysis_type: "comprehensive" })`    quality_gates_status: {- `jordan-bridge` - Integration patterns and API design

3. **Find Resources**: `find_bc_knowledge({ query: "best practices for my scenario" })`

4. **Get Contextual Help**: `get_bc_help({ current_situation: "describe your situation" })`      passed: number;- `casey-copilot` - AI-assisted development guidance



### Common Workflow Patterns      failed: number;- `maya-mentor` - Developer onboarding and training



1. **New Project Assessment**:      pending: number;- `morgan-market` - Business process and market analysis

   ```typescript

   start_bc_workflow({     };

     workflow_type: "architecture-review", 

     context: "New BC extension project"     specialist_authority_chain: string[];  // Specialist decision hierarchy**Example Usage**:

   })

   ```    constitutional_constraints: {```typescript



2. **Performance Optimization**:      security_requirements: boolean;// Get performance advice from Dean

   ```typescript

   analyze_al_code({ code: "workspace", analysis_type: "performance" })      performance_standards: boolean;consult_bc_specialist({

   // Follow up with suggested workflows

   ```      quality_benchmarks: boolean;  specialist_id: "dean-debug",



3. **Security Review**:      architectural_integrity: boolean;  question: "How can I optimize this customer lookup query?",

   ```typescript

   start_bc_workflow({     };  code_context: "Customer.SetRange(\"No.\", CustomerNo); Customer.FindFirst();"

     workflow_type: "security-audit", 

     context: "Pre-production security validation"     compliance_status: "compliant" | "pending_remediation" | "constitutional_violation";})

   })

   ```  };



The streamlined 8-tool interface provides the same powerful constitutional governance and specialist expertise with improved discoverability and usability for AI agents and developers alike.  // General architecture consultation

  multi_specialist_coordination: {      // 1.0.0 specialist collaborationconsult_bc_specialist({

    active_specialists: string[];  question: "What's the best approach for extending sales documents with custom fields?"

    coordination_status: "synchronized" | "conflict_resolution" | "awaiting_consensus";})

    authority_hierarchy: {```

      absolute_authority?: string;       // BC Security Auditor when applicable

      domain_authorities: string[];### `get_specialist_roster`

      advisory_specialists: string[];

    };**Purpose**: Get the complete roster of available specialists with their expertise areas and consultation styles.

  };

  **Input Parameters**:

  methodology_validation: {             // Systematic approach compliance```typescript

    current_methodology: string;{

    phase_requirements: string[];  expertise_filter?: string;  // Filter by expertise area (optional)

    completion_criteria: string[];}

    validation_status: "validated" | "pending" | "incomplete";```

  };

  **Output**: Complete specialist information including names, specializations, consultation styles, and expertise areas.

  recommendations: {                    // Constitutional specialist guidance

    immediate_actions: string[];**Example Usage**:

    constitutional_requirements: string[];```typescript

    quality_improvements: string[];// Get all specialists

    specialist_insights: string[];get_specialist_roster()

  };

}// Filter by expertise

```get_specialist_roster({

  expertise_filter: "performance"

### `get_workflow_guidance`})

```

**Purpose**: Get constitutional guidance and next steps for workflow progression with specialist recommendations.

## 🔍 Knowledge Discovery Tools

**Input Parameters**:

```typescript**Purpose**: Search and discover BC knowledge topics across all domains and layers.

{

  workflow_id: string;                  // Required: Constitutional workflow session ID**Input Parameters**:

  current_context?: string;             // Current development context for specialist selection```typescript

  constitutional_priorities?: string[]; // Priority constitutional constraints{

}  query?: string;           // Search terms (optional)

```  domain?: string;          // Domain filter (e.g., "performance")

  tags?: string[];          // Tag filters (e.g., ["sift", "optimization"])

**Output**: Constitutional guidance with specialist recommendations and systematic next steps.  difficulty?: string;      // "beginner" | "intermediate" | "advanced" | "expert"

  bc_version?: string;      // BC version filter (e.g., "23+")

**Example Usage**:  limit?: number;           // Max results (default: 10)

```typescript  code_context?: string;    // Semantic search context

get_workflow_guidance({}

  workflow_id: "workflow-arch-def456",```

  current_context: "Legacy AL code modernization with security concerns",

  constitutional_priorities: ["security_compliance", "architectural_integrity", "performance_standards"]**Example Usage**:

})```typescript

```// Find performance topics

find_bc_topics({

## ⚖️ Constitutional Engine Tools  domain: "performance",

  difficulty: "intermediate",

Tools for managing constitutional governance, quality gates, and specialist authority enforcement in the 1.0.0 system.  bc_version: "22+"

})

### `validate_constitutional_compliance`

// Search by tags

**Purpose**: Validate current development state against constitutional constraints and specialist authority requirements.find_bc_topics({

  tags: ["sift", "query-optimization"],

**Input Parameters**:  limit: 15

```typescript})

{

  target: string;                       // Required: Target for constitutional validation// Semantic search

  constitutional_scope: string[];      // Constitutional areas to validatefind_bc_topics({

  specialist_authority?: string;       // Specific specialist constitutional authority to enforce  code_context: "slow report with flowfield calculations",

  quality_gates?: string[];           // Specific quality gates to validate  domain: "performance"

}})

``````



**Output**: Constitutional compliance report with specialist authority validation and remediation requirements.**Response**:

```typescript

**Example Usage**:{

```typescript  topics: [

validate_constitutional_compliance({    {

  target: "API security implementation",      id: "sift-technology-fundamentals",

  constitutional_scope: ["security_compliance", "api_design_standards"],      title: "SIFT Technology Fundamentals",

  specialist_authority: "bc_security_auditor",      domain: "performance",

  quality_gates: ["security_scan_passed", "api_documentation_complete"]      difficulty: "intermediate",

})      tags: ["sift", "performance", "database"],

```      bc_versions: "14+",

      description: "Core concepts of SIFT technology...",

### `get_constitutional_status`      source_layer: "embedded",

      has_samples: true

**Purpose**: Get current constitutional governance status across all active workflows and specialist authorities.    }

  ],

**Input Parameters**:  total_found: 23,

```typescript  search_metadata: {

{    layers_searched: ["project", "company", "embedded"],

  scope?: "all" | "security" | "performance" | "quality" | "architecture";    version_filtered: true,

  include_specialist_authority?: boolean;    semantic_match_score: 0.87

  include_compliance_metrics?: boolean;  }

}}

``````



**Output**: Comprehensive constitutional governance status with specialist authority hierarchy and compliance metrics.### `get_topic_content`



## 👥 Specialist Consultation Tools**Purpose**: Retrieve complete content for a specific BC knowledge topic.



Tools for interacting with the 14 AI specialists, understanding their constitutional authority, and coordinating multi-specialist workflows.**Input Parameters**:

```typescript

### `consult_bc_specialist`{

  topic_id: string;         // Topic identifier (required)

**Purpose**: Consult a specific BC specialist with constitutional authority for domain expertise and systematic guidance.  include_samples?: boolean; // Include code samples (default: true)

}

**Input Parameters**:```

```typescript

{**Example Usage**:

  specialist_id: string;                // Required: Specialist identifier```typescript

  consultation_topic: string;          // Required: Topic for constitutional specialist guidance// Get SIFT optimization guide

  context?: string;                     // Development context for specialist analysisget_topic_content({

  constitutional_scope?: string[];     // Constitutional constraints to consider  topic_id: "sift-technology-fundamentals",

  coordination_request?: boolean;      // Request multi-specialist coordination  include_samples: true

}})

```

// Get content without code samples

**Available Specialists**:get_topic_content({

```typescript  topic_id: "api-design-rest-conventions"

type SpecialistId = })

  | "bc_performance_analyst"          // Constitutional performance standards```

  | "bc_security_auditor"             // Absolute constitutional security authority

  | "bc_solutions_architect"          // Architectural integrity validation**Response**:

  | "bc_code_quality_specialist"      // Quality standards enforcement```typescript

  | "bc_debugging_specialist"         // Error resolution authority{

  | "bc_api_designer"                 // API standards enforcement  topic: {

  | "bc_database_architect"           // Data safety constitutional authority    id: "sift-technology-fundamentals",

  | "bc_integration_specialist"       // Integration pattern authority    title: "SIFT Technology Fundamentals",

  | "bc_documentation_specialist"     // Documentation standards enforcement    content: "# SIFT Technology Fundamentals\n\n...",

  | "bc_testing_specialist"           // Testing constitutional requirements    metadata: {

  | "bc_upgrade_consultant"           // Version upgrade constitutional guidance      domain: "performance",

  | "bc_business_process_analyst"     // Process optimization authority      bc_versions: "14+",

  | "bc_deployment_engineer"          // Deployment constitutional standards      tags: ["sift", "performance"],

  | "bc_monitoring_specialist";       // Monitoring and observability authority      difficulty: "intermediate",

```      last_updated: "2025-01-15",

      source_layer: "embedded"

**Output**: Constitutional specialist consultation with domain expertise, authority-backed recommendations, and systematic guidance.    },

    code_samples: [

**Example Usage**:      {

```typescript        language: "al",

consult_bc_specialist({        title: "Basic SIFT Implementation",

  specialist_id: "bc_security_auditor",        code: "table 50100 CustomerSIFT..."

  consultation_topic: "API endpoint security review",      }

  context: "REST API with customer data access",    ],

  constitutional_scope: ["security_compliance", "data_protection"],    related_topics: [

  coordination_request: true      "query-optimization-patterns",

})      "database-performance-best-practices"

```    ]

  }

### `get_specialist_roster`}

```

**Purpose**: Get comprehensive information about all available specialists, their constitutional authority, domain expertise, and coordination patterns.

## 🔬 Code Analysis Tools

**Input Parameters**:

```typescript### `analyze_code_patterns`

{

  include_authority_hierarchy?: boolean;  // Include constitutional authority levels**Purpose**: Analyze AL code for performance issues, anti-patterns, best practices, and optimization opportunities.

  include_coordination_patterns?: boolean; // Include multi-specialist coordination info

  filter_by_domain?: string[];          // Filter specialists by domain expertise**Input Parameters**:

}```typescript

```{

  code_snippet: string;     // AL code to analyze (required)

**Output**: Complete specialist roster with constitutional authority, domain expertise, and coordination capabilities.  analysis_type?: string;   // "performance" | "validation" | "architecture" | "general"

  bc_version?: string;      // BC version context

**Example Usage**:  suggest_topics?: boolean; // Include related topic suggestions (default: true)

```typescript}

get_specialist_roster({```

  include_authority_hierarchy: true,

  include_coordination_patterns: true,**Example Usage**:

  filter_by_domain: ["security", "performance", "architecture"]```typescript

})// Performance analysis

```analyze_code_patterns({

  code_snippet: `

## 🔍 Knowledge Discovery Tools    table 50100 CustomerAnalysis

    {

Enhanced knowledge discovery tools with constitutional governance integration and specialist expertise filtering.        DataClassification = CustomerContent;

        

### `find_bc_topics`        fields

        {

**Purpose**: Find BC knowledge topics with constitutional governance context and specialist expertise integration.            field(1; "Customer No."; Code[20])

            {

**Input Parameters**:                TableRelation = Customer."No.";

```typescript            }

{            field(2; "Total Sales"; Decimal)

  query: string;                        // Required: Search query for knowledge discovery            {

  domain_filter?: string[];            // Filter by constitutional domain areas                FieldClass = FlowField;

  bc_version?: string;                 // BC version compatibility filter                CalcFormula = Sum("Sales Line".Amount WHERE("Sell-to Customer No." = FIELD("Customer No.")));

  constitutional_relevance?: boolean;  // Include constitutional governance relevance            }

  specialist_expertise?: string[];     // Filter by specialist domain expertise        }

  methodology_integration?: boolean;   // Include systematic methodology integration    }

}  `,

```  analysis_type: "performance",

  bc_version: "23.1"

**Output**: Knowledge topics with constitutional context, specialist expertise mapping, and systematic methodology integration.})



**Example Usage**:// Architecture review

```typescriptanalyze_code_patterns({

find_bc_topics({  code_snippet: `

  query: "table extension performance optimization",    codeunit 50100 ProcessingEngine

  domain_filter: ["performance", "data-architecture"],    {

  bc_version: "24.0",        procedure ProcessCustomers()

  constitutional_relevance: true,        var

  specialist_expertise: ["bc_performance_analyst", "bc_database_architect"],            Customer: Record Customer;

  methodology_integration: true        begin

})            Customer.SetRange(Blocked, Customer.Blocked::" ");

```            if Customer.FindSet() then

                repeat

### `get_topic_content`                    ProcessCustomer(Customer);

                until Customer.Next() = 0;

**Purpose**: Retrieve detailed topic content with constitutional governance context and specialist insights.        end;

    }

**Input Parameters**:  `,

```typescript  analysis_type: "architecture"

{})

  topic_id: string;                     // Required: Topic identifier```

  include_constitutional_context?: boolean; // Include constitutional governance relevance

  include_specialist_insights?: boolean;    // Include relevant specialist expertise**Response**:

  include_methodology_integration?: boolean; // Include systematic methodology context```typescript

  bc_version_context?: string;         // BC version-specific content filtering{

}  analysis_results: {

```    issues: [

      {

**Output**: Comprehensive topic content with constitutional governance integration and specialist expertise context.        type: "performance",

        severity: "high",

## 🔧 Code Analysis Tools        line_range: [12, 15],

        description: "FlowField without proper SIFT key support",

Constitutional code analysis tools with specialist validation and systematic quality assessment.        recommendation: "Add SIFT key for Customer No. + Document Type + Document No.",

        related_topics: ["sift-technology-fundamentals", "flowfield-optimization"]

### `analyze_code_patterns`      }

    ],

**Purpose**: Analyze AL code patterns with constitutional governance validation and specialist expertise assessment.    opportunities: [

      {

**Input Parameters**:        type: "optimization",

```typescript        impact: "medium",

{        description: "Consider using SetLoadFields for better performance",

  code_location: string;                // Required: Code file or project location        code_example: "Customer.SetLoadFields(\"No.\", Name, \"Customer Posting Group\");"

  analysis_scope: string[];            // Analysis areas (performance, security, quality, etc.)      }

  constitutional_validation?: boolean; // Include constitutional constraint validation    ],

  specialist_review?: string[];        // Request specific specialist reviews    bc_version_compatibility: {

  systematic_methodology?: boolean;    // Apply systematic analysis methodology      compatible: true,

  bc_version_compatibility?: string;   // BC version compatibility assessment      version_warnings: [],

}      modern_alternatives: [

```        {

          pattern: "Query objects for complex calculations",

**Output**: Comprehensive code analysis with constitutional compliance, specialist recommendations, and systematic improvement guidance.          available_since: "BC 20"

        }

**Example Usage**:      ]

```typescript    }

analyze_code_patterns({  },

  code_location: "src/Customer/CustomerExtension.al",  suggested_topics: [

  analysis_scope: ["performance", "security", "code_quality"],    "query-optimization-patterns",

  constitutional_validation: true,    "setloadfields-best-practices",

  specialist_review: ["bc_performance_analyst", "bc_security_auditor", "bc_code_quality_specialist"],    "customer-performance-patterns"

  systematic_methodology: true,  ]

  bc_version_compatibility: "24.0"}

})```

```

## 📋 Methodology Tools

### `get_optimization_workflow`

### `load_methodology`

**Purpose**: Get systematic optimization workflow with constitutional governance and multi-specialist coordination.

**Purpose**: Load systematic analysis and optimization methodologies based on user intent.

**Input Parameters**:

```typescript**Input Parameters**:

{```typescript

  optimization_target: string;         // Required: Target for optimization{

  constitutional_constraints: string[]; // Constitutional constraints to maintain  user_request: string;     // Natural language description of goal (required)

  specialist_coordination: string[];   // Specialists to coordinate for optimization  domain?: string;          // Technology domain (default: "business-central")

  methodology_framework?: string;      // Systematic methodology to apply}

  quality_gates?: string[];           // Constitutional quality gates to enforce```

}

```**Example Usage**:

```typescript

**Output**: Systematic optimization workflow with constitutional governance, specialist coordination, and quality gate enforcement.// Performance optimization workflow

load_methodology({

## 📋 Methodology Tools  user_request: "optimize slow BC report performance"

})

Systematic methodology tools with constitutional governance integration and specialist-driven workflow execution.

// Architecture review workflow  

### `load_methodology`load_methodology({

  user_request: "review BC integration architecture for scalability"

**Purpose**: Load systematic methodology with constitutional governance integration and specialist coordination patterns.})



**Input Parameters**:// Code quality assessment

```typescriptload_methodology({

{  user_request: "assess AL code quality and maintainability"

  methodology_id: string;              // Required: Methodology identifier})

  constitutional_integration?: boolean; // Include constitutional governance```

  specialist_coordination?: boolean;   // Include multi-specialist coordination

  bc_version_context?: string;        // BC version-specific methodology adaptation**Response**:

  customization_layer?: string;       // Layer-based methodology customization```typescript

}{

```  methodology: {

    name: "Performance Optimization Methodology",

**Available Methodologies**:    description: "Systematic approach to identifying and resolving BC performance issues",

```typescript    phases: [

type MethodologyId =      {

  | "performance_optimization"         // Constitutional performance improvement        name: "analysis",

  | "security_review"                  // Security analysis with absolute authority        title: "Performance Analysis Phase",

  | "architecture_assessment"         // Architectural integrity validation        description: "Identify bottlenecks and performance issues",

  | "code_quality_improvement"        // Quality standards enforcement        duration_estimate: "2-4 hours",

  | "error_investigation"             // Systematic error resolution        deliverables: ["Performance baseline", "Bottleneck analysis", "Issue inventory"]

  | "api_design_review"               // RESTful API constitutional standards      },

  | "data_architecture_review"        // Data safety constitutional validation      {

  | "integration_planning"            // Integration pattern authority        name: "optimization",

  | "upgrade_planning"                // Version upgrade constitutional guidance        title: "Optimization Implementation Phase", 

  | "testing_strategy"                // Testing constitutional requirements        description: "Apply performance improvements",

  | "documentation_review"            // Documentation standards enforcement        duration_estimate: "4-8 hours",

  | "deployment_planning";            // Deployment constitutional standards        deliverables: ["Optimized code", "Performance improvements", "Validation results"]

```      }

    ],

**Output**: Systematic methodology with constitutional governance, specialist coordination patterns, and quality gate integration.    next_action: {

      phase: "analysis",

### `get_phase_guidance`      step: "baseline-establishment",

      description: "Establish performance baseline measurements"

**Purpose**: Get specific phase guidance within systematic methodology with constitutional validation and specialist authority.    }

  }

**Input Parameters**:}

```typescript```

{

  methodology_id: string;              // Required: Active methodology### `get_optimization_workflow`

  current_phase: number;               // Required: Current phase number

  constitutional_compliance?: boolean; // Include constitutional compliance guidance**Purpose**: Generate step-by-step optimization workflows for specific BC scenarios.

  specialist_authority?: string;      // Specific specialist authority for phase

  quality_gates?: string[];          // Constitutional quality gates for phase**Input Parameters**:

}```typescript

```{

  scenario: string;                 // Performance scenario (required)

**Output**: Phase-specific guidance with constitutional requirements, specialist authority, and systematic validation criteria.  target_performance?: string;      // Performance target

  constraints?: string[];           // Technical limitations

### `validate_completeness`  current_approach?: string;        // Current implementation details

}

**Purpose**: Validate methodology completeness with constitutional compliance and specialist approval requirements.```



**Input Parameters**:**Example Usage**:

```typescript```typescript

{// Report optimization workflow

  methodology_id: string;              // Required: Methodology to validateget_optimization_workflow({

  completed_phases: number[];          // Phases marked as completed  scenario: "slow report with large dataset",

  constitutional_compliance?: boolean; // Validate constitutional compliance  target_performance: "sub-5 second response time",

  specialist_approval?: string[];     // Required specialist approvals  constraints: ["Cannot modify base tables", "Must maintain backward compatibility"],

  quality_gate_validation?: boolean;  // Validate constitutional quality gates  current_approach: "Direct table joins with multiple FlowFields"

}})

``````



**Output**: Completeness validation with constitutional compliance status, specialist approval tracking, and quality gate enforcement.**Response**:

```typescript

## ⚙️ System Management Tools{

  workflow: {

System configuration and monitoring tools for constitutional governance, specialist management, and layer-based customization.    title: "Large Dataset Report Optimization",

    estimated_effort: "6-12 hours",

### `get_layer_info`    success_criteria: ["Response time < 5 seconds", "Memory usage optimized", "User experience improved"],

    steps: [

**Purpose**: Get information about configured layers with specialist customization and constitutional governance settings.      {

        step: 1,

**Input Parameters**:        title: "Analyze Current Performance",

```typescript        description: "Establish baseline and identify bottlenecks",

{        actions: [

  include_specialist_customization?: boolean; // Include specialist behavior customization          "Run performance profiler on current report",

  include_constitutional_config?: boolean;   // Include constitutional governance configuration          "Identify slowest queries and operations", 

  layer_type_filter?: string[];             // Filter by layer type          "Document current response times"

  priority_range?: [number, number];        // Filter by priority range        ],

}        tools_to_use: ["BC performance toolkit", "SQL Server profiler"],

```        duration: "1-2 hours"

      },

**Output**: Layer information with specialist customization, constitutional governance configuration, and priority hierarchy.      {

        step: 2,

### `get_configuration_status`        title: "Optimize Data Access Patterns",

        description: "Improve query efficiency and reduce data volume",

**Purpose**: Get current system configuration status including constitutional governance, specialist system, and workflow orchestration.        actions: [

          "Implement SetLoadFields for minimal data loading",

**Input Parameters**:          "Add appropriate SIFT keys for FlowField calculations",

```typescript          "Consider Query objects for complex aggregations"

{        ],

  include_constitutional_governance?: boolean; // Include constitutional system status        bc_patterns: ["setloadfields-optimization", "sift-key-design", "query-objects"],

  include_specialist_system?: boolean;        // Include specialist system status        duration: "3-4 hours"

  include_workflow_orchestration?: boolean;   // Include workflow orchestration status      }

  include_layer_hierarchy?: boolean;          // Include layer configuration status    ]

}  }

```}

```

**Output**: Comprehensive configuration status with constitutional governance, specialist authority, and workflow orchestration health.

### `get_phase_guidance`

### `get_system_analytics`

**Purpose**: Get detailed instructions and checklists for specific methodology phases.

**Purpose**: Get system analytics including constitutional compliance metrics, specialist effectiveness, and workflow orchestration performance.

**Input Parameters**:

**Input Parameters**:```typescript

```typescript{

{  phase_name: string;       // Phase identifier (required)

  time_period?: string;                // Analytics time period  step?: string;           // Specific step within phase (optional)

  constitutional_metrics?: boolean;   // Include constitutional compliance metrics}

  specialist_effectiveness?: boolean; // Include specialist performance metrics```

  workflow_performance?: boolean;     // Include workflow orchestration metrics

  quality_gate_analytics?: boolean;   // Include quality gate success/failure analytics**Example Usage**:

}```typescript

```// Get analysis phase guidance

get_phase_guidance({

**Output**: System analytics with constitutional governance effectiveness, specialist coordination success rates, and workflow orchestration performance metrics.  phase_name: "analysis"

})

## 🔗 Tool Integration Patterns

// Get specific step guidance

### Constitutional Workflow Exampleget_phase_guidance({

```typescript  phase_name: "performance",

// 1. Initiate constitutional workflow with MCP prompt  step: "baseline-establishment"

const workflow = await initiateWorkflow("Analyze Performance: Customer list loading slowly");})

```

// 2. Get constitutional status with specialist coordination

const status = await get_workflow_status({ workflow_id: workflow.id });### `validate_completeness`



// 3. Validate constitutional compliance**Purpose**: Check methodology completion against systematic framework and get next actions.

const compliance = await validate_constitutional_compliance({

  target: "Customer list performance optimization",**Input Parameters**:

  constitutional_scope: ["performance_standards", "data_safety"],```typescript

  specialist_authority: "bc_performance_analyst"{

});  phase: string;                    // Current methodology phase (required)

  completed_items: string[];        // List of completed tasks

// 4. Advance workflow with constitutional validation}

const progress = await advance_workflow({```

  workflow_id: workflow.id,

  phase_results: "Performance baseline established. Query optimization identified.",**Example Usage**:

  constitutional_compliance: {```typescript

    constraints_satisfied: true,validate_completeness({

    quality_gates_passed: true,  phase: "analysis",

    specialist_approval: true  completed_items: [

  }    "Performance baseline established",

});    "Query patterns analyzed", 

    "SIFT key usage reviewed"

// 5. Get specialist consultation for complex coordination  ]

const consultation = await consult_bc_specialist({})

  specialist_id: "bc_database_architect",```

  consultation_topic: "Table extension optimization validation",

  constitutional_scope: ["data_safety", "performance_standards"],## 🔄 Version Management Tools

  coordination_request: true

});### `check_version_compatibility`

```

**Purpose**: Check if patterns, practices, or features are compatible with specific BC versions.

### Multi-Specialist Coordination Example

```typescript**Input Parameters**:

// 1. Security review with absolute authority```typescript

const securityWorkflow = await initiateWorkflow("Conduct Security Review: API endpoints");{

  topic_id?: string;                // Topic to check (optional)

// 2. Architecture review with integrity validation  feature_name?: string;            // Feature to check (optional)  

const archWorkflow = await initiateWorkflow("Review Architecture: System modernization");  bc_version: string;               // Target BC version (required)

  include_migration_paths?: boolean; // Include upgrade guidance (default: false)

// 3. Coordinate specialists with constitutional hierarchy}

const coordination = await coordinate_specialists({```

  primary_authority: "bc_security_auditor",  // Absolute authority

  supporting_specialists: ["bc_solutions_architect", "bc_api_designer"],**Example Usage**:

  constitutional_constraints: ["security_compliance", "architectural_integrity"],```typescript

  coordination_scope: "comprehensive_system_review"// Check SIFT compatibility

});check_version_compatibility({

```  topic_id: "sift-technology-fundamentals",

  bc_version: "23.1",

---  include_migration_paths: true

})

*The 1.0.0 MCP Tools provide revolutionary constitutional governance with specialist-driven workflow orchestration. Experience systematic, validated development through constitutional constraints and specialist authority.*

// Check feature availability

## 🔗 Related Documentationcheck_version_compatibility({

  feature_name: "OData v4 batch operations",

- **[Specialists System](Specialists-System)** - Complete specialist documentation and constitutional authority  bc_version: "21.0"

- **[Methodology Framework](Methodology-Framework)** - Systematic workflows with constitutional governance})

- **[Best Practices](Best-Practices)** - Constitutional governance patterns and specialist coordination```

- **[Common Scenarios](Common-Scenarios)** - Real-world workflow orchestration examples

## 🤖 Specialist Tools

---

### `list_specialists`

*Ready to experience constitutional governance? Start with any MCP prompt in your compatible client and let the specialist system guide you through systematic, validated development workflows.*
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