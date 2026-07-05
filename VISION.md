# VISION.md - Golden Fields Long-Term Vision

## Mission

Build the world's most trusted AI-powered inspection platform, starting with vehicles.

**We believe:**
- Inspections should be fast, objective, and data-driven
- Buyers deserve honest risk assessments
- Sellers want fair valuations
- Inspectors should spend time analyzing, not documenting

## Long-Term Vision (3+ years)

**Year 1**: Dominate vehicle risk analysis
- 10,000+ inspections/month
- Trusted by dealers and auction houses
- AI-generated reports that buyers and sellers actually trust

**Year 2**: Expand to property inspections
- Home inspections
- Commercial property assessments
- Same platform, different domain

**Year 3+**: Multi-inspection platform company
- HVAC systems
- Machinery & equipment
- Any asset that needs objective risk assessment

## Core Values

### 1. Data-First
Every inspection is backed by evidence. No hunches. No guesses.
- Photos, videos, thermal images, OBD scans, measurements
- All evidence linked to findings
- Traceability for disputes

### 2. AI-Augmented (Not AI-Replaced)
Humans make the final call. AI makes humans smarter.
- AI assists inspectors in the field
- AI generates draft reports
- Inspectors review, edit, and approve

### 3. Open Source When Possible
We don't reinvent mature software.
- Use existing tools (RAGFlow, n8n, Supabase, etc.)
- Contribute back to communities
- Build only what's unique to our domain

### 4. Mobile First
Inspectors live in the field, not in offices.
- Offline-first PWA (works without internet)
- Camera-first (photo/video primary evidence)
- Voice notes (dictation, not typing)

### 5. Reusable Patterns
Build once, reuse forever.
- Shared authentication, permissions, audit logs
- Shared AI engines (Formatter, Decision, Report Generator)
- Shared infrastructure (databases, APIs, dashboards)

## Product Philosophy

### Golden Fields is NOT:
- A repair shop management system
- An insurance claims tool
- A compliance software
- A service scheduler
- A CRM

### Golden Fields IS:
- An objective risk assessment tool
- A data collection & evidence management system
- An AI-powered analysis platform
- A professional report generator

## Business Model (Future)

**Pricing tiers:**
- **Inspectors**: $10-20/inspection (or subscription)
- **Dealers**: $500-2000/month (unlimited inspections)
- **Auction Houses**: Custom enterprise pricing
- **Consumers**: $49-99 for buyer's report

**Revenue focus**: Dealers and auction houses (B2B), not consumers (B2C).

## Technical Philosophy

### Simplicity First
- Avoid unnecessary complexity
- Prefer boring, proven technologies
- Monolith before microservices
- SQL before NoSQL (until we need NoSQL)

### Docker Everything
- Local development in Docker
- Production in Docker
- Same environment everywhere

### AI-Friendly Code
- Every file has a clear purpose
- Code is readable by AI tools
- Decisions are documented
- Architecture is obvious

### Open Source First
When solving a problem, in this order:
1. Does an open-source project already solve this?
2. Is there an official SDK?
3. Is there a well-supported API?
4. Can we configure existing tools instead of writing code?
5. Only then: build it ourselves

## Success Metrics

**Year 1:**
- 1,000+ inspections/month
- 50+ dealers using platform
- 98%+ uptime
- <2 second app load time on field connection

**Year 2:**
- 10,000+ inspections/month
- Expansion to property inspections
- 99.9% uptime
- Multi-inspection workflow proven

**Year 3+:**
- Platform company with 3+ inspection types
- 100,000+ inspections/month across all types
- Sustainable recurring revenue

## What We're NOT Building

- User dashboards (yet)
- Advanced analytics (yet)
- Mobile app stores (PWA only, for now)
- Multi-language support (English only, for now)
- White-label versions (not initially)
- Real-time collaboration (not initially)

We focus on doing ONE thing exceptionally well: capturing evidence and generating trustworthy risk assessments.

## How AI Builds This

This company is built WITH AI as a tool, not FOR AI:

- **ChatGPT**: Product strategy, market research, feature brainstorming
- **GitHub Copilot**: Code completion, suggestions, refactoring
- **OpenAI Codex**: Implement features from issues
- **Claude**: Complex analysis, architecture decisions, documentation

The codebase is designed so that AI can understand it. Every file includes context, not just code.

**Goal**: By Year 2, 70% of features are implemented by AI with human review, not human implementation with AI assistance.

---

**Last Updated**: July 5, 2026

**Maintainer**: @DegenAnon1488
