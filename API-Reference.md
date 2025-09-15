# API Reference

Comprehensive reference documentation for BC Knowledge Base MCP Server APIs, including Model Context Protocol implementation, knowledge management, specialists, and methodologies.

## 🔌 MCP Protocol Implementation

### Protocol Overview
```typescript
interface MCPProtocol {
  version: "2024-11-05";
  implementation: "bc-knowledge-mcp-server";
  
  supported_capabilities: {
    tools: boolean;
    resources: boolean;
    prompts: boolean;
    sampling: boolean;
  };
  
  connection_types: {
    stdio: "Standard input/output communication";
    websocket: "WebSocket-based communication";
    http: "HTTP-based communication";
  };
}
```

### Server Initialization
```typescript
// Initialize MCP Server
interface ServerInitialization {
  name: "bc-knowledge-mcp-server";
  version: string;
  capabilities: ServerCapabilities;
}

interface ServerCapabilities {
  tools?: {
    listChanged?: boolean;
  };
  resources?: {
    subscribe?: boolean;
    listChanged?: boolean;
  };
  prompts?: {
    listChanged?: boolean;
  };
  logging?: {};
  sampling?: {};
}

// Example initialization response
const serverInfo: ServerInitialization = {
  name: "bc-knowledge-mcp-server",
  version: "1.0.0",
  capabilities: {
    tools: { listChanged: true },
    resources: { subscribe: true, listChanged: true },
    prompts: { listChanged: true },
    logging: {},
    sampling: {}
  }
};
```

## 🛠️ Tools API

### Knowledge Search Tool
```typescript
interface KnowledgeSearchTool {
  name: "search_knowledge";
  description: "Search BC Knowledge Base for patterns, solutions, and best practices";
  
  inputSchema: {
    type: "object";
    properties: {
      query: {
        type: "string";
        description: "Search query for knowledge base";
      };
      domain?: {
        type: "string";
        description: "Knowledge domain filter";
        enum: ["performance", "architecture", "integration", "testing", "deployment"];
      };
      bc_version?: {
        type: "string";
        description: "Business Central version filter";
        enum: ["BC14", "BC15", "BC16", "BC17", "BC18", "BC19", "BC20", "BC21", "BC22"];
      };
      complexity?: {
        type: "string";
        description: "Complexity level filter";
        enum: ["beginner", "intermediate", "advanced", "expert"];
      };
      limit?: {
        type: "number";
        description: "Maximum number of results";
        default: 10;
        minimum: 1;
        maximum: 100;
      };
    };
    required: ["query"];
  };
}

// Usage example
const searchRequest = {
  name: "search_knowledge",
  arguments: {
    query: "optimize table performance",
    domain: "performance",
    bc_version: "BC22",
    complexity: "intermediate",
    limit: 5
  }
};

// Response format
interface KnowledgeSearchResponse {
  content: [
    {
      type: "text";
      text: string; // Formatted search results
    }
  ];
  
  isError?: boolean;
  _meta?: {
    total_results: number;
    search_time_ms: number;
    filters_applied: string[];
  };
}
```

### Specialist Consultation Tool
```typescript
interface SpecialistConsultationTool {
  name: "consult_specialist";
  description: "Get expert advice from BC specialists";
  
  inputSchema: {
    type: "object";
    properties: {
      specialist: {
        type: "string";
        description: "Specialist to consult";
        enum: [
          "performance_optimization_expert",
          "integration_architect", 
          "testing_specialist",
          "deployment_expert",
          "security_specialist",
          "business_process_analyst"
        ];
      };
      query: {
        type: "string";
        description: "Question or problem to discuss";
      };
      context?: {
        type: "object";
        properties: {
          bc_version?: { type: "string" };
          project_type?: { type: "string" };
          current_approach?: { type: "string" };
          constraints?: { type: "array"; items: { type: "string" } };
        };
      };
    };
    required: ["specialist", "query"];
  };
}

// Usage example
const consultationRequest = {
  name: "consult_specialist",
  arguments: {
    specialist: "performance_optimization_expert",
    query: "How can I optimize a report that processes 100,000+ records?",
    context: {
      bc_version: "BC22",
      project_type: "manufacturing_erp",
      current_approach: "Simple query with no filtering",
      constraints: ["Must maintain real-time data", "Memory limited to 4GB"]
    }
  }
};

// Response format
interface SpecialistConsultationResponse {
  content: [
    {
      type: "text";
      text: string; // Specialist advice and recommendations
    }
  ];
  
  _meta?: {
    specialist_used: string;
    confidence_score: number;
    related_patterns: string[];
    follow_up_suggestions: string[];
  };
}
```

