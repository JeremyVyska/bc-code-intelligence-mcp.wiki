# Testing Guide

Comprehensive testing guide for BC Knowledge Base MCP Server covering unit testing, integration testing, end-to-end testing, performance testing, and quality assurance practices.

## 🧪 Testing Philosophy

### Testing Principles
```yaml
testing_principles:
  quality_assurance:
    description: "Testing as quality enabler, not just defect detection"
    implementation: "Shift-left testing, quality gates, continuous feedback"
    
  comprehensive_coverage:
    description: "Multi-layered testing strategy covering all aspects"
    implementation: "Unit, integration, E2E, performance, security testing"
    
  automation_first:
    description: "Automated testing for efficiency and consistency"
    implementation: "CI/CD integration, automated test execution, reporting"
    
  fast_feedback:
    description: "Quick feedback loops for rapid development"
    implementation: "Fast unit tests, parallel execution, incremental testing"
    
  production_readiness:
    description: "Testing that ensures production readiness"
    implementation: "Load testing, chaos engineering, monitoring validation"
```

### Testing Pyramid
```mermaid
graph TD
    subgraph "Testing Pyramid"
        E2E[End-to-End Tests<br/>10% - User scenarios]
        INT[Integration Tests<br/>20% - Component interaction]
        UNIT[Unit Tests<br/>70% - Individual components]
    end
    
    subgraph "Specialized Testing"
        PERF[Performance Tests]
        SEC[Security Tests]
        CHAOS[Chaos Tests]
        CONTRACT[Contract Tests]
    end
    
    UNIT --> INT
    INT --> E2E
    E2E --> PERF
    E2E --> SEC
    E2E --> CHAOS
    INT --> CONTRACT
```

## 🔧 Unit Testing

### Unit Test Structure
```typescript
// Example unit test structure
describe('KnowledgeManager', () => {
  let knowledgeManager: KnowledgeManager;
  let mockKnowledgeStore: jest.Mocked<KnowledgeStore>;
  let mockCacheService: jest.Mocked<CacheService>;
  let mockIndexService: jest.Mocked<IndexService>;
  
  beforeEach(() => {
    // Setup mocks
    mockKnowledgeStore = createMockKnowledgeStore();
    mockCacheService = createMockCacheService();
    mockIndexService = createMockIndexService();
    
    // Initialize system under test
    knowledgeManager = new KnowledgeManager(
      mockKnowledgeStore,
      mockCacheService,
      mockIndexService,
      createTestConfig()
    );
  });
  
  afterEach(() => {
    jest.clearAllMocks();
  });
  
  describe('searchKnowledge', () => {
    it('should return cached results when available', async () => {
      // Arrange
      const query: SearchQuery = {
        term: 'performance optimization',
        domain: 'performance',
        limit: 10
      };
      const expectedResults = createMockSearchResults(3);
      
      mockCacheService.get.mockResolvedValue(expectedResults);
      
      // Act
      const results = await knowledgeManager.searchKnowledge(query);
      
      // Assert
      expect(results).toEqual(expectedResults);
      expect(mockCacheService.get).toHaveBeenCalledWith(
        expect.stringContaining('search:performance optimization')
      );
      expect(mockIndexService.search).not.toHaveBeenCalled();
    });
    
    it('should search index when cache miss occurs', async () => {
      // Arrange
      const query: SearchQuery = {
        term: 'integration patterns',
        domain: 'integration'
      };
      const indexResults = createMockSearchResults(5);
      
      mockCacheService.get.mockResolvedValue(null);
      mockIndexService.search.mockResolvedValue(indexResults);
      
      // Act
      const results = await knowledgeManager.searchKnowledge(query);
      
      // Assert
      expect(results).toEqual(indexResults);
      expect(mockIndexService.search).toHaveBeenCalledWith(query, expect.any(Array));
      expect(mockCacheService.set).toHaveBeenCalledWith(
        expect.any(String),
        indexResults
      );
    });
    
    it('should handle empty search results gracefully', async () => {
      // Arrange
      const query: SearchQuery = { term: 'nonexistent pattern' };
      
      mockCacheService.get.mockResolvedValue(null);
      mockIndexService.search.mockResolvedValue([]);
      
      // Act
      const results = await knowledgeManager.searchKnowledge(query);
      
      // Assert
      expect(results).toEqual([]);
      expect(results).toHaveLength(0);
    });
    
    it('should validate query parameters', async () => {
      // Arrange
      const invalidQuery = { term: '' }; // Empty search term
      
      // Act & Assert
      await expect(knowledgeManager.searchKnowledge(invalidQuery))
        .rejects
        .toThrow('Search term cannot be empty');
    });
    
    it('should handle search service errors', async () => {
      // Arrange
      const query: SearchQuery = { term: 'test query' };
      const searchError = new Error('Index service unavailable');
      
      mockCacheService.get.mockResolvedValue(null);
      mockIndexService.search.mockRejectedValue(searchError);
      
      // Act & Assert
      await expect(knowledgeManager.searchKnowledge(query))
        .rejects
        .toThrow('Index service unavailable');
    });
  });
  
  describe('getPattern', () => {
    it('should retrieve pattern by ID', async () => {
      // Arrange
      const patternId = 'performance-opt-001';
      const expectedPattern = createMockPattern(patternId);
      
      mockKnowledgeStore.getPattern.mockResolvedValue(expectedPattern);
      
      // Act
      const pattern = await knowledgeManager.getPattern(patternId);
      
      // Assert
      expect(pattern).toEqual(expectedPattern);
      expect(mockKnowledgeStore.getPattern).toHaveBeenCalledWith(patternId);
    });
    
    it('should return null for non-existent pattern', async () => {
      // Arrange
      const patternId = 'non-existent-pattern';
      
      mockKnowledgeStore.getPattern.mockResolvedValue(null);
      
      // Act
      const pattern = await knowledgeManager.getPattern(patternId);
      
      // Assert
      expect(pattern).toBeNull();
    });
  });
});
```

