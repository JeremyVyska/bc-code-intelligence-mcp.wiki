# Configuration Examples

Comprehensive collection of real-world configuration examples for BC Knowledge Base MCP Server across different scenarios, environments, and organizational needs.

## 🎯 Configuration Overview

### Example Categories
```yaml
configuration_categories:
  development_environments:
    - "Local development setup"
    - "Team development environment"
    - "CI/CD pipeline integration"
    
  production_deployments:
    - "Single-tenant production"
    - "Multi-tenant enterprise"
    - "High-availability cluster"
    
  specialized_scenarios:
    - "Industry-specific configurations"
    - "Compliance-focused setups"
    - "Performance-optimized deployments"
    
  integration_patterns:
    - "VS Code extension integration"
    - "CI/CD workflow integration"
    - "External tool integrations"
```

## 🛠️ Development Environment Examples

### Local Development Setup
```yaml
# config/development.yaml
development_config:
  server:
    port: 3000
    host: "localhost"
    ssl_enabled: false
    
  knowledge:
    sources:
      local:
        enabled: true
        path: "./local-knowledge"
        watch_changes: true
        auto_reload: true
        
      git_repository:
        enabled: true
        url: "https://github.com/company/bc-knowledge"
        branch: "development"
        sync_interval: "5_minutes"
        
    cache:
      enabled: true
      provider: "memory"
      max_size: "100MB"
      ttl: "30_minutes"
      
  specialists:
    enabled: true
    custom_specialists:
      - name: "local_development_expert"
        description: "Specialized for local development patterns"
        prompt_template: "./specialists/dev-expert.md"
        
  methodologies:
    enabled: true
    methodology_paths:
      - "./methodologies/development"
      - "./methodologies/testing"
      
  logging:
    level: "debug"
    output: "console"
    format: "pretty"
    
  development_features:
    hot_reload: true
    debug_mode: true
    performance_profiling: false
    mock_external_services: true
```

### Team Development Environment
```yaml
# config/team-development.yaml
team_development:
  server:
    port: 3000
    ssl_enabled: true
    cert_path: "./certs/team-dev.crt"
    key_path: "./certs/team-dev.key"
    
  authentication:
    provider: "development_auth"
    bypass_auth: true  # Only for development!
    mock_users:
      - username: "dev1"
        role: "developer"
        teams: ["platform", "integration"]
      - username: "lead1"
        role: "team_lead"
        teams: ["platform"]
        
  knowledge:
    layering:
      corporate:
        enabled: true
        source: "git"
        url: "https://git.company.com/bc-knowledge/corporate"
        priority: 100
        
      team_shared:
        enabled: true
        source: "git"
        url: "https://git.company.com/bc-knowledge/team-platform"
        priority: 75
        
      experimental:
        enabled: true
        source: "local"
        path: "./team-experiments"
        priority: 25
        
  collaboration:
    knowledge_contributions:
      enabled: true
      approval_required: false
      auto_commit: true
      
    shared_sessions:
      enabled: true
      session_timeout: "8_hours"
      
  monitoring:
    enabled: true
    metrics: ["usage", "performance", "errors"]
    dashboard_url: "http://team-dashboard:3001"
```

### CI/CD Pipeline Integration
```yaml
# .github/workflows/bc-knowledge-integration.yml
name: BC Knowledge Base Integration

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  bc_knowledge_validation:
    runs-on: ubuntu-latest
    
    services:
      bc-knowledge:
        image: bc-knowledge/mcp-server:ci
        ports:
          - 3000:3000
        env:
          BCKB_MODE: ci_validation
          BCKB_CONFIG: |
            ci_validation:
              server:
                port: 3000
                
              knowledge:
                sources:
                  repository:
                    enabled: true
                    url: ${{ github.repository }}
                    branch: ${{ github.ref_name }}
                    
              validation:
                enabled: true
                strict_mode: true
                fail_on_warnings: true
                
              methodologies:
                auto_apply: true
                scenarios:
                  - "code_quality_check"
                  - "performance_validation"
                  - "security_scan"
                  
    steps:
      - uses: actions/checkout@v3
      
      - name: Validate BC Patterns
        run: |
          curl -X POST http://localhost:3000/mcp/validate \
            -H "Content-Type: application/json" \
            -d '{
              "source": "git_diff",
              "branch": "${{ github.ref_name }}",
              "base": "${{ github.base_ref || 'main' }}"
            }'
            
      - name: Generate Code Review
        run: |
          curl -X POST http://localhost:3000/mcp/review \
            -H "Content-Type: application/json" \
            -d '{
              "files": ["**/*.al", "**/*.json"],
              "focus": ["performance", "maintainability", "compliance"]
            }' > bc-review.json
            
      - name: Upload Results
        uses: actions/upload-artifact@v3
        with:
          name: bc-knowledge-results
          path: bc-review.json
```