### Methodology Execution Tool
```typescript
interface MethodologyExecutionTool {
  name: "run_methodology";
  description: "Execute systematic methodologies for BC optimization";
  
  inputSchema: {
    type: "object";
    properties: {
      methodology: {
        type: "string";
        description: "Methodology to execute";
        enum: [
          "performance_analysis",
          "security_review",
          "architecture_assessment",
          "code_quality_review",
          "deployment_readiness"
        ];
      };
      scenario: {
        type: "string";
        description: "Specific scenario or use case";
      };
      parameters?: {
        type: "object";
        properties: {
          depth?: {
            type: "string";
            enum: ["quick", "standard", "comprehensive"];
            default: "standard";
          };
          focus_areas?: {
            type: "array";
            items: { type: "string" };
          };
          constraints?: {
            type: "array";
            items: { type: "string" };
          };
        };
      };
    };
    required: ["methodology", "scenario"];
  };
}

// Usage example
const methodologyRequest = {
  name: "run_methodology",
  arguments: {
    methodology: "performance_analysis",
    scenario: "slow dashboard loading",
    parameters: {
      depth: "comprehensive",
      focus_areas: ["database_queries", "page_rendering", "data_loading"],
      constraints: ["production_environment", "no_downtime"]
    }
  }
};

// Response format
interface MethodologyExecutionResponse {
  content: [
    {
      type: "text";
      text: string; // Methodology results and recommendations
    }
  ];
  
  _meta?: {
    methodology_used: string;
    execution_time_ms: number;
    steps_completed: number;
    recommendations_count: number;
    priority_actions: string[];
  };
}
```

### Code Analysis Tool
```typescript
interface CodeAnalysisTool {
  name: "analyze_code";
  description: "Analyze AL code for patterns, issues, and improvements";
  
  inputSchema: {
    type: "object";
    properties: {
      code: {
        type: "string";
        description: "AL code to analyze";
      };
      analysis_type: {
        type: "string";
        description: "Type of analysis to perform";
        enum: ["quality", "performance", "security", "maintainability", "all"];
        default: "all";
      };
      bc_version?: {
        type: "string";
        description: "Target BC version for analysis";
      };
      context?: {
        type: "object";
        properties: {
          object_type?: { type: "string" };
          business_domain?: { type: "string" };
          performance_requirements?: { type: "string" };
        };
      };
    };
    required: ["code"];
  };
}

// Usage example
const codeAnalysisRequest = {
  name: "analyze_code",
  arguments: {
    code: `
      trigger OnRun()
      var
          Customer: Record Customer;
      begin
          Customer.SetRange(Blocked, Customer.Blocked::" ");
          if Customer.FindSet() then
              repeat
                  // Process customer
              until Customer.Next() = 0;
      end;
    `,
    analysis_type: "performance",
    bc_version: "BC22",
    context: {
      object_type: "report",
      business_domain: "sales",
      performance_requirements: "process_large_datasets"
    }
  }
};

// Response format
interface CodeAnalysisResponse {
  content: [
    {
      type: "text";
      text: string; // Analysis results and recommendations
    }
  ];
  
  _meta?: {
    analysis_type: string;
    issues_found: number;
    suggestions_count: number;
    complexity_score: number;
    performance_impact: "low" | "medium" | "high";
  };
}
```

## 📚 Resources API