### Test Utilities and Helpers
```typescript
// test-helpers.ts
export function createMockKnowledgeStore(): jest.Mocked<KnowledgeStore> {
  return {
    getPattern: jest.fn(),
    searchPatterns: jest.fn(),
    storePattern: jest.fn(),
    deletePattern: jest.fn(),
    getPatternMetadata: jest.fn()
  };
}

export function createMockPattern(id: string): Pattern {
  return {
    id,
    title: `Test Pattern ${id}`,
    domain: 'testing',
    bcVersions: ['BC22'],
    complexity: 'intermediate',
    tags: ['test', 'example'],
    content: {
      problem: 'Test problem description',
      solution: 'Test solution approach',
      implementation: 'Test implementation details',
      examples: [createMockCodeExample()],
      bestPractices: ['Test best practice'],
      relatedPatterns: []
    },
    metadata: {
      author: 'test-author',
      created: new Date('2024-01-01'),
      updated: new Date('2024-01-01'),
      version: '1.0.0',
      usageCount: 0,
      rating: 4.5,
      reviews: []
    },
    layerInfo: {
      sourceLayer: 'test-layer',
      priority: 50,
      overrides: [],
      dependencies: []
    }
  };
}

export function createMockSearchResults(count: number): SearchResult[] {
  return Array.from({ length: count }, (_, i) => ({
    pattern: createMockPattern(`test-pattern-${i}`),
    relevance: 0.9 - (i * 0.1),
    matchedFields: ['title', 'content']
  }));
}

export function createTestConfig(): KnowledgeConfig {
  return {
    cache: {
      enabled: true,
      defaultTtl: '1h',
      maxSize: '100MB'
    },
    search: {
      maxResults: 100,
      timeout: 5000,
      fuzzySearch: true
    },
    layers: {
      enabled: true,
      conflictResolution: 'priority'
    }
  };
}
```

### Test Configuration
```typescript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  
  // Test files
  testMatch: [
    '**/__tests__/**/*.test.ts',
    '**/?(*.)+(spec|test).ts'
  ],
  
  // Coverage configuration
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/**/*.d.ts',
    '!src/test-helpers/**',
    '!src/types/**'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  },
  
  // Setup and teardown
  setupFilesAfterEnv: ['<rootDir>/src/test-helpers/jest-setup.ts'],
  
  // Module resolution
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  
  // Performance
  maxWorkers: '50%',
  cache: true,
  
  // Reporting
  reporters: [
    'default',
    ['jest-junit', { outputDirectory: 'test-results', outputName: 'unit.xml' }],
    ['jest-html-reporters', { publicPath: 'test-results', filename: 'unit.html' }]
  ]
};
```

## 🔗 Integration Testing