## 🏢 Production Environment Examples

### Single-Tenant Production
```yaml
# config/production.yaml
production_config:
  server:
    port: 3000
    ssl_enabled: true
    cert_path: "/etc/ssl/certs/bc-knowledge.crt"
    key_path: "/etc/ssl/private/bc-knowledge.key"
    
  authentication:
    provider: "azure_ad"
    tenant_id: "${AZURE_TENANT_ID}"
    client_id: "${AZURE_CLIENT_ID}"
    client_secret: "${AZURE_CLIENT_SECRET}"
    
  knowledge:
    sources:
      corporate:
        enabled: true
        source: "azure_devops"
        organization: "company"
        project: "bc-knowledge"
        repository: "corporate-standards"
        sync_interval: "1_hour"
        
      external:
        enabled: true
        sources:
          - name: "microsoft_bc_docs"
            url: "https://docs.microsoft.com/dynamics365/business-central"
            sync_interval: "daily"
            
    storage:
      provider: "azure_blob"
      connection_string: "${AZURE_STORAGE_CONNECTION}"
      container: "bc-knowledge-prod"
      
    cache:
      provider: "redis"
      connection_string: "${REDIS_CONNECTION_STRING}"
      ttl: "24_hours"
      max_memory: "2GB"
      
  monitoring:
    enabled: true
    provider: "azure_monitor"
    instrumentation_key: "${APPLICATION_INSIGHTS_KEY}"
    
    metrics:
      - "response_times"
      - "error_rates"
      - "user_activity"
      - "knowledge_usage"
      
    alerting:
      enabled: true
      channels:
        - type: "email"
          recipients: ["ops-team@company.com"]
        - type: "slack"
          webhook: "${SLACK_WEBHOOK_URL}"
          
  security:
    encryption:
      data_at_rest: true
      data_in_transit: true
      
    audit_logging:
      enabled: true
      log_level: "comprehensive"
      retention: "7_years"
      
  backup:
    enabled: true
    frequency: "daily"
    retention: "90_days"
    destination: "azure_backup"
```

### Multi-Tenant Enterprise
```yaml
# config/enterprise-hub.yaml
enterprise_hub:
  server:
    mode: "enterprise_hub"
    port: 3000
    ssl_enabled: true
    
  multi_tenancy:
    enabled: true
    tenant_isolation: "strict"
    
    tenants:
      manufacturing:
        display_name: "Manufacturing Division"
        knowledge_sources:
          - "corporate_standards"
          - "manufacturing_processes"
          - "quality_management"
        custom_specialists:
          - "manufacturing_integration_expert"
          - "quality_control_specialist"
          
      retail:
        display_name: "Retail Division"  
        knowledge_sources:
          - "corporate_standards"
          - "retail_operations"
          - "customer_management"
        custom_specialists:
          - "retail_integration_expert"
          - "customer_experience_specialist"
          
      finance:
        display_name: "Finance Division"
        knowledge_sources:
          - "corporate_standards"
          - "financial_processes"
          - "regulatory_compliance"
        custom_specialists:
          - "financial_reporting_expert"
          - "compliance_specialist"
          
  knowledge_distribution:
    corporate_layer:
      enabled: true
      priority: 100
      auto_sync: true
      approval_required: true
      
    division_layers:
      sync_frequency: "hourly"
      conflict_resolution: "corporate_wins"
      
  governance:
    approval_workflows:
      corporate_changes:
        approvers: ["enterprise_architect", "cto"]
        auto_approve_minor: false
        
      division_changes:
        approvers: ["division_architect"]
        auto_approve_minor: true
        
  analytics:
    enterprise_dashboard: true
    cross_tenant_analytics: true
    compliance_reporting: true
```

### High-Availability Cluster
```yaml
# config/ha-cluster.yaml
high_availability:
  cluster:
    mode: "active_active"
    nodes: 3
    health_check_interval: "30s"
    
  load_balancing:
    algorithm: "round_robin"
    health_checks: true
    session_affinity: true
    
  database:
    provider: "postgresql_cluster"
    primary_node: "pg-primary"
    read_replicas: ["pg-replica-1", "pg-replica-2"]
    connection_pooling: true
    
  cache:
    provider: "redis_cluster"
    nodes: ["redis-1", "redis-2", "redis-3"]
    replication_factor: 2
    
  storage:
    provider: "distributed_storage"
    replication: "3x"
    consistency: "eventual"
    
  failover:
    automatic: true
    max_failover_time: "30s"
    health_check_timeout: "10s"
    
  monitoring:
    cluster_health: true
    node_performance: true
    automatic_scaling: true
```