### Knowledge Patterns Resource
```typescript
interface KnowledgePatternsResource {
  uri: "knowledge://patterns";
  name: "BC Knowledge Patterns";
  description: "Access to BC development patterns and best practices";
  mimeType: "application/json";
}

// Resource content format
interface PatternResource {
  patterns: Array<{
    id: string;
    title: string;
    domain: string;
    bc_versions: string[];
    complexity: "beginner" | "intermediate" | "advanced" | "expert";
    tags: string[];
    description: string;
    problem: string;
    solution: string;
    implementation: string;
    examples: Array<{
      title: string;
      code: string;
      description: string;
    }>;
    related_patterns: string[];
    best_practices: string[];
    performance_notes?: string;
    security_considerations?: string;
  }>;
  
  metadata: {
    total_patterns: number;
    last_updated: string;
    version: string;
  };
}
```

### Specialist Profiles Resource
```typescript
interface SpecialistProfilesResource {
  uri: "knowledge://specialists";
  name: "BC Specialist Profiles";
  description: "Information about available BC specialists";
  mimeType: "application/json";
}

// Resource content format
interface SpecialistProfilesResource {
  specialists: Array<{
    id: string;
    name: string;
    expertise: string;
    description: string;
    knowledge_domains: string[];
    bc_versions: string[];
    use_cases: string[];
    consultation_examples: Array<{
      query: string;
      response_summary: string;
    }>;
    related_specialists: string[];
  }>;
  
  metadata: {
    total_specialists: number;
    last_updated: string;
  };
}
```

### Methodology Catalog Resource
```typescript
interface MethodologyCatalogResource {
  uri: "knowledge://methodologies";
  name: "BC Methodology Catalog";
  description: "Available methodologies and workflows";
  mimeType: "application/json";
}

// Resource content format
interface MethodologyCatalog {
  methodologies: Array<{
    id: string;
    name: string;
    description: string;
    category: string;
    phases: Array<{
      name: string;
      description: string;
      steps: string[];
      deliverables: string[];
    }>;
    applicable_scenarios: string[];
    prerequisites: string[];
    estimated_duration: string;
    complexity: "low" | "medium" | "high";
    automation_level: "manual" | "semi_automated" | "fully_automated";
  }>;
  
  metadata: {
    total_methodologies: number;
    categories: string[];
    last_updated: string;
  };
}
```

## 🎯 Prompts API

### Pattern Discovery Prompt
```typescript
interface PatternDiscoveryPrompt {
  name: "discover_patterns";
  description: "Help discover relevant BC patterns for specific scenarios";
  
  arguments: [
    {
      name: "scenario";
      description: "The development scenario or challenge";
      required: true;
    },
    {
      name: "bc_version";
      description: "Target Business Central version";
      required: false;
    },
    {
      name: "constraints";
      description: "Any constraints or requirements";
      required: false;
    }
  ];
}

// Prompt template
const patternDiscoveryTemplate = `
You are a Business Central expert helping to discover relevant development patterns.

Scenario: {{scenario}}
BC Version: {{bc_version}}
Constraints: {{constraints}}

Based on this scenario, please:
1. Identify the most relevant BC development patterns
2. Explain why each pattern is suitable
3. Provide implementation guidance
4. Highlight any version-specific considerations
5. Suggest related patterns that might be useful

Focus on practical, proven solutions that align with BC best practices.
`;
```

### Code Review Prompt
```typescript
interface CodeReviewPrompt {
  name: "review_code";
  description: "Comprehensive AL code review with expert insights";
  
  arguments: [
    {
      name: "code";
      description: "AL code to review";
      required: true;
    },
    {
      name: "focus";
      description: "Review focus areas (performance, security, maintainability)";
      required: false;
    },
    {
      name: "context";
      description: "Additional context about the code's purpose";
      required: false;
    }
  ];
}

// Prompt template
const codeReviewTemplate = `
You are an expert AL developer conducting a thorough code review.