### Integration Test Strategy
```typescript
// Integration test example
describe('Knowledge API Integration', () => {
  let app: Application;
  let testDb: TestDatabase;
  let testCache: TestCache;
  
  beforeAll(async () => {
    // Setup test environment
    testDb = await TestDatabase.create();
    testCache = await TestCache.create();
    
    app = await createTestApplication({
      database: testDb.connectionString,
      cache: testCache.connectionString,
      logLevel: 'error'
    });
    
    await app.start();
  });
  
  afterAll(async () => {
    await app.stop();
    await testDb.cleanup();
    await testCache.cleanup();
  });
  
  beforeEach(async () => {
    await testDb.reset();
    await testCache.reset();
    await seedTestData();
  });
  
  describe('POST /mcp/search', () => {
    it('should search knowledge successfully', async () => {
      // Arrange
      const searchRequest = {
        query: 'performance optimization',
        domain: 'performance',
        limit: 5
      };
      
      // Act
      const response = await request(app.server)
        .post('/mcp/search')
        .send(searchRequest)
        .expect(200);
      
      // Assert
      expect(response.body).toMatchObject({
        success: true,
        data: expect.arrayContaining([
          expect.objectContaining({
            pattern: expect.objectContaining({
              domain: 'performance'
            }),
            relevance: expect.any(Number)
          })
        ])
      });
      
      expect(response.body.data).toHaveLength(5);
    });
    
    it('should handle cache integration correctly', async () => {
      // First request should hit database
      const searchRequest = { query: 'caching patterns' };
      
      const response1 = await request(app.server)
        .post('/mcp/search')
        .send(searchRequest)
        .expect(200);
      
      // Verify cache was populated
      const cacheKey = generateCacheKey(searchRequest);
      const cachedResult = await testCache.get(cacheKey);
      expect(cachedResult).toBeDefined();
      
      // Second request should hit cache
      const response2 = await request(app.server)
        .post('/mcp/search')
        .send(searchRequest)
        .expect(200);
      
      expect(response1.body.data).toEqual(response2.body.data);
    });
    
    it('should respect layer overrides', async () => {
      // Setup layer override
      await testDb.insertLayerOverride({
        patternId: 'test-pattern-001',
        layer: 'custom-layer',
        priority: 90,
        overrideContent: {
          title: 'Overridden Pattern Title'
        }
      });
      
      // Search should return overridden content
      const response = await request(app.server)
        .post('/mcp/search')
        .send({ query: 'test pattern' })
        .expect(200);
      
      const foundPattern = response.body.data.find(
        (result: any) => result.pattern.id === 'test-pattern-001'
      );
      
      expect(foundPattern.pattern.title).toBe('Overridden Pattern Title');
    });
  });
  
  describe('Error handling integration', () => {
    it('should handle database connection failures', async () => {
      // Simulate database failure
      await testDb.simulateFailure();
      
      const response = await request(app.server)
        .post('/mcp/search')
        .send({ query: 'test query' })
        .expect(500);
      
      expect(response.body).toMatchObject({
        success: false,
        error: expect.objectContaining({
          code: 'DATABASE_ERROR'
        })
      });
    });
    
    it('should fallback when cache is unavailable', async () => {
      // Disable cache
      await testCache.simulateFailure();
      
      const response = await request(app.server)
        .post('/mcp/search')
        .send({ query: 'fallback test' })
        .expect(200);
      
      // Should still work, just slower
      expect(response.body.success).toBe(true);
    });
  });
});
```

### Database Integration Testing
```typescript
class TestDatabase {
  private connection: DatabaseConnection;
  
  static async create(): Promise<TestDatabase> {
    const testDb = new TestDatabase();
    await testDb.initialize();
    return testDb;
  }
  
  private async initialize(): Promise<void> {
    // Create test database schema
    this.connection = await createDatabaseConnection({
      host: 'localhost',
      port: 5432,
      database: `test_${Date.now()}`,
      username: 'test',
      password: 'test'
    });
    
    await this.connection.runMigrations();
  }
  
  async reset(): Promise<void> {
    // Clear all tables
    await this.connection.query('TRUNCATE TABLE patterns, specialists, methodologies');
  }
  
  async insertTestPattern(pattern: Partial<Pattern>): Promise<void> {
    await this.connection.query(
      'INSERT INTO patterns (id, title, domain, content) VALUES ($1, $2, $3, $4)',
      [pattern.id, pattern.title, pattern.domain, JSON.stringify(pattern.content)]
    );
  }
  
  async cleanup(): Promise<void> {
    await this.connection.close();
  }
}

// Test data seeding
async function seedTestData(): Promise<void> {
  const testPatterns = [
    {
      id: 'performance-001',
      title: 'Database Query Optimization',
      domain: 'performance',
      content: { /* ... */ }
    },
    {
      id: 'integration-001', 
      title: 'API Integration Patterns',
      domain: 'integration',
      content: { /* ... */ }
    }
  ];
  
  for (const pattern of testPatterns) {
    await testDb.insertTestPattern(pattern);
  }
}
```