## 🎨 Specialized Scenario Examples

### Manufacturing Industry Configuration
```yaml
# config/manufacturing-industry.yaml
manufacturing_config:
  industry_focus: "manufacturing"
  
  knowledge:
    domain_specialization:
      manufacturing_processes:
        enabled: true
        sources:
          - "shop_floor_integration_patterns"
          - "quality_control_procedures"
          - "regulatory_compliance_manufacturing"
          
      erp_integration:
        enabled: true
        focus_areas:
          - "production_planning"
          - "inventory_management"
          - "cost_accounting"
          
      iot_integration:
        enabled: true
        patterns:
          - "sensor_data_integration"
          - "real_time_monitoring"
          - "predictive_maintenance"
          
  specialists:
    manufacturing_experts:
      - name: "shop_floor_integration_expert"
        expertise: "Real-time data integration from manufacturing equipment"
        
      - name: "quality_management_specialist"
        expertise: "Quality control processes and compliance"
        
      - name: "production_optimization_expert"
        expertise: "Production efficiency and cost optimization"
        
  methodologies:
    manufacturing_specific:
      - "lean_manufacturing_implementation"
      - "six_sigma_quality_processes"
      - "just_in_time_inventory"
      
  compliance:
    standards:
      - "iso_9001"
      - "iso_14001"
      - "fda_regulations"
      
  reporting:
    kpis:
      - "overall_equipment_effectiveness"
      - "first_pass_yield"
      - "cycle_time_optimization"
```

### Compliance-Focused Setup
```yaml
# config/compliance-focused.yaml
compliance_configuration:
  regulatory_frameworks:
    sox_compliance:
      enabled: true
      controls:
        - "access_control_documentation"
        - "change_management_procedures"
        - "audit_trail_requirements"
        
    gdpr_compliance:
      enabled: true
      controls:
        - "data_protection_by_design"
        - "privacy_impact_assessments"
        - "data_subject_rights"
        
    industry_specific:
      healthcare: "hipaa"
      finance: "pci_dss"
      government: "fisma"
      
  audit_requirements:
    comprehensive_logging: true
    immutable_audit_trail: true
    real_time_monitoring: true
    
    audit_events:
      - "all_user_actions"
      - "system_configuration_changes"
      - "data_access_and_modifications"
      - "privileged_operations"
      
  data_governance:
    classification_required: true
    retention_policies: "strict"
    data_loss_prevention: true
    
  knowledge_management:
    compliance_validation:
      enabled: true
      automatic_scanning: true
      violation_alerts: true
      
    policy_enforcement:
      mandatory_reviews: true
      approval_workflows: true
      version_control: "comprehensive"
```

### Performance-Optimized Deployment
```yaml
# config/performance-optimized.yaml
performance_optimization:
  server:
    node_options: "--max-old-space-size=8192 --enable-source-maps"
    worker_processes: 8
    clustering: true
    
  caching:
    multi_layer:
      l1_memory:
        enabled: true
        max_size: "1GB"
        ttl: "1_hour"
        
      l2_redis:
        enabled: true
        cluster: true
        max_memory: "8GB"
        ttl: "24_hours"
        
      l3_disk:
        enabled: true
        path: "/fast-ssd/cache"
        max_size: "50GB"
        compression: true
        
  database:
    elasticsearch:
      cluster_size: 5
      heap_size: "16GB"
      index_optimization: true
      
    postgresql:
      connection_pool_size: 100
      shared_buffers: "8GB"
      effective_cache_size: "24GB"
      
  knowledge_processing:
    parallel_loading: true
    async_indexing: true
    batch_processing: true
    content_preloading: true
    
  monitoring:
    performance_profiling: true
    real_time_metrics: true
    automated_tuning: true
```

## 🔌 Integration Pattern Examples