Code to Review:
\`\`\`al
{{code}}
\`\`\`

Focus Areas: {{focus}}
Context: {{context}}

Please provide a comprehensive review covering:

1. **Code Quality**
   - Readability and maintainability
   - Naming conventions
   - Code structure and organization

2. **Performance Analysis**
   - Potential performance issues
   - Optimization opportunities
   - Resource usage patterns

3. **Best Practices**
   - Alignment with BC development standards
   - Error handling and validation
   - Security considerations

4. **Recommendations**
   - Specific improvements
   - Alternative approaches
   - Related patterns to consider

Provide actionable feedback with specific examples and explanations.
`;
```

### Architecture Design Prompt
```typescript
interface ArchitectureDesignPrompt {
  name: "design_architecture";
  description: "Guide BC solution architecture design";
  
  arguments: [
    {
      name: "requirements";
      description: "Business and technical requirements";
      required: true;
    },
    {
      name: "scale";
      description: "Expected scale and performance requirements";
      required: false;
    },
    {
      name: "constraints";
      description: "Technical and business constraints";
      required: false;
    }
  ];
}

// Prompt template
const architectureDesignTemplate = `
You are a BC solution architect designing a scalable, maintainable solution.

Requirements: {{requirements}}
Scale: {{scale}}
Constraints: {{constraints}}

Please provide architectural guidance covering:

1. **Solution Architecture**
   - High-level component structure
   - Data flow and integration patterns
   - Scalability considerations

2. **Technical Design**
   - Object design patterns
   - Database architecture
   - Integration approach

3. **Implementation Strategy**
   - Development phases
   - Risk mitigation
   - Testing approach

4. **Best Practices**
   - Performance optimization
   - Security considerations
   - Maintenance planning

Focus on proven patterns and practical implementation guidance.
`;
```

## 🔍 Query Parameters & Filtering

### Standard Query Parameters
```typescript
interface StandardQueryParams {
  // Pagination
  limit?: number;          // Maximum results (1-100, default: 10)
  offset?: number;         // Results offset (default: 0)
  
  // Filtering
  domain?: string;         // Knowledge domain filter
  bc_version?: string;     // BC version filter
  complexity?: string;     // Complexity level filter
  tags?: string[];         // Tag-based filtering
  
  // Sorting
  sort_by?: "relevance" | "date" | "popularity" | "title";
  sort_order?: "asc" | "desc";
  
  // Response format
  format?: "detailed" | "summary" | "minimal";
  include_examples?: boolean;
  include_metadata?: boolean;
}

// Example usage
const queryParams = {
  limit: 20,
  domain: "performance",
  bc_version: "BC22",
  complexity: "intermediate",
  tags: ["optimization", "reports"],
  sort_by: "relevance",
  format: "detailed",
  include_examples: true
};
```

### Advanced Filtering
```typescript
interface AdvancedFiltering {
  // Date-based filtering
  created_after?: string;    // ISO 8601 date
  updated_after?: string;    // ISO 8601 date
  
  // Popularity filtering
  min_usage_count?: number;
  min_rating?: number;
  
  // Content filtering
  has_code_examples?: boolean;
  has_performance_notes?: boolean;
  has_security_notes?: boolean;
  
  // Pattern relationship filtering
  related_to?: string;       // Pattern ID
  excludes?: string[];       // Pattern IDs to exclude
  
  // Search modifiers
  exact_match?: boolean;
  fuzzy_search?: boolean;
  semantic_search?: boolean;
}
```

## 📊 Response Formats

### Standard Response Structure
```typescript
interface StandardResponse<T> {
  success: boolean;
  data: T;
  
  metadata?: {
    total_count?: number;
    page_count?: number;
    current_page?: number;
    execution_time_ms?: number;
    api_version?: string;
  };
  
  pagination?: {
    limit: number;
    offset: number;
    has_more: boolean;
    next_offset?: number;
  };
  
  error?: {
    code: string;
    message: string;
    details?: any;
  };
}
```

### Error Response Format
```typescript
interface ErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
    details?: any;
    request_id?: string;
    timestamp?: string;
  };
}