## 🌐 End-to-End Testing

### E2E Test Framework
```typescript
// e2e-test-framework.ts
import { chromium, Browser, Page } from 'playwright';

class E2ETestFramework {
  private browser: Browser;
  private page: Page;
  
  async setup(): Promise<void> {
    this.browser = await chromium.launch({
      headless: process.env.CI === 'true',
      slowMo: 100
    });
    
    this.page = await this.browser.newPage();
    await this.page.goto('http://localhost:3000');
  }
  
  async teardown(): Promise<void> {
    await this.browser.close();
  }
  
  async searchKnowledge(query: string): Promise<SearchPageResult> {
    // Navigate to search page
    await this.page.click('[data-testid="search-input"]');
    await this.page.fill('[data-testid="search-input"]', query);
    await this.page.click('[data-testid="search-button"]');
    
    // Wait for results
    await this.page.waitForSelector('[data-testid="search-results"]');
    
    // Extract results
    const results = await this.page.$$eval(
      '[data-testid="search-result"]',
      elements => elements.map(el => ({
        title: el.querySelector('[data-testid="result-title"]')?.textContent,
        domain: el.querySelector('[data-testid="result-domain"]')?.textContent,
        relevance: el.querySelector('[data-testid="result-relevance"]')?.textContent
      }))
    );
    
    return { results };
  }
  
  async consultSpecialist(specialist: string, query: string): Promise<ConsultationResult> {
    await this.page.click('[data-testid="specialist-tab"]');
    await this.page.selectOption('[data-testid="specialist-select"]', specialist);
    await this.page.fill('[data-testid="consultation-input"]', query);
    await this.page.click('[data-testid="consult-button"]');
    
    // Wait for response
    await this.page.waitForSelector('[data-testid="consultation-response"]');
    
    const response = await this.page.textContent('[data-testid="consultation-response"]');
    return { response };
  }
}

// E2E test example
describe('BC Knowledge Base E2E Tests', () => {
  let framework: E2ETestFramework;
  
  beforeAll(async () => {
    framework = new E2ETestFramework();
    await framework.setup();
  });
  
  afterAll(async () => {
    await framework.teardown();
  });
  
  test('complete knowledge search workflow', async () => {
    // Search for performance patterns
    const searchResult = await framework.searchKnowledge('database performance');
    
    expect(searchResult.results).toHaveLength(3);
    expect(searchResult.results[0].title).toContain('performance');
    expect(searchResult.results[0].domain).toBe('performance');
  });
  
  test('specialist consultation workflow', async () => {
    // Consult performance expert
    const consultation = await framework.consultSpecialist(
      'performance_optimization_expert',
      'How to optimize slow running reports?'
    );
    
    expect(consultation.response).toContain('optimization');
    expect(consultation.response.length).toBeGreaterThan(100);
  });
  
  test('methodology execution workflow', async () => {
    // Test complete methodology execution
    await framework.page.click('[data-testid="methodology-tab"]');
    await framework.page.selectOption('[data-testid="methodology-select"]', 'performance_analysis');
    await framework.page.fill('[data-testid="scenario-input"]', 'slow dashboard loading');
    await framework.page.click('[data-testid="execute-button"]');
    
    // Wait for methodology completion
    await framework.page.waitForSelector('[data-testid="methodology-results"]', { timeout: 30000 });
    
    const results = await framework.page.textContent('[data-testid="methodology-results"]');
    expect(results).toContain('recommendations');
  });
});
```