### VS Code Extension Integration
```json
{
  "name": "bc-knowledge-integration",
  "version": "1.0.0",
  "contributes": {
    "configuration": {
      "title": "BC Knowledge Base",
      "properties": {
        "bcKnowledge.serverUrl": {
          "type": "string",
          "default": "http://localhost:3000",
          "description": "BC Knowledge Base MCP Server URL"
        },
        "bcKnowledge.authentication": {
          "type": "object",
          "properties": {
            "type": {
              "type": "string",
              "enum": ["none", "apikey", "oauth"],
              "default": "none"
            },
            "apiKey": {
              "type": "string",
              "description": "API Key for authentication"
            }
          }
        },
        "bcKnowledge.autoSuggestions": {
          "type": "boolean",
          "default": true,
          "description": "Enable automatic knowledge suggestions"
        },
        "bcKnowledge.contextualHelp": {
          "type": "boolean", 
          "default": true,
          "description": "Show contextual help based on current code"
        }
      }
    },
    "commands": [
      {
        "command": "bcKnowledge.searchKnowledge",
        "title": "Search Knowledge Base",
        "category": "BC Knowledge"
      },
      {
        "command": "bcKnowledge.consultSpecialist",
        "title": "Consult Specialist",
        "category": "BC Knowledge"
      },
      {
        "command": "bcKnowledge.runMethodology",
        "title": "Run Methodology",
        "category": "BC Knowledge"
      }
    ],
    "keybindings": [
      {
        "command": "bcKnowledge.searchKnowledge",
        "key": "ctrl+shift+k",
        "when": "editorTextFocus"
      }
    ]
  }
}
```

### Azure DevOps Pipeline Integration
```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main
      - develop
      - feature/*

pool:
  vmImage: 'ubuntu-latest'

variables:
  BCKB_SERVER_URL: 'https://bc-knowledge.company.com'
  BCKB_API_KEY: $(BCKnowledgeApiKey)

stages:
- stage: BCKnowledgeValidation
  displayName: 'BC Knowledge Validation'
  jobs:
  - job: CodeAnalysis
    displayName: 'BC Code Analysis'
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '18.x'
        
    - script: |
        npm install -g @bc-knowledge/cli
        bckb configure --server-url $(BCKB_SERVER_URL) --api-key $(BCKB_API_KEY)
      displayName: 'Setup BC Knowledge CLI'
      
    - script: |
        bckb analyze \
          --path $(Build.SourcesDirectory) \
          --format junit \
          --output bc-analysis.xml \
          --fail-on-high-severity
      displayName: 'Analyze BC Code'
      
    - task: PublishTestResults@2
      inputs:
        testResultsFormat: 'JUnit'
        testResultsFiles: 'bc-analysis.xml'
        testRunTitle: 'BC Knowledge Analysis'
        
  - job: MethodologyValidation
    displayName: 'Methodology Validation'
    steps:
    - script: |
        bckb methodology apply \
          --scenario "deployment_validation" \
          --environment "azure_devops" \
          --output methodology-results.json
      displayName: 'Apply Deployment Methodology'
      
    - script: |
        bckb report generate \
          --input methodology-results.json \
          --format html \
          --output methodology-report.html
      displayName: 'Generate Methodology Report'
      
    - task: PublishHtmlReport@1
      inputs:
        reportDir: '.'
        tabName: 'BC Methodology Report'
```

### GitHub Actions Integration
```yaml
# .github/workflows/bc-knowledge-workflow.yml
name: BC Knowledge Integration

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  BCKB_SERVER_URL: ${{ secrets.BCKB_SERVER_URL }}
  BCKB_API_KEY: ${{ secrets.BCKB_API_KEY }}

jobs:
  bc-knowledge-analysis:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      with:
        fetch-depth: 0
        
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Install BC Knowledge CLI
      run: npm install -g @bc-knowledge/cli
      
    - name: Configure BC Knowledge
      run: |
        bckb configure \
          --server-url ${{ env.BCKB_SERVER_URL }} \
          --api-key ${{ env.BCKB_API_KEY }}
          
    - name: Analyze changes
      run: |
        bckb analyze \
          --git-diff origin/main..HEAD \
          --focus performance,maintainability,security \
          --output bc-analysis.json
          
    - name: Generate recommendations
      run: |
        bckb recommend \
          --input bc-analysis.json \
          --scenario "pull_request_review" \
          --output recommendations.md
          
    - name: Comment on PR
      if: github.event_name == 'pull_request'
      uses: actions/github-script@v6
      with:
        script: |
          const fs = require('fs');
          const recommendations = fs.readFileSync('recommendations.md', 'utf8');
          
          await github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: `## BC Knowledge Base Recommendations\n\n${recommendations}`
          });
```

## 🌍 Environment-Specific Examples

### Docker Compose Development
```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  bc-knowledge:
    image: bc-knowledge/mcp-server:dev
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - BCKB_CONFIG_PATH=/app/config/development.yaml
    volumes:
      - ./config:/app/config
      - ./local-knowledge:/app/knowledge
      - ./logs:/app/logs
    depends_on:
      - redis
      - elasticsearch
      
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
      
  elasticsearch:
    image: elasticsearch:8.11.0
    ports:
      - "9200:9200"
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    volumes:
      - es-data:/usr/share/elasticsearch/data
      
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      
  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  redis-data:
  es-data:
  grafana-data:
```

### Kubernetes Production
```yaml
# k8s/production/bc-knowledge-deployment.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bc-knowledge-prod
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bc-knowledge-mcp
  namespace: bc-knowledge-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bc-knowledge-mcp
  template:
    metadata:
      labels:
        app: bc-knowledge-mcp
    spec:
      containers:
      - name: bc-knowledge-mcp
        image: bc-knowledge/mcp-server:v1.0.0
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: BCKB_CONFIG
          valueFrom:
            configMapKeyRef:
              name: bc-knowledge-config
              key: production.yaml
        - name: AZURE_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: azure-credentials
              key: client-secret
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: bc-knowledge-service
  namespace: bc-knowledge-prod
spec:
  selector:
    app: bc-knowledge-mcp
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bc-knowledge-ingress
  namespace: bc-knowledge-prod
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - bc-knowledge.company.com
    secretName: bc-knowledge-tls
  rules:
  - host: bc-knowledge.company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: bc-knowledge-service
            port:
              number: 80
```

## 🔗 Configuration Validation

### Configuration Schema Validation
```typescript
// config-schema.ts
import Joi from 'joi';

export const configSchema = Joi.object({
  server: Joi.object({
    port: Joi.number().port().default(3000),
    host: Joi.string().default('localhost'),
    ssl_enabled: Joi.boolean().default(false),
    cert_path: Joi.string().when('ssl_enabled', {
      is: true,
      then: Joi.required()
    }),
    key_path: Joi.string().when('ssl_enabled', {
      is: true, 
      then: Joi.required()
    })
  }).required(),
  
  authentication: Joi.object({
    provider: Joi.string().valid('none', 'azure_ad', 'okta', 'development_auth'),
    tenant_id: Joi.string().when('provider', {
      is: 'azure_ad',
      then: Joi.required()
    }),
    client_id: Joi.string().when('provider', {
      is: Joi.valid('azure_ad', 'okta'),
      then: Joi.required()
    })
  }),
  
  knowledge: Joi.object({
    sources: Joi.object().pattern(
      Joi.string(),
      Joi.object({
        enabled: Joi.boolean().default(true),
        source: Joi.string().valid('local', 'git', 'http', 'azure_devops'),
        priority: Joi.number().min(1).max(100)
      })
    ),
    cache: Joi.object({
      enabled: Joi.boolean().default(true),
      provider: Joi.string().valid('memory', 'redis'),
      max_size: Joi.string(),
      ttl: Joi.string()
    })
  }).required()
});
```

### Configuration Testing
```javascript
// config-test.js
const { configSchema } = require('./config-schema');
const yaml = require('js-yaml');
const fs = require('fs');

function validateConfiguration(configPath) {
  try {
    const configFile = fs.readFileSync(configPath, 'utf8');
    const config = yaml.load(configFile);
    
    const { error, value } = configSchema.validate(config, {
      allowUnknown: false,
      abortEarly: false
    });
    
    if (error) {
      console.error('Configuration validation failed:');
      error.details.forEach(detail => {
        console.error(`  - ${detail.path.join('.')}: ${detail.message}`);
      });
      return false;
    }
    
    console.log('Configuration validation passed');
    return true;
    
  } catch (err) {
    console.error(`Failed to load configuration: ${err.message}`);
    return false;
  }
}

// Validate all example configurations
const configPaths = [
  './config/development.yaml',
  './config/production.yaml',
  './config/enterprise-hub.yaml'
];

configPaths.forEach(path => {
  console.log(`\nValidating ${path}:`);
  validateConfiguration(path);
});
```

## 🔗 Related Documentation

- **[Basic Configuration](Basic-Configuration)** - Fundamental configuration concepts
- **[Enterprise Configuration](Enterprise-Configuration)** - Enterprise-specific configurations
- **[Layer System Overview](Layer-System-Overview)** - Knowledge layering configurations
- **[Specialists System](Specialists-System)** - Specialist configuration examples

---

*These configuration examples provide practical starting points for different scenarios. Copy and customize them based on your specific requirements and environment constraints.*