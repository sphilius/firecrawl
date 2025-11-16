# Firecrawl - AI Assistant Development Guide

## Project Overview

**Firecrawl** is an enterprise-grade web scraping and crawling API service that transforms websites into clean, LLM-ready data formats. Built by Mendable.ai, it empowers AI applications with structured data extraction capabilities through a sophisticated, production-ready platform.

**Repository**: https://github.com/mendableai/firecrawl
**License**: AGPL-3.0 (core), MIT (SDKs)
**Current Status**: Active development, not fully ready for self-hosted deployment yet

## Core Purpose

Firecrawl solves the complex problem of extracting clean, structured data from websites for AI/LLM consumption. It handles the "hard stuff": proxies, anti-bot mechanisms, dynamic JavaScript-rendered content, output parsing, and orchestration.

### Key Capabilities

1. **Scrape** - Extract content from single URLs in multiple formats (markdown, HTML, JSON, screenshots)
2. **Crawl** - Recursively scrape all accessible subpages of a website
3. **Map** - Rapidly discover all URLs on a website
4. **Search** - Web search with automatic content extraction from results
5. **Extract** - AI-powered structured data extraction with schema validation
6. **Batch Scraping** - Asynchronous processing of thousands of URLs
7. **Deep Research** - Advanced research capabilities across websites

## Architecture Overview

### Monorepo Structure

```
firecrawl/
├── apps/
│   ├── api/                    # Main Node.js/Express API server (TypeScript)
│   │   ├── src/
│   │   │   ├── controllers/    # API endpoint handlers
│   │   │   ├── services/       # Core services (queue-worker, billing, etc.)
│   │   │   ├── scraper/        # Scraping engines and logic
│   │   │   ├── lib/            # Shared utilities
│   │   │   └── routes/         # API route definitions
│   │   └── sharedLibs/         # Performance-critical native libraries
│   │       ├── go-html-to-md/  # Go library for HTML→Markdown
│   │       ├── html-transformer/ # Rust library for HTML transformation
│   │       └── pdf-parser/     # Rust library for PDF parsing
│   ├── playwright-service-ts/  # Dedicated Playwright microservice
│   ├── python-sdk/             # Python SDK (v2.12.0)
│   ├── js-sdk/                 # JavaScript/TypeScript SDK (v1.29.0)
│   ├── rust-sdk/               # Rust SDK (v1.2.0)
│   ├── test-suite/             # Comprehensive testing suite
│   ├── ui/                     # User interface components
│   └── www/                    # Marketing/docs website (coming soon)
├── examples/                   # 50+ integration examples
└── docker-compose.yaml         # Multi-service deployment config
```

### Technology Stack

**Backend**:
- Node.js 22+ with TypeScript
- Express.js with WebSocket support
- BullMQ + Redis for job queuing
- Supabase (PostgreSQL) for optional authentication/logging
- Sentry for error tracking
- PostHog for analytics

**Scraping Engines** (multiple strategies):
- **fetch** - Basic HTTP requests
- **playwright** - Headless browser for JS-rendered content
- **fire-engine** - Advanced anti-bot bypass (cloud only)
- **pdf** - PDF document parsing
- **docx** - Word document parsing

**AI/LLM Integration**:
- OpenAI (GPT models)
- Anthropic (Claude)
- Google (Gemini, Vertex AI)
- Groq, Fireworks, DeepInfra
- Ollama (local models)
- Cohere, OpenRouter

**Infrastructure**:
- Docker Compose for local/self-hosted deployment
- Kubernetes support
- Fly.io deployment ready
- Multi-language optimization (Node.js, Go, Rust)

### Microservices Architecture

The system deploys as 4 core services:

1. **API Service** - REST API endpoints, request handling
2. **Worker Service** - Background job processing (crawls, batch scrapes)
3. **Playwright Service** - Dedicated headless browser service
4. **Redis** - Queue management, caching, rate limiting

## What's Been Done

### Core Features (Production-Ready)

✅ **Scraping & Crawling**
- Single URL scraping with multiple output formats
- Recursive crawling with depth control
- URL mapping and discovery
- Robots.txt compliance
- Custom headers and authentication support
- Proxy support with authentication

✅ **Advanced Extraction**
- AI-powered structured data extraction
- Schema-based validation (Zod/Pydantic)
- Prompt-based extraction without schemas
- Multi-page extraction with wildcards
- LLM extraction with multiple provider support

✅ **Content Processing**
- HTML to Markdown conversion
- PDF parsing (with LlamaParse integration)
- DOCX parsing
- Screenshot capture
- Link extraction
- Metadata extraction

✅ **Enterprise Features**
- Batch scraping (thousands of URLs)
- Job queue management with BullMQ
- Rate limiting and resource management
- Webhook notifications
- Idempotency key support
- WebSocket status updates
- Credit/billing system
- Event ledger system

