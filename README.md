# SEO + GEO Multi-Agent Platform 🚀

<div align="center">

![Platform Banner](https://img.shields.io/badge/SEO-GEO-blue?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-green?style=for-the-badge)

**An intelligent SEO + Generative Engine Optimization platform powered by AI multi-agent systems**

[Features](#-features) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Documentation](#-documentation)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [System Design](#-system-design)
- [Multi-Agent System](#-multi-agent-system)
- [Database Schema](#-database-schema)
- [Getting Started](#-getting-started)
- [Development](#-development)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Contributing](#-contributing)

---

## 🎯 Overview

The SEO + GEO Multi-Agent Platform is an intelligent system that helps website owners understand and improve their visibility across traditional search engines (Google, Bing) and emerging generative AI platforms (ChatGPT, Perplexity, Claude).

### Problem Statement

Most business owners struggle with:
- ❌ Understanding why their website isn't ranking
- ❌ Lack of visibility in LLM-based search (ChatGPT, Perplexity)
- ❌ No clear guidance on what to fix
- ❌ Technical complexity of existing SEO tools

### Our Solution

✅ **Automated Analysis** - 5 specialized AI agents analyze your website in 3 minutes  
✅ **Clear Insights** - Explanations adapted to your expertise level (Beginner/Normal/Professional)  
✅ **One-Click Fixes** - AI-generated content improvements ready to implement  
✅ **Continuous Monitoring** - Weekly tracking of rankings and GEO visibility  
✅ **Unique GEO Features** - First platform to optimize for LLM citation and visibility  

---

## ✨ Features

### Core Capabilities

| Feature | Description | Status |
|---------|-------------|--------|
| **SEO Analysis** | 50-page crawling, metadata audit, technical SEO checks | ✅ Planned |
| **GEO Optimization** | LLM citation tracking across ChatGPT, Perplexity, Claude | ✅ Planned |
| **Multi-Agent System** | 5 specialized agents working in parallel | ✅ Planned |
| **Hybrid UI** | Dashboard + conversational AI assistant | ✅ Implemented (UI) |
| **Content Generation** | AI-powered content improvements with before/after preview | ✅ Implemented (UI) |
| **Monitoring** | Weekly ranking checks + GEO visibility tracking | ✅ Implemented (UI) |
| **Free Tier** | 1 analysis/month, 10 pages, monthly monitoring | ✅ Implemented |

### Unique Features

🌟 **Generative Engine Optimization (GEO)**
- First platform to track LLM citations
- 100+ synthetic query testing
- Entity recognition scoring
- LLM-friendly content suggestions

🤖 **Adaptive AI Assistant**
- Expertise level selection (Beginner/Normal/Professional)
- Context-aware recommendations
- RAG-powered knowledge base

---

## 🏗️ Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE LAYER                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   Landing    │  │  Dashboard   │  │   Chat Assistant         │  │
│  │   Page       │  │  (Scores)    │  │   (Gemini AI)            │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
│         Next.js 15 App Router + TypeScript + Tailwind CSS           │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      API & BUSINESS LOGIC LAYER                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Next.js API Routes (Serverless)                  │  │
│  ├──────────────────────────────────────────────────────────────┤  │
│  │  /api/analyze    │  /api/chat     │  /api/monitoring         │  │
│  │  /api/content-fix│  /api/webhooks │  /api/export             │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    MULTI-AGENT ORCHESTRATION                         │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │                    LangGraph Workflow                       │    │
│  │  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────────┐    │    │
│  │  │ SEO  │  │ GEO  │  │Perf. │  │Comp. │  │Business  │    │    │
│  │  │Agent │  │Agent │  │Agent │  │Agent │  │Insights  │    │    │
│  │  └──────┘  └──────┘  └──────┘  └──────┘  └──────────┘    │    │
│  │      ▲         ▲         ▲         ▲           ▲           │    │
│  │      └─────────┴─────────┴─────────┴───────────┘           │    │
│  │               Google Gemini AI (LLM)                        │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA & STORAGE LAYER                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  PostgreSQL  │  │   Pinecone   │  │   S3 / R2                │  │
│  │  (Prisma)    │  │  (Vector DB) │  │   (File Storage)         │  │
│  │              │  │              │  │                          │  │
│  │ • Users      │  │ • Embeddings │  │ • PDFs                   │  │
│  │ • Analyses   │  │ • Knowledge  │  │ • Images                 │  │
│  │ • Scores     │  │ • RAG Data   │  │ • Exports                │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      EXTERNAL SERVICES LAYER                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   Clerk      │  │  Lighthouse  │  │   LLM APIs               │  │
│  │   (Auth)     │  │  (Perf.)     │  │   • ChatGPT              │  │
│  │              │  │              │  │   • Perplexity            │  │
│  └──────────────┘  └──────────────┘  │   • Claude               │  │
│                                       └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Request Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant LangGraph
    participant Agents
    participant DB
    participant LLMs

    User->>Frontend: Click "One-Click Diagnose"
    Frontend->>API: POST /api/analyze {url, userId}
    API->>DB: Check quota limits
    DB-->>API: Quota OK
    API->>LangGraph: Initialize workflow
    
    par Parallel Agent Execution
        LangGraph->>Agents: SEO Agent
        Agents->>Agents: Crawl website
        Agents->>DB: Store crawl data
        Agents-->>LangGraph: SEO Results
    and
        LangGraph->>Agents: GEO Agent
        Agents->>LLMs: Query ChatGPT/Perplexity/Claude
        LLMs-->>Agents: LLM Responses
        Agents->>DB: Store GEO data
        Agents-->>LangGraph: GEO Results
    and
        LangGraph->>Agents: Performance Agent
        Agents->>LLMs: Lighthouse API
        Agents-->>LangGraph: Performance Results
    and
        LangGraph->>Agents: Competitor Agent
        Agents->>Agents: Analyze competitors
        Agents-->>LangGraph: Competitor Results
    and
        LangGraph->>Agents: Business Insights
        Agents->>DB: Query knowledge base (RAG)
        Agents-->>LangGraph: Business Results
    end

    LangGraph->>LangGraph: Aggregate results
    LangGraph->>DB: Save analysis + scores
    LangGraph->>API: Analysis complete
    API->>Frontend: WebSocket: Progress updates
    Frontend->>User: Display scores + issues
```

---

## 🛠️ Tech Stack

### Frontend

```typescript
// Next.js 15 with App Router
├── Framework:     Next.js 15
├── Language:      TypeScript 5
├── Styling:       Tailwind CSS 4
├── UI Components: shadcn/ui (Radix UI)
├── State:         React Hooks + Context
└── Testing:       Jest + Playwright
```

### Backend

```typescript
// Serverless API
├── Runtime:       Next.js API Routes (Edge)
├── Authentication: Clerk
├── ORM:           Prisma
├── AI Framework:  LangGraph + LangChain
├── LLM:           Google Gemini
└── Crawling:      Playwright + Crawlee
```

### Data Layer

```yaml
Databases:
  - PostgreSQL: Structured data (users, analyses, scores)
  - Pinecone:   Vector embeddings (knowledge base, RAG)
  - Redis:      Caching (optional)

Storage:
  - AWS S3 / Cloudflare R2: File uploads (PDFs, images, exports)

External APIs:
  - Clerk:       Authentication
  - Gemini:      Primary LLM
  - ChatGPT:     GEO testing
  - Perplexity:  GEO testing
  - Claude:      GEO testing
  - Lighthouse:  Performance analysis
```

---

## 🤖 Multi-Agent System

### Agent Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    LANGGRAPH ORCHESTRATOR                        │
│                                                                  │
│  ┌────────────┐     State Manager                               │
│  │   Start    │───────────────────────────────────────┐         │
│  └────────────┘                                       │         │
│        │                                              ▼         │
│        ▼                                    ┌──────────────────┐│
│  ┌──────────────────────────────────────┐  │  Shared State:   ││
│  │    Agent Execution (Parallel)         │  │  • Website URL   ││
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐│  │  • User prefs    ││
│  │  │ SEO  │ │ GEO  │ │Perf. │ │Comp. ││  │  • Crawl data    ││
│  │  └──────┘ └──────┘ └──────┘ └──────┘│  │  • Scores        ││
│  │  ┌──────────────────────────────┐   │  │  • Issues found  ││
│  │  │  Business Insights Agent     │   │  └──────────────────┘│
│  │  └──────────────────────────────┘   │                       │
│  └──────────────────────────────────────┘                       │
│        │                                                        │
│        ▼                                                        │
│  ┌────────────┐                                                │
│  │  Aggregator│  Combines all agent results                    │
│  └────────────┘                                                │
│        │                                                        │
│        ▼                                                        │
│  ┌────────────┐                                                │
│  │   Scorer   │  Calculates final scores (0-100)               │
│  └────────────┘                                                │
│        │                                                        │
│        ▼                                                        │
│  ┌────────────┐                                                │
│  │    End     │  Returns results to API                        │
│  └────────────┘                                                │
└─────────────────────────────────────────────────────────────────┘
```

### Individual Agent Details

#### 1️⃣ SEO Agent

**Purpose:** Comprehensive website SEO audit

**Inputs:**
- Website URL
- Page limit (10 for free, 50 for paid)

**Process:**
```
1. Crawl website using Playwright
2. Extract metadata (title, description, open graph)
3. Analyze heading structure (H1-H6)
4. Check technical SEO (robots.txt, sitemap, canonical)
5. Identify broken links
6. Assess content quality (readability, word count)
7. Auto-detect 20 primary keywords
```

**Output:**
```json
{
  "seoScore": 72,
  "issues": [
    {
      "severity": "HIGH",
      "title": "Missing meta descriptions",
      "affectedPages": 15,
      "impact": "Reduces CTR in search results"
    }
  ],
  "recommendations": [...],
  "keywords": ["seo tools", "website optimizer", ...]
}
```

**Scoring Algorithm:**
```
SEO Score = (
  metadata_quality    * 0.20 +
  content_quality     * 0.25 +
  technical_seo       * 0.25 +
  link_structure      * 0.15 +
  mobile_friendliness * 0.15
) * 100
```

#### 2️⃣ GEO Agent (Generative Engine Optimization)

**Purpose:** Track visibility in LLM-based search

**Inputs:**
- Website URL
- Business context (from knowledge base)

**Process:**
```
1. Generate 100+ synthetic queries based on business
   Template: "What is [business_type] in [location]?"
   Customization: Insert actual business details

2. Query LLMs in parallel:
   - ChatGPT (via OpenAI API)
   - Perplexity (via API)
   - Claude (via Anthropic API)

3. Parse responses and check for:
   - Website citation (URL mentioned)
   - Business entity mention
   - Factual accuracy

4. Calculate entity recognition score:
   Score = (citation_freq * 0.4) +
           (mention_accuracy * 0.3) +
           (query_appearance_pct * 0.3)

5. Generate LLM-friendly content suggestions
```

**Output:**
```json
{
  "geoScore": 45,
  "llmVisibility": {
    "chatgpt": { "visibility": 0.65, "citations": 12 },
    "perplexity": { "visibility": 0.45, "citations": 8 },
    "claude": { "visibility": 0.50, "citations": 9 }
  },
  "entityRecognitionScore": 0.53,
  "suggestions": [
    "Add FAQ section with common questions",
    "Include structured data (schema.org)",
    "Improve entity clarity in About page"
  ]
}
```

#### 3️⃣ Performance Agent

**Purpose:** Analyze page speed and UX

**Integration:** Google Lighthouse API

**Metrics:**
- LCP (Largest Contentful Paint)
- FID (First Input Delay)
- CLS (Cumulative Layout Shift)
- Mobile usability score

#### 4️⃣ Competitor Agent

**Purpose:** Comparative analysis vs competitors

**Inputs:**
- User website
- Up to 3 competitor URLs (can include own site for self-comparison)

**Analysis:**
- SEO metric comparison
- Content gap identification
- UX/design differences
- Ranking advantages

#### 5️⃣ Business Insights Agent

**Purpose:** Extract business understanding from content

**Process:**
```
1. Analyze website + uploaded materials (PDFs, YouTube)
2. Use RAG to query knowledge base
3. Identify customer persona
4. Suggest missing pages (About, Testimonials, FAQ)
5. Evaluate product/service clarity
6. Recommend trust signals
```

**Output:**
- Business Clarity Score (0-100)
- Trust/Authority Score (0-100)

---

## 🗄️ Database Schema

### Core Models

```mermaid
erDiagram
    USER ||--o{ WEBSITE : owns
    USER ||--o{ ANALYSIS : performs
    USER ||--o{ CHAT_MESSAGE : sends
    WEBSITE ||--o{ ANALYSIS : analyzed_by
    WEBSITE ||--o{ COMPETITOR_URL : tracks
    WEBSITE ||--o{ KNOWLEDGE_BASE : has
    WEBSITE ||--o{ MONITORING_DATA : monitors
    ANALYSIS ||--o{ ISSUE : contains
    
    USER {
        uuid id PK
        string clerkId UK
        string email UK
        string expertiseLevel
        int analysesThisMonth
        int pagesAnalyzedThisMonth
    }
    
    WEBSITE {
        uuid id PK
        string url
        uuid userId FK
        boolean monitoringEnabled
        string monitoringFrequency
        int dataRetentionDays
    }
    
    ANALYSIS {
        uuid id PK
        uuid websiteId FK
        uuid userId FK
        string status
        int seoScore
        int geoScore
        int businessClarityScore
        int trustScore
        json seoResults
        json geoResults
    }
    
    ISSUE {
        uuid id PK
        uuid analysisId FK
        string title
        string severity
        string category
        text suggestedFix
    }
    
    KNOWLEDGE_BASE {
        uuid id PK
        uuid websiteId FK
        string type
        text content
        string embeddingId
    }
    
    MONITORING_DATA {
        uuid id PK
        uuid websiteId FK
        json keywordRankings
        json geoVisibility
        datetime recordedAt
    }
```

### Relationships

- **User** ↔ **Website**: One-to-Many
- **Website** ↔ **Analysis**: One-to-Many
- **Analysis** ↔ **Issue**: One-to-Many
- **Website** ↔ **KnowledgeBase**: One-to-Many (RAG storage)
- **Website** ↔ **MonitoringData**: One-to-Many (time series)

---

## 🚀 Getting Started

### Prerequisites

```bash
# Required
Node.js >= 18.0.0
npm >= 9.0.0
PostgreSQL >= 15
```

### Installation

```bash
# 1. Clone repository
git clone <repo-url>
cd seo-geo-platform

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp env.template .env.local
# Edit .env.local with your API keys

# 4. Initialize database
npm run db:generate
npm run db:push

# 5. Start development server
npm run dev
```

Visit `http://localhost:3000`

### Environment Variables

```env
# Required for production
DATABASE_URL="postgresql://..."
CLERK_SECRET_KEY="sk_..."
GEMINI_API_KEY="..."
PINECONE_API_KEY="..."

# Required for GEO features
OPENAI_API_KEY="..."
PERPLEXITY_API_KEY="..."
ANTHROPIC_API_KEY="..."

# Optional for testing
NEXT_PUBLIC_MOCK_MODE=true  # Use mock data
```

---

## 💻 Development

### Project Structure

```
seo-geo-platform/
├── app/                      # Next.js App Router
│   ├── (auth)/              # Protected routes
│   │   ├── dashboard/       
│   │   ├── monitoring/      
│   │   └── settings/        
│   ├── api/                 # API routes
│   │   ├── analyze/         
│   │   ├── chat/            
│   │   └── webhooks/        
│   ├── layout.tsx           
│   └── page.tsx             # Landing page
│
├── components/               # React components
│   ├── ui/                  # shadcn/ui primitives
│   ├── dashboard/           # Dashboard components
│   ├── chat/                # Chat interface
│   └── common/              # Shared components
│
├── lib/                      # Core business logic
│   ├── agents/              # AI agents
│   │   ├── seo-agent.ts
│   │   ├── geo-agent.ts
│   │   ├── performance-agent.ts
│   │   ├── competitor-agent.ts
│   │   └── business-insights-agent.ts
│   ├── db/                  
│   │   ├── prisma/          # Schema + migrations
│   │   └── vector/          # Pinecone utilities
│   ├── langraph/            # Multi-agent workflows
│   ├── utils/               # Helper functions
│   └── config.ts            
│
├── tests/                    # Test files (TDD)
│   ├── unit/                # Jest unit tests
│   ├── integration/         # API integration tests
│   └── e2e/                 # Playwright E2E tests
│
├── public/                   # Static assets
└── prisma/schema.prisma     # Database schema
```

### Development Commands

```bash
# Development
npm run dev          # Start dev server (turbopack)
npm run build        # Build for production
npm start            # Start production server

# Testing (TDD - 80% coverage required)
npm test             # Run unit tests
npm run test:watch   # Watch mode
npm run test:coverage # Generate coverage report
npm run test:e2e     # Run E2E tests

# Database
npm run db:generate  # Generate Prisma client
npm run db:push      # Push schema to DB
npm run db:studio    # Open Prisma Studio
npm run db:migrate   # Create migration

# Linting
npm run lint         # Run ESLint
```

### Coding Standards

```typescript
// 1. TDD Approach (MANDATORY)
// Write tests FIRST, then implementation

// Example: SEO Agent Test
describe('SEOAgent', () => {
  it('should analyze metadata correctly', async () => {
    const result = await seoAgent.analyzeMetadata(mockPage)
    expect(result.titlePresent).toBe(true)
    expect(result.descriptionLength).toBeGreaterThan(100)
  })
})

// 2. Type Safety
// Use TypeScript strict mode

interface AnalysisResult {
  seoScore: number
  issues: Issue[]
  recommendations: string[]
}

// 3. Error Handling
try {
  const result = await agent.analyze(url)
} catch (error) {
  if (error instanceof CrawlerBlockedError) {
    return handleBlockedCrawler()
  }
  throw error
}

// 4. Documentation
/**
 * Analyzes website SEO metrics
 * @param url - Website URL to analyze
 * @param options - Analysis options
 * @returns Promise with SEO score and issues
 */
async function analyzeSEO(
  url: string,
  options: AnalysisOptions
): Promise<AnalysisResult>
```

---

## 🧪 Testing

### Test-Driven Development (TDD)

**Coverage Target:** 80% minimum

### Test Structure

```typescript
// tests/unit/agents/seo-agent.test.ts
import { SEOAgent } from '@/lib/agents/seo-agent'

describe('SEOAgent', () => {
  let agent: SEOAgent
  
  beforeEach(() => {
    agent = new SEOAgent()
  })

  describe('analyzeMetadata', () => {
    it('should detect missing title tags', async () => {
      const html = '<html><head></head><body></body></html>'
      const result = await agent.analyzeMetadata(html)
      
      expect(result.issues).toContainEqual({
        severity: 'HIGH',
        title: 'Missing title tag'
      })
    })

    it('should validate meta description length', async () => {
      const html = '<html><head><meta name="description" content="Short"></head></html>'
      const result = await agent.analyzeMetadata(html)
      
      expect(result.issues).toContainEqual({
        severity: 'MEDIUM',
        title: 'Meta description too short'
      })
    })
  })

  describe('calculateSEOScore', () => {
    it('should return score between 0-100', async () => {
      const metrics = { /* mock metrics */ }
      const score = agent.calculateSEOScore(metrics)
      
      expect(score).toBeGreaterThanOrEqual(0)
      expect(score).toBeLessThanOrEqual(100)
    })
  })
})
```

### Running Tests

```bash
# Unit tests
npm test

# Watch mode (during development)
npm run test:watch

# Coverage report
npm run test:coverage
# Open coverage/lcov-report/index.html

# E2E tests
npm run test:e2e

# CI/CD (all tests)
npm run test:ci
```

---

## 🚢 Deployment

### Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy preview
vercel

# Deploy production
vercel --prod
```

### Environment Variables (Production)

Required in Vercel dashboard:
- `DATABASE_URL`
- `CLERK_SECRET_KEY`
- `GEMINI_API_KEY`
- `PINECONE_API_KEY`
- All LLM API keys

### Performance Optimizations

```typescript
// 1. Edge Runtime for API routes
export const runtime = 'edge'

// 2. Static site generation where possible
export const revalidate = 3600 // ISR with 1-hour revalidation

// 3. Image optimization
import Image from 'next/image'
<Image src="/logo.png" width={200} height={50} />

// 4. Code splitting
const DashboardChart = dynamic(() => import('./DashboardChart'), {
  loading: () => <Skeleton />
})

// 5. Caching strategy
const cacheData = await redis.get(`analysis:${websiteId}`)
if (cacheData && !isCacheExpired(cacheData)) {
  return JSON.parse(cacheData)
}
```

---

## 📊 Monitoring & Analytics

### Production Monitoring

```yaml
Services:
  - Sentry: Error tracking and performance monitoring
  - Vercel Analytics: Core Web Vitals, user metrics
  - Prisma Pulse: Database query monitoring
  - Uptime Robot: Service availability

Metrics to Track:
  - API response times (<500ms target)
  - Agent execution time (<3min target)
  - Database query performance
  - LLM API success rates (>95% target)
  - User engagement (NPS, retention)
```

### Logging

```typescript
// Structured logging
import { logger } from '@/lib/logger'

logger.info('Analysis started', {
  userId: user.id,
  websiteId: website.id,
  timestamp: new Date()
})

logger.error('Agent failed', {
  agent: 'SEOAgent',
  error: error.message,
  stack: error.stack
})
```

---

## 🤝 Contributing

### Development Workflow

```bash
# 1. Create feature branch
git checkout -b feature/new-agent

# 2. Write tests FIRST (TDD)
# 3. Implement feature
# 4. Ensure tests pass
npm test

# 5. Check coverage
npm run test:coverage

# 6. Create pull request
```

### Commit Convention

```
feat: Add GEO agent synthetic query generation
fix: Resolve crawler timeout on large sites
docs: Update architecture diagrams
test: Add unit tests for SEO scoring
refactor: Optimize LangGraph state management
```

---

## 📚 Documentation

- **[PRD](../Task/prd-seo-geo-multiagent-platform.md)** - Product Requirements
- **[Task Breakdown](../Task/development-task-breakdown.md)** - Sprint planning
- **[Wireframes](../wireframes.md)** - UI designs
- **[Setup Guide](./SETUP.md)** - Detailed setup instructions
- **[Frontend Testing](./FRONTEND-TESTING.md)** - UI testing guide

---

## 🔒 Security

```typescript
// 1. Input validation
import { z } from 'zod'

const urlSchema = z.string().url()
const validatedUrl = urlSchema.parse(userInput)

// 2. Rate limiting
import { rateLimit } from '@/lib/rate-limit'

await rateLimit.check(userId, 'analyze', 10) // 10 requests/hour

// 3. Row-level security
const website = await prisma.website.findFirst({
  where: {
    id: websiteId,
    userId: user.id // Ensure ownership
  }
})

// 4. File upload security
const allowedTypes = ['application/pdf', 'image/png', 'image/jpeg']
if (!allowedTypes.includes(file.type)) {
  throw new Error('Invalid file type')
}
```

---

## 📈 Roadmap

### MVP (Current)
- ✅ SEO Analysis
- ✅ GEO Tracking
- ✅ Dashboard UI
- ✅ Basic Monitoring

### Phase 2 (Q2 2025)
- 🔄 One-Click Auto-Publish (WordPress integration)
- 🔄 Advanced competitor analysis
- 🔄 White-label features
- 🔄 API access for developers

### Phase 3 (Q3 2025)
- 🔄 Mobile apps (iOS/Android)
- 🔄 Team collaboration
- 🔄 Multi-language support
- 🔄 Advanced reporting

---

## 📄 License

Proprietary - All rights reserved

---

## 👥 Team

Built with ❤️ using:
- Next.js
- LangGraph
- Google Gemini
- Prisma
- Tailwind CSS

---

<div align="center">

**[↑ Back to Top](#seo--geo-multi-agent-platform-)**

Made with 🚀 by the SEO GEO Team

</div>