// Common error codes
enum ErrorCodes {
  INVALID_REQUEST = "INVALID_REQUEST",
  UNAUTHORIZED = "UNAUTHORIZED", 
  FORBIDDEN = "FORBIDDEN",
  NOT_FOUND = "NOT_FOUND",
  RATE_LIMITED = "RATE_LIMITED",
  INTERNAL_ERROR = "INTERNAL_ERROR",
  SERVICE_UNAVAILABLE = "SERVICE_UNAVAILABLE"
}
```

## 🔐 Authentication & Authorization

### API Authentication
```typescript
interface AuthenticationMethods {
  // For MCP clients
  mcp_client_auth: {
    method: "client_certificate";
    description: "Certificate-based authentication for MCP clients";
  };
  
  // For HTTP API
  api_key_auth: {
    method: "bearer_token";
    header: "Authorization: Bearer <api_key>";
    description: "API key-based authentication";
  };
  
  // For enterprise deployments
  oauth2_auth: {
    method: "oauth2";
    flows: ["authorization_code", "client_credentials"];
    scopes: ["read", "write", "admin"];
  };
}

// Example authentication headers
const authHeaders = {
  // API Key
  "Authorization": "Bearer your-api-key-here",
  
  // OAuth2 Token
  "Authorization": "Bearer your-oauth-token-here",
  
  // Custom headers
  "X-API-Version": "1.0",
  "X-Client-ID": "your-client-id"
};
```

### Permission Model
```typescript
interface PermissionModel {
  scopes: {
    "knowledge:read": "Read access to knowledge base";
    "knowledge:write": "Write access to knowledge base";
    "specialists:consult": "Access to specialist consultations";
    "methodologies:execute": "Execute methodologies";
    "admin:manage": "Administrative functions";
  };
  
  role_mappings: {
    viewer: ["knowledge:read"];
    contributor: ["knowledge:read", "knowledge:write"];
    developer: ["knowledge:read", "specialists:consult", "methodologies:execute"];
    admin: ["knowledge:read", "knowledge:write", "specialists:consult", "methodologies:execute", "admin:manage"];
  };
}
```

## 📈 Rate Limiting & Quotas

### Rate Limits
```typescript
interface RateLimits {
  // Per API key/client
  requests_per_minute: 60;
  requests_per_hour: 1000;
  requests_per_day: 10000;
  
  // Per endpoint type
  knowledge_search: "30 requests/minute";
  specialist_consultation: "10 requests/minute";
  methodology_execution: "5 requests/minute";
  
  // Enterprise limits
  enterprise_multiplier: 10; // 10x higher limits
  
  // Response headers
  headers: {
    "X-RateLimit-Limit": "60";
    "X-RateLimit-Remaining": "45";
    "X-RateLimit-Reset": "1640995200";
  };
}
```

### Quota Management
```typescript
interface QuotaManagement {
  // Usage tracking
  usage_metrics: {
    api_calls_total: number;
    api_calls_today: number;
    specialist_consultations: number;
    methodology_executions: number;
  };
  
  // Quota limits
  monthly_quotas: {
    free_tier: {
      api_calls: 1000;
      specialist_consultations: 50;
      methodology_executions: 10;
    };
    
    professional_tier: {
      api_calls: 10000;
      specialist_consultations: 500;
      methodology_executions: 100;
    };
    
    enterprise_tier: {
      api_calls: 100000;
      specialist_consultations: 5000;
      methodology_executions: 1000;
    };
  };
}
```

## 🔗 Related Documentation

- **[MCP Tools Reference](MCP-Tools-Reference)** - Detailed tool usage examples
- **[Configuration Examples](Configuration-Examples)** - API configuration examples
- **[Security Considerations](Security-Considerations)** - API security details
- **[Performance Optimization](Performance-Optimization)** - API performance tuning

---

*This API reference provides comprehensive documentation for integrating with BC Knowledge Base MCP Server. For the latest updates and interactive documentation, visit our [API Documentation Portal](https://docs.bc-knowledge.org/api).*