### Cross-Browser Testing
```typescript
// cross-browser-tests.ts
const browsers = ['chromium', 'firefox', 'webkit'];

describe.each(browsers)('Cross-browser tests - %s', (browserName) => {
  let browser: Browser;
  let page: Page;
  
  beforeAll(async () => {
    browser = await playwright[browserName].launch();
    page = await browser.newPage();
  });
  
  afterAll(async () => {
    await browser.close();
  });
  
  test('knowledge search works across browsers', async () => {
    await page.goto('http://localhost:3000');
    await page.fill('[data-testid="search-input"]', 'performance');
    await page.click('[data-testid="search-button"]');
    
    await page.waitForSelector('[data-testid="search-results"]');
    const resultCount = await page.$$eval(
      '[data-testid="search-result"]',
      elements => elements.length
    );
    
    expect(resultCount).toBeGreaterThan(0);
  });
});
```

## 🚀 Performance Testing

### Load Testing
```typescript
// load-test.ts
import { Options } from 'k6/options';
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options: Options = {
  stages: [
    { duration: '2m', target: 10 },   // Ramp up to 10 users
    { duration: '5m', target: 50 },   // Ramp up to 50 users
    { duration: '10m', target: 100 }, // Ramp up to 100 users
    { duration: '5m', target: 100 },  // Stay at 100 users
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.05'],   // Error rate under 5%
  },
};

export default function() {
  // Test knowledge search endpoint
  const searchResponse = http.post('http://localhost:3000/mcp/search', 
    JSON.stringify({
      query: 'performance optimization',
      domain: 'performance',
      limit: 10
    }),
    {
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer test-token'
      }
    }
  );
  
  check(searchResponse, {
    'search status is 200': (r) => r.status === 200,
    'search response time < 200ms': (r) => r.timings.duration < 200,
    'search returns results': (r) => JSON.parse(r.body).data.length > 0,
  });
  
  // Test specialist consultation
  const consultationResponse = http.post('http://localhost:3000/mcp/consult',
    JSON.stringify({
      specialist: 'performance_optimization_expert',
      query: 'How to optimize database queries?',
      context: { bc_version: 'BC22' }
    }),
    {
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer test-token'
      }
    }
  );
  
  check(consultationResponse, {
    'consultation status is 200': (r) => r.status === 200,
    'consultation response time < 1000ms': (r) => r.timings.duration < 1000,
    'consultation returns advice': (r) => JSON.parse(r.body).data.advice.length > 0,
  });
  
  sleep(1);
}
```

### Stress Testing
```javascript
// stress-test.js
import http from 'k6/http';
import { check } from 'k6';

export let options = {
  stages: [
    { duration: '1m', target: 50 },   // Warm up
    { duration: '5m', target: 200 },  // Ramp up to stress level
    { duration: '10m', target: 300 }, // Push to breaking point
    { duration: '5m', target: 500 },  // Peak stress
    { duration: '2m', target: 0 },    // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'], // Allow higher latency under stress
    http_req_failed: ['rate<0.1'],     // Allow 10% error rate under stress
  },
};

export default function() {
  // Simulate various user behaviors under stress
  const scenarios = [
    () => searchKnowledge(),
    () => consultSpecialist(),
    () => executeMethodology(),
    () => getPattern()
  ];
  
  const scenario = scenarios[Math.floor(Math.random() * scenarios.length)];
  scenario();
}

function searchKnowledge() {
  const queries = [
    'performance optimization',
    'integration patterns',
    'security best practices',
    'testing strategies'
  ];
  
  const response = http.post('http://localhost:3000/mcp/search', 
    JSON.stringify({
      query: queries[Math.floor(Math.random() * queries.length)],
      limit: Math.floor(Math.random() * 20) + 1
    }),
    { headers: { 'Content-Type': 'application/json' } }
  );
  
  check(response, {
    'search under stress': (r) => r.status === 200 || r.status === 429,
  });
}
```

