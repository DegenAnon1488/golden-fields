# TECH_STACK.md - Technology Choices

## Guiding Principle

**Boring, proven technologies that are widely used and well-documented.**

We avoid bleeding-edge tools. We prefer:
- Mature ecosystems
- Large communities
- Easy hiring
- Good documentation
- Open source when possible

---

## Frontend (Phase 2-3: Mobile Inspection App)

### Next.js + React

**Why Next.js?**
- Server-side rendering (not needed initially, but useful later)
- Built-in optimization (images, fonts, code splitting)
- File-based routing (simple and intuitive)
- Great developer experience
- Large community
- Easy deployment to Vercel

**Why React?**
- Most popular UI framework
- Large component ecosystem
- Easy for AI tools to understand
- Good TypeScript support

**Alternatives considered:**
- Vue.js - Simpler, but smaller ecosystem
- Svelte - Lighter weight, but smaller community
- Flutter Web - Overkill for MVP, requires Dart

**Decision**: Next.js + React is the safe, proven choice.

### TailwindCSS

**Why TailwindCSS?**
- Utility-first approach (fast to build)
- Small bundle size
- Dark mode built-in (inspector-friendly)
- Great mobile responsiveness
- Huge community

**Alternatives considered:**
- Bootstrap - Too opinionated, bloated
- Styled-components - CSS-in-JS overhead
- Plain CSS - Too verbose

**Decision**: TailwindCSS for rapid mobile UI development.

### TypeScript

**Why TypeScript?**
- Catches bugs before runtime
- Great IDE support
- Self-documenting code
- AI tools understand it better
- Industry standard

**Not using TypeScript?** No. Types are non-negotiable for this codebase.

### Service Workers + PWA

**Why PWA?**
- Works offline (critical for field inspectors)
- Can be installed on home screen
- No app store required
- No version approval delays

**How:**
- `manifest.json` - App metadata
- Service Worker - Offline caching
- Workbox - Service Worker generation

**Trade-off**: Not as polished as native iOS/Android apps. That's okay for MVP.

### LocalStorage API

**Why LocalStorage?**
- Simple (built into browsers)
- Synchronous (no async complexity)
- Sufficient for MVP (5-10MB per domain)
- Works offline

**Trade-off**: Can't exceed ~5-10MB. For Phase 2-3, this is fine (supports ~20 inspections with photos).

**When we upgrade**: Phase 6, use IndexedDB if needed, or move to server.

---

## Backend (Phase 4-6: AI Engines)

### FastAPI

**Why FastAPI?**
- Modern Python web framework
- Automatic API documentation (Swagger UI)
- Built-in data validation (Pydantic)
- Fast (async support)
- Easy for AI tools to understand
- Great for ML pipelines

**Alternatives considered:**
- Django - Too heavy for simple API
- Flask - Too bare-bones, needs too many decisions
- Node.js - Don't need two languages if Python works

**Decision**: FastAPI is the right balance of simplicity and power.

### Python 3.13

**Why Python?**
- Great ML/AI libraries
- Easy to read (important for AI-generated code)
- OpenAI SDK is excellent
- Data processing is straightforward
- Team comfort

**Alternatives considered:**
- Node.js - Less suitable for AI/ML tasks
- Go - Overkill for MVP
- Java - Too verbose

**Decision**: Python for backend and AI work.

### Pydantic

**Why Pydantic?**
- Data validation and serialization
- Type hints (works with FastAPI)
- Error messages are clear
- JSON schema generation

**How we use it:**
```python
from pydantic import BaseModel

class Finding(BaseModel):
    title: str
    status: str
    severity: str
    notes: str
```

### OpenAI API (GPT-4)

**Why GPT-4?**
- Best-in-class language understanding
- Good for inspection analysis
- Good documentation
- Proven track record

**Not self-hosting LLMs?** 
- RAGFlow can use local LLMs, but GPT-4 is more reliable for MVP
- Self-hosting adds operational complexity
- Cost is acceptable at MVP scale

**Future**: Evaluate local LLMs (Llama, Mistral) for cost savings at scale.

### PostgreSQL

**When used**: Phase 6+, when multi-user support needed.

**Why PostgreSQL?**
- Mature, reliable
- ACID compliance
- JSON support (for flexible schemas)
- Huge community
- Easy to set up

**Not using database in MVP:**
- Keep it simple
- JSON files are sufficient
- Add database only when needed

---

## Development & DevOps (All Phases)

### Docker

**Why Docker?**
- Consistent environment (local = production)
- Easy onboarding (single `docker-compose up`)
- Isolates dependencies
- Required for production

**How we use it:**
```yaml
version: '3'
services:
  app:
    build: .
    ports:
      - "3000:3000"
  api:
    build: ./api
    ports:
      - "8000:8000"
```

### Docker Compose

**Why Docker Compose?**
- Local development with multiple services
- Mirrors production setup
- No need for Kubernetes in MVP
- Simple YAML configuration

**When to upgrade**: Phase 7+, if we need Kubernetes.

### GitHub Actions