✅ **Developer Experience**
- Multi-language SDKs (Python, JavaScript, Rust, Go)
- Comprehensive API documentation
- 50+ integration examples
- LangChain, LlamaIndex, Crew.ai integration
- No-code integrations (Zapier, Dify, Flowise)
- Bull Queue Admin UI

✅ **Deployment**
- Docker Compose setup
- Kubernetes manifests
- CI/CD with GitHub Actions
- Fly.io deployment
- Self-hosting documentation

### Recent Developments (Last 30 Commits)

**New Features**:
- Ledger events system for audit trails (#1728)
- Screenshot quality improvements (#1721)
- Batch scraping maxConcurrency support (#1705)
- PDF action parameter in SDKs (#1722, #1720, #1713)
- Liveness checks in worker queueing (#1725)
- International URL validation support (#1717)

**Improvements**:
- Proxy usage optimization (#1727)
- DNS resolution error messages (#1724)
- TLS verification error handling (#1723)
- Job expiration handling (#1716)
- Concurrency limit logging fixes (#1709, #1708)
- Google Cloud Storage optimization (#1706)

**Bug Fixes**:
- JSON format fixes in search API (#1729)
- Extract API caching issues (#1712)
- Crawler filterURL unreachable code (#1719)
- PDF parsing bugs (#1704)
- Credit variable scope collision (#1703)

## What's Worked Well

### Successes

1. **Modular Architecture**: Clean separation between API, workers, and specialized services makes scaling and maintenance straightforward

2. **Multi-Engine Scraping**: Fallback strategy between fetch → playwright → fire-engine provides reliability across different website types

3. **Queue-Based Processing**: BullMQ integration handles async operations, retries, and job management efficiently

4. **Multi-Language Optimization**: Using Go for HTML-to-Markdown and Rust for PDF/HTML transformation significantly improves performance

5. **AI Provider Flexibility**: Supporting 10+ LLM providers allows users to choose cost/performance tradeoffs

6. **Comprehensive SDK Coverage**: Python, JavaScript, Rust, and Go SDKs with feature parity

7. **Developer Ecosystem**: 50+ examples and integrations with major AI frameworks (LangChain, LlamaIndex)

8. **Resource Management**: CPU/RAM monitoring and worker liveness checks prevent resource exhaustion

## What Hasn't Worked / Known Limitations

### Current Challenges

1. **Self-Hosting Readiness**
   - Status: "Not fully ready for self-hosted deployment" (README.md:40)
   - Still integrating custom modules into monorepo
   - Limited documentation for production self-hosting
   - Supabase setup not configurable in self-hosted instances

2. **Fire-Engine Access**
   - Advanced anti-bot features only available in cloud version
   - Self-hosted instances limited to fetch and Playwright engines
   - IP blocking and robot detection mechanisms unavailable

3. **Code Technical Debt**
   - 20+ files with TODO/FIXME/HACK comments in API source
   - Unreachable code in crawler filterURL method (fixed in #1719)
   - Some legacy patterns from v0 API still present

4. **Authentication & Authorization**
   - Full authentication requires Supabase setup
   - Self-hosted instances typically run without authentication
   - API key management not fully documented for self-hosting

5. **Monitoring & Observability**
   - PostHog, Sentry, and Slack integrations optional
   - Limited built-in monitoring for self-hosted deployments
   - Bull Queue UI requires manual authentication key setup

6. **Testing Coverage**
   - Tests require authentication bypass for local development
   - E2E tests separated between auth/no-auth variants
   - Some production tests skip scraper tests (`test:prod`)

## What's Next To Do

### High-Priority Items

1. **Complete Self-Hosting Support**
   - Finalize monorepo module integration
   - Improve self-hosting documentation
   - Simplify authentication for self-hosted instances
   - Add production-ready configuration templates

2. **Technical Debt Resolution**
   - Address TODO/FIXME items in codebase
   - Refactor legacy v0 API code
   - Improve test coverage and organization
   - Consolidate error handling patterns

3. **Documentation Improvements**
   - Production deployment best practices
   - Scaling guidelines (horizontal/vertical)
   - Troubleshooting guide expansion
   - API reference completeness

4. **Feature Enhancements**
   - Actions API (click, scroll, input) - currently cloud-only
   - Improved error recovery mechanisms
   - Better rate limit customization
   - Enhanced job prioritization

5. **Performance Optimization**
   - Reduce memory footprint for large crawls
   - Optimize job queue performance
   - Improve concurrent scraping efficiency
   - Better caching strategies

6. **Developer Experience**
   - CLI tool for local development/testing
   - Better local debugging tools
   - Improved error messages
   - SDK documentation improvements

### Medium-Priority Items

1. **Infrastructure**
   - Kubernetes Helm charts
   - Terraform/IaC templates
   - Multi-region deployment guides
   - Load balancing strategies

2. **Monitoring & Reliability**
   - Built-in health check endpoints
   - Prometheus metrics export
   - Grafana dashboard templates
   - Circuit breaker patterns

3. **Additional Integrations**
   - More no-code platform integrations
   - Additional LLM framework support
   - Database connector integrations

4. **Feature Additions**
   - Scheduled crawls/scrapes
   - Content change detection
   - Advanced filtering rules
   - Custom extraction pipeline support

## Development Workflow

### Getting Started Locally

1. **Prerequisites**:
   - Node.js 22+
   - pnpm (package manager)
   - Redis
   - Docker (optional, for full stack)

2. **Environment Setup**:
   ```bash
   cd apps/api
   cp .env.example .env
   # Edit .env with required values
   pnpm install
   ```

3. **Running Services** (3 terminals):
   ```bash
   # Terminal 1: Redis
   redis-server

   # Terminal 2: Workers
   cd apps/api && pnpm run workers

   # Terminal 3: API Server
   cd apps/api && pnpm run start
   ```

4. **Docker Compose** (alternative):
   ```bash
   docker compose up
   ```

### Testing

```bash
# Local tests without authentication
npm run test:local-no-auth

# Production tests with authentication
npm run test:prod

# Full test suite
npm run test:full
```

### Key Files to Understand

**Entry Points**:
- `apps/api/src/index.ts` - API server initialization
- `apps/api/src/services/queue-worker.ts` - Worker service (50KB+)
- `apps/api/src/routes/v1.ts` - API v1 routes (10KB+)

**Core Logic**:
- `apps/api/src/scraper/WebScraper/` - Main crawler implementation
- `apps/api/src/scraper/scrapeURL/` - URL scraping with multiple engines
- `apps/api/src/lib/LLM-extraction/` - AI extraction logic
- `apps/api/src/services/queue-jobs.ts` - Job creation utilities

**Controllers**:
- `apps/api/src/controllers/v1/scrape.ts` - Scrape endpoint
- `apps/api/src/controllers/v1/crawl.ts` - Crawl endpoint
- `apps/api/src/controllers/v1/extract.ts` - Extract endpoint
- `apps/api/src/controllers/v1/batch-scrape.ts` - Batch endpoint

### Contributing Guidelines

See `CONTRIBUTING.md` for full details:

1. Fork repository
2. Create feature branch
3. Make changes with tests
4. Run tests: `npm run test:local-no-auth`
5. Submit PR with clear description

**Important**: Users must respect websites' policies, robots.txt, and terms of use.

## Project Statistics

- **Total Source Files**: ~363 TypeScript/JavaScript files
- **API Source Code**: ~10,860 lines of TypeScript
- **Active Development**: 19+ commits in recent history
- **Project Size**: 46MB
- **Integrations**: 50+ examples in `/examples/`
- **Supported Languages**: 4 SDK languages

## Deployment Targets

**Supported Platforms**:
- Docker Compose (local development, self-hosting)
- Kubernetes (production cluster deployment)
- Fly.io (managed cloud deployment)
- Custom VPS/dedicated servers

**Cloud Service**: Available at https://firecrawl.dev with additional features:
- Fire-engine anti-bot mechanisms
- Advanced proxy management
- Managed infrastructure
- Higher rate limits
- SLA guarantees

## Resources

**Documentation**:
- Main docs: https://docs.firecrawl.dev
- API reference: https://docs.firecrawl.dev/api-reference/introduction
- Self-hosting: `SELF_HOST.md`
- Contributing: `CONTRIBUTING.md`

**Community**:
- Discord: https://discord.com/invite/gSmWdAkdwd
- Twitter/X: @firecrawl_dev
- GitHub Issues: https://github.com/mendableai/firecrawl/issues

**SDKs**:
- Python: https://docs.firecrawl.dev/sdks/python
- Node.js: https://docs.firecrawl.dev/sdks/node
- Go: https://docs.firecrawl.dev/sdks/go
- Rust: https://docs.firecrawl.dev/sdks/rust

## Key Takeaways for AI Assistants

1. **Understand the dual model**: Firecrawl is both open-source (AGPL-3.0) and a cloud service. Some features (fire-engine) are cloud-only.

2. **Multi-service architecture**: Changes may require coordination across api, worker, and playwright-service containers.

3. **Job queue is central**: Most operations are asynchronous via BullMQ. Understanding the queue system is critical.

4. **Multiple scraping strategies**: The system tries fetch → playwright → fire-engine. Each has different capabilities.

5. **AI provider abstraction**: Code supports many LLM providers. Check `apps/api/src/lib/LLM-extraction/` for extraction logic.

6. **Self-hosting limitations**: Be aware that self-hosted instances don't have all features of the cloud version.

7. **Active development**: Check recent commits before making assumptions. The codebase evolves rapidly.

8. **Testing requires care**: Different test suites for auth/no-auth scenarios. Local development typically runs without auth.

---

**Last Updated**: 2025-11-16
**Document Version**: 1.0
**Maintained By**: AI Assistant Analysis