### Memory and Resource Testing
```typescript
// memory-test.ts
class MemoryProfiler {
  private snapshots: MemorySnapshot[] = [];
  
  async startProfiling(): Promise<void> {
    setInterval(() => {
      this.takeSnapshot();
    }, 1000);
  }
  
  private takeSnapshot(): void {
    const memUsage = process.memoryUsage();
    const snapshot: MemorySnapshot = {
      timestamp: Date.now(),
      heapUsed: memUsage.heapUsed,
      heapTotal: memUsage.heapTotal,
      external: memUsage.external,
      rss: memUsage.rss
    };
    
    this.snapshots.push(snapshot);
    
    // Check for memory leaks
    if (this.snapshots.length > 60) { // Last minute of data
      this.analyzeMemoryTrend();
    }
  }
  
  private analyzeMemoryTrend(): void {
    const recent = this.snapshots.slice(-60);
    const slope = this.calculateTrend(recent.map(s => s.heapUsed));
    
    if (slope > 1024 * 1024) { // Growing by more than 1MB per second
      console.warn('Potential memory leak detected');
    }
  }
}

// Resource monitoring test
describe('Resource Usage Tests', () => {
  let profiler: MemoryProfiler;
  
  beforeAll(async () => {
    profiler = new MemoryProfiler();
    await profiler.startProfiling();
  });
  
  test('memory usage remains stable under load', async () => {
    // Simulate sustained load
    const promises = [];
    for (let i = 0; i < 1000; i++) {
      promises.push(performKnowledgeSearch());
    }
    
    await Promise.all(promises);
    
    // Wait for garbage collection
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    const finalMemory = process.memoryUsage();
    expect(finalMemory.heapUsed).toBeLessThan(512 * 1024 * 1024); // 512MB limit
  });
});
```

## 🔒 Security Testing

### Security Test Suite
```typescript
// security-tests.ts
describe('Security Tests', () => {
  describe('Authentication Security', () => {
    test('should reject requests without authentication', async () => {
      const response = await request(app)
        .post('/mcp/search')
        .send({ query: 'test' })
        .expect(401);
      
      expect(response.body.error.code).toBe('UNAUTHORIZED');
    });
    
    test('should reject invalid tokens', async () => {
      const response = await request(app)
        .post('/mcp/search')
        .set('Authorization', 'Bearer invalid-token')
        .send({ query: 'test' })
        .expect(401);
    });
    
    test('should handle token expiration', async () => {
      const expiredToken = generateExpiredToken();
      
      const response = await request(app)
        .post('/mcp/search')
        .set('Authorization', `Bearer ${expiredToken}`)
        .send({ query: 'test' })
        .expect(401);
    });
  });
  
  describe('Input Validation Security', () => {
    test('should sanitize search queries', async () => {
      const maliciousQuery = '<script>alert("xss")</script>';
      
      const response = await request(app)
        .post('/mcp/search')
        .set('Authorization', `Bearer ${validToken}`)
        .send({ query: maliciousQuery })
        .expect(400);
      
      expect(response.body.error.code).toBe('INVALID_INPUT');
    });
    
    test('should prevent SQL injection attempts', async () => {
      const sqlInjection = "'; DROP TABLE patterns; --";
      
      const response = await request(app)
        .post('/mcp/search')
        .set('Authorization', `Bearer ${validToken}`)
        .send({ query: sqlInjection })
        .expect(400);
    });
    
    test('should limit request payload size', async () => {
      const largePayload = {
        query: 'a'.repeat(10 * 1024 * 1024) // 10MB string
      };
      
      const response = await request(app)
        .post('/mcp/search')
        .set('Authorization', `Bearer ${validToken}`)
        .send(largePayload)
        .expect(413); // Payload too large
    });
  });
  
  describe('Authorization Security', () => {
    test('should enforce role-based access control', async () => {
      const readOnlyToken = generateTokenWithRole('read-only');
      
      const response = await request(app)
        .post('/admin/patterns')
        .set('Authorization', `Bearer ${readOnlyToken}`)
        .send({ pattern: mockPattern })
        .expect(403);
    });
    
    test('should prevent privilege escalation', async () => {
      const userToken = generateTokenWithRole('user');
      
      const response = await request(app)
        .post('/admin/users')
        .set('Authorization', `Bearer ${userToken}`)
        .send({ user: mockUser })
        .expect(403);
    });
  });
  
  describe('Data Protection', () => {
    test('should not expose sensitive data in responses', async () => {
      const response = await request(app)
        .get('/api/patterns/test-pattern-001')
        .set('Authorization', `Bearer ${validToken}`)
        .expect(200);
      
      // Check that internal fields are not exposed
      expect(response.body.data).not.toHaveProperty('internalNotes');
      expect(response.body.data).not.toHaveProperty('authorEmail');
    });
    
    test('should sanitize error messages', async () => {
      // Trigger a database error
      await simulateDatabaseError();
      
      const response = await request(app)
        .post('/mcp/search')
        .set('Authorization', `Bearer ${validToken}`)
        .send({ query: 'test' })
        .expect(500);
      
      // Error message should not contain sensitive information
      expect(response.body.error.message).not.toContain('password');
      expect(response.body.error.message).not.toContain('connection string');
    });
  });
});
```