**Why GitHub Actions?**
- Built into GitHub
- No separate CI/CD platform
- Good for our use case
- Free for public repos

**What we'll automate:**
- Run tests on PR
- Lint code
- Build Docker images
- Deploy to staging/production

### Git & GitHub

**Why GitHub?**
- Industry standard
- Great for collaboration
- Good for AI tools (Copilot integration)
- Community-focused

**Branching strategy:**
- `main` - Production code
- `develop` - Development branch
- Feature branches - `feature/name`
- Bug branches - `bugfix/name`

---

## Testing

### pytest (Python)

**Why pytest?**
- Simple syntax
- Great fixtures
- Large plugin ecosystem
- Industry standard for Python

**When to write tests:**
- Phase 4+, when AI engines need to be reliable
- Before Phase 2-3 (build fast, test as we go)

### Vitest (JavaScript)

**Why Vitest?**
- Next.js compatible
- Similar to Jest
- Fast
- Good docs

**When to write tests:**
- Phase 3+, core components
- MVP focus is on features, not tests

---

## AI Tools for Development

### GitHub Copilot

**How we use it:**
- Code completion
- Function generation
- Test writing
- Documentation

### ChatGPT / Claude

**How we use it:**
- Architecture decisions
- Feature brainstorming
- Documentation review
- Complex problem solving

### OpenAI Codex (via Copilot)

**How we use it:**
- Implement GitHub issues
- Refactor code
- Generate boilerplate

---

## Deployment (Phase 7+, not MVP)

### Frontend: Vercel

**Why Vercel?**
- Next.js creator
- Automatic deployments from GitHub
- Great performance
- Easy rollbacks
- Generous free tier

### Backend: Render or Railway

**Why Render/Railway?**
- Simple deployment
- PostgreSQL hosting
- Good pricing
- Good for Python

**Alternatives considered:**
- AWS - Too complex for MVP
- Heroku - Now requires paid tier
- DigitalOcean - Good but more ops work

**Decision**: Render or Railway for simplicity.

### Database: Managed PostgreSQL

**Options:**
- AWS RDS
- Render PostgreSQL
- Railway PostgreSQL
- Fly.io

**When needed**: Phase 6+

---

## Documentation

### Markdown

**Why Markdown?**
- Simple, readable
- GitHub-native
- AI tools understand it
- No build step

**Tools:**
- GitHub Wiki (built-in)
- Markdown files in repo
- Swagger for API docs (auto-generated from FastAPI)

### Swagger / OpenAPI

**For API documentation:**
- FastAPI auto-generates Swagger UI
- Available at `/docs`
- Interactive API testing
- No extra work needed

---

## Monitoring (Phase 6+)

### Sentry

**Why Sentry?**
- Error tracking
- Performance monitoring
- Simple integration
- Good free tier

### Datadog or CloudWatch

**Why (eventually)?**
- Log aggregation
- Performance metrics
- Alert management

**When used**: Phase 6+, once we have production traffic.

---

## Quick Reference

| Component | Technology | Why | Alternatives |
|-----------|-----------|-----|--------------|
| Frontend | Next.js + React | Proven, large community | Vue, Svelte |
| Mobile | PWA + Service Workers | Offline-first, no app stores | React Native, Flutter |
| Styling | TailwindCSS | Fast, responsive | Bootstrap, Styled |
| Language (FE) | TypeScript | Type safety, AI-friendly | JavaScript |
| Language (BE) | Python 3.13 | AI/ML friendly, easy to read | Node.js, Go |
| API Framework | FastAPI | Modern, fast, simple | Django, Flask |
| Data Validation | Pydantic | Built into FastAPI | Marshmallow |
| LLM | OpenAI GPT-4 | Best-in-class, reliable | Local LLMs (later) |
| Database | PostgreSQL | Mature, reliable (Phase 6+) | MongoDB, MySQL |
| Storage | LocalStorage (MVP) | Simple, offline | IndexedDB, S3 |
| Local Dev | Docker Compose | Consistent environment | Virtual machines |
| CI/CD | GitHub Actions | Built-in, free | Jenkins, CircleCI |
| Deployment (FE) | Vercel | Next.js native, simple | Netlify, AWS |
| Deployment (BE) | Render/Railway | Simple, Python-friendly | AWS, GCP |
| Monitoring | Sentry | Error tracking, simple | DataDog, New Relic |

---

## Principles

1. **Mature over new** - Use proven technologies
2. **Simple over complex** - Prefer boring choices
3. **Open source over proprietary** - When possible
4. **Community over niche** - Pick widely-used tools
5. **Easy to understand** - AI tools must be able to read it
6. **Easy to deploy** - Minimize ops complexity
7. **Easy to iterate** - Fast feedback loops

---

## When to Re-evaluate

We'll revisit tech choices at:
- **Phase 6**: When scaling becomes an issue
- **Phase 7**: When multi-user support is critical
- **Year 2**: When property inspection expansion begins

Don't change tools mid-phase. Commit to choices and prove them.

---

**Last Updated**: July 5, 2026

**Maintainer**: @DegenAnon1488