### Penetration Testing
```bash
#!/bin/bash
# penetration-test.sh

echo "Starting BC Knowledge Base Penetration Testing"

# OWASP ZAP automated security testing
echo "Running OWASP ZAP scan..."
zap-baseline.py -t http://localhost:3000 \
  -J zap-report.json \
  -r zap-report.html \
  -x zap-report.xml

# SQL injection testing with sqlmap
echo "Testing for SQL injection..."
sqlmap -u "http://localhost:3000/mcp/search" \
  --data='{"query":"test"}' \
  --headers="Content-Type: application/json" \
  --batch \
  --level=3 \
  --risk=2

# Security headers testing
echo "Checking security headers..."
curl -I http://localhost:3000 | grep -i "x-frame-options\|x-content-type-options\|x-xss-protection\|strict-transport-security"

# Authentication bypass testing
echo "Testing authentication bypass..."
curl -X POST http://localhost:3000/mcp/search \
  -H "Content-Type: application/json" \
  -d '{"query":"test"}' \
  --fail-with-body

# Rate limiting testing
echo "Testing rate limiting..."
for i in {1..100}; do
  curl -X POST http://localhost:3000/mcp/search \
    -H "Authorization: Bearer test-token" \
    -H "Content-Type: application/json" \
    -d '{"query":"test"}' &
done
wait

echo "Penetration testing completed. Check reports for findings."
```

## 📊 Test Automation & CI/CD

### CI/CD Pipeline Integration
```yaml
# .github/workflows/test.yml
name: Test Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run unit tests
        run: npm run test:unit
        
      - name: Upload test results
        uses: actions/upload-artifact@v3
        with:
          name: unit-test-results
          path: test-results/
          
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage/lcov.info
          
  integration-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
          
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379
          
  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Install Playwright
        run: npx playwright install
        
      - name: Start application
        run: npm run start:test &
        
      - name: Wait for application
        run: npx wait-on http://localhost:3000
        
      - name: Run E2E tests
        run: npm run test:e2e
        
      - name: Upload E2E results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: e2e-test-results
          path: test-results/e2e/
          
  performance-tests:
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install k6
        run: |
          sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
          echo "deb https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
          sudo apt-get update
          sudo apt-get install k6
          
      - name: Run performance tests
        run: k6 run tests/performance/load-test.js
        
      - name: Upload performance results
        uses: actions/upload-artifact@v3
        with:
          name: performance-test-results
          path: performance-results/
          
  security-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run security scan
        uses: securecodewarrior/github-action-add-sarif@v1
        with:
          sarif-file: security-scan-results.sarif
          
      - name: Run dependency check
        run: |
          npm audit --audit-level high
          npx snyk test --severity-threshold=high
```

### Test Reporting and Analytics
```typescript
// test-reporter.ts
class TestReporter {
  async generateComprehensiveReport(): Promise<TestReport> {
    const [unitResults, integrationResults, e2eResults, performanceResults] = 
      await Promise.all([
        this.parseUnitTestResults(),
        this.parseIntegrationTestResults(),
        this.parseE2ETestResults(),
        this.parsePerformanceTestResults()
      ]);
    
    return {
      summary: this.generateSummary([
        unitResults,
        integrationResults,
        e2eResults,
        performanceResults
      ]),
      coverage: await this.generateCoverageReport(),
      performance: performanceResults,
      trends: await this.generateTrendAnalysis(),
      recommendations: this.generateRecommendations()
    };
  }
  
  private generateSummary(results: TestResult[]): TestSummary {
    const totalTests = results.reduce((sum, r) => sum + r.total, 0);
    const passedTests = results.reduce((sum, r) => sum + r.passed, 0);
    const failedTests = totalTests - passedTests;
    
    return {
      totalTests,
      passedTests,
      failedTests,
      successRate: (passedTests / totalTests) * 100,
      executionTime: results.reduce((sum, r) => sum + r.duration, 0)
    };
  }
}
```

## 🔗 Related Documentation

- **[Contributing Guide](Contributing-Guide)** - How to contribute to testing
- **[Performance Optimization](Performance-Optimization)** - Performance testing strategies
- **[Security Considerations](Security-Considerations)** - Security testing requirements
- **[API Reference](API-Reference)** - API testing examples

---

*Comprehensive testing ensures the reliability, performance, and security of BC Knowledge Base MCP Server. This multi-layered testing approach provides confidence in the system's quality and readiness for production deployment.*