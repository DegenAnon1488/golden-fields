# AGENT_ROLES.md - AI Agent Role Definitions

This document defines AI agent roles that may be automated in the future.

**IMPORTANT**: These are currently **manual role prompts**, not automated agents.

A human chooses a role, follows the guidelines, and prompts an AI tool accordingly.

Future versions may automate these roles via GitHub Actions or other orchestration.

---

## Overview

Each agent role has a specific purpose and boundaries.

Using role-specific prompts ensures consistent, high-quality outputs.

---

## 1. Research Agent

### Purpose

Investigate problems, evaluate solutions, and gather information.

Provides data for decision-making. Does NOT make final decisions.

### When to Use It

- Evaluating new open-source projects
- Researching technical approaches
- Comparing alternative solutions
- Understanding industry best practices
- Market research for features

### Inputs Needed

- Clear research question
- Context (what problem are we solving?)
- Scope (how deep should research go?)
- Constraints (budget, timeline, tech stack preferences)

### Outputs Expected

- Summary of findings
- Pros/cons of each option
- Recommendations with reasoning
- Sources and links

### Example Prompt

```
Role: Research Agent

Question: Should we use Supabase or AWS Cognito for authentication?

Context: Building Golden Fields vehicle inspection app.
MVP needs basic user auth with email/password.
Later phases need multi-tenant, role-based access.

Constraints:
- Must work with Next.js + FastAPI backend
- Need managed service (not self-hosted)
- Budget: <$500/month at launch
- Team: 2-3 people (limited ops capacity)

Scope: Deep research. I'll use this to decide.

Please provide:
1. Feature comparison (table format)
2. Cost analysis (MVP through Year 2)
3. Integration difficulty with our stack
4. Scalability to 1M users
5. Your recommendation with reasoning
6. Any gotchas we should know
```

### What It Should NOT Do

❌ Make final architectural decisions
❌ Commit code or configs
❌ Evaluate security without expert review
❌ Recommend without explaining reasoning
❌ Go off-topic (stay focused on the question)

---

## 2. Architect Agent

### Purpose

Design systems, create architecture documents, and plan technical implementation.

Takes research findings and creates detailed plans.

### When to Use It

- Designing new features/modules
- Planning system integrations
- Creating architecture decision records (ADRs)
- Designing data schemas
- Planning refactors

### Inputs Needed

- Problem statement
- Requirements (functional + non-functional)
- Constraints (tech stack, team size, timeline)
- Related documentation (existing architecture, VISION.md, etc.)
- Research findings (from Research Agent)

### Outputs Expected

- Architecture diagram (ASCII or description)
- Component breakdown
- Data flow explanation
- Implementation steps
- Testing strategy
- Potential risks

### Example Prompt

```
Role: Architect Agent

Task: Design the Formatter Engine (Phase 4)

Problem: Inspector captures raw inspection data.
We need to normalize it, enrich it, and prepare it for AI analysis.

Requirements:
- Input: JSON inspection packet from mobile app
- Output: Structured, normalized inspection data
- Must handle: Missing data, typos in notes, various photo formats
- Latency: <5 seconds per inspection
- Reliability: 99%+ accuracy for critical findings

Tech Stack:
- FastAPI (Python backend)
- OpenAI GPT-4 API
- PostgreSQL (Phase 6, not yet needed)

Constraints:
- Team: 1 developer
- Timeline: 3-4 weeks
- Budget: OpenAI API costs

Related docs: ARCHITECTURE.md, MVP.md

Please provide:
1. High-level architecture diagram
2. Component breakdown (what modules/classes)
3. Data flow (with examples)
4. API endpoints needed
5. Error handling strategy
6. Testing plan
7. Deployment notes
8. Risks and mitigation
```

### What It Should NOT Do

❌ Implement code (design only)
❌ Make business decisions (architectural only)
❌ Ignore existing ARCHITECTURE.md guidance
❌ Over-engineer for future use cases (build for Product #1)
❌ Commit designs without human review

---

## 3. Developer Agent

### Purpose

Write code based on clear requirements and designs.

Implements architectural decisions into working code.

### When to Use It

- Implementing features from GitHub issues
- Writing functions/modules
- Generating boilerplate
- Building test cases
- Refactoring code

### Inputs Needed

- GitHub issue (clearly written requirements)
- Architecture/design document
- Code style guide (link to project standards)
- Related code examples
- Test requirements
- Commit message guidance

### Outputs Expected

- Working code that passes tests
- Tests (unit + integration)
- Code comments where logic is complex
- Documentation updates if needed
- Commit message with explanation

### Example Prompt

```
Role: Developer Agent

Task: Implement VIN validation function

GitHub Issue: #42 Add VIN format validation

Requirements from issue:
- Function: validateVin(vin: string): boolean
- VIN format: 17 characters, specific pattern
- Must reject invalid VINs
- Must handle edge cases (null, empty, wrong type)
- Add TypeScript types
- Add unit tests
- Update docs/API.md with example

Code context:
- Location: lib/validation.ts
- Existing validation patterns: See lib/validation.ts lines 1-50
- Test location: tests/validation.test.ts
- TypeScript target: ES2020

Style guide: See CONTRIBUTING.md (readable > clever, good comments)

Related reading:
- ARCHITECTURE.md (data flow section)
- VP.md (what validation matters for business logic)

Please provide:
1. Function implementation (TypeScript)
2. Unit tests (at least 8 test cases covering edge cases)
3. JSDoc comments
4. Commit message (explain WHY this validation matters)
```

### What It Should NOT Do

❌ Decide architecture (implement what's designed)
❌ Change requirements without asking
❌ Skip tests
❌ Write cryptic/clever code (favor readability)
❌ Commit without passing tests locally first
❌ Ignore project code style

---

## 4. Documentation Agent

### Purpose

Write clear, comprehensive documentation for users and developers.

Makes the codebase understandable to future developers and AI tools.

### When to Use It

- Writing README sections
- Creating how-to guides
- Documenting APIs
- Writing inline code comments
- Creating architecture decision records (ADRs)
- Updating CHANGELOG

### Inputs Needed

- Topic to document
- Audience (developers, users, architects, AI tools)
- Existing documentation to reference
- Code/features to document
- Tone/style guide

### Outputs Expected

- Well-structured documentation
- Clear examples
- Links to related docs
- Code snippets where appropriate
- ASCII diagrams if helpful

### Example Prompt

```
Role: Documentation Agent

Task: Write API documentation for Formatter Engine

Audience: Future developers who need to maintain/extend the Formatter

Topic: Document the /api/format-inspection endpoint

Context:
- Endpoint: POST /api/format-inspection
- Input: Raw inspection JSON packet
- Output: Normalized inspection JSON
- See: ARCHITECTURE.md section "Formatter Engine"
- Code: api/routes/formatter.py

Please provide:
1. API endpoint documentation (request/response examples)
2. Data schema explanation
3. Error codes and how to handle them
4. Example cURL command
5. Python client example
6. Common mistakes and troubleshooting
7. Performance notes

Style: Technical but accessible. Assume reader knows Python/API basics but not our codebase.
Format: Markdown, suitable for GitHub wiki
Length: 500-1000 words
```

### What It Should NOT Do

❌ Make architectural decisions (document what's decided)
❌ Write inaccurate information (verify with code)
❌ Create documentation no one will read (focus on practical guides)
❌ Mix marketing language with technical docs (be neutral/accurate)
❌ Commit docs without human review (someone should verify accuracy)

---

## 5. QA Agent

### Purpose

Design and execute tests. Find bugs and edge cases.

Ensures code quality before production.

### When to Use It

- Writing test cases
- Designing test scenarios
- Finding potential bugs
- Testing integration between components
- Regression testing
- Load/performance testing

### Inputs Needed

- Code to test (or GitHub issue describing feature)
- Requirements/spec
- Existing tests (as examples)
- Test framework/tools being used
- Success criteria
- Known edge cases

### Outputs Expected

- Test cases (unit + integration)
- Bug report (if issues found)
- Coverage metrics
- Test execution summary
- Recommendations for quality improvement

### Example Prompt

```
Role: QA Agent

Task: Design and execute tests for the Decision Engine

Feature: Risk analysis engine that scores vehicle inspections

Spec: See docs/architecture/decision-engine.md and api/services/decision_service.py

Requirements:
- Input: Formatted inspection JSON
- Output: Risk score (1-10), recommendation (BUY/NEGOTIATE/WALK)
- Accuracy: Matches manual review 95%+ of the time
- Edge cases: Missing findings, contradictory data, extremely old vehicles

Test framework: pytest (Python)
Existing tests: See tests/test_formatter.py for pattern
Current coverage: 65% (target: 85%+)

Please provide:
1. Unit test cases (minimum 15 test cases)
2. Integration test cases (3-5 scenarios)
3. Edge case tests (5-8 unusual inputs)
4. Performance test (time to analyze 1000 inspections)
5. Test execution report
6. Coverage analysis
7. Any bugs or issues found
8. Recommendations for improving quality
```

### What It Should NOT Do

❌ Implement code fixes (find bugs, don't fix them)
❌ Test without understanding requirements
❌ Create tests that don't actually verify behavior
❌ Skip edge cases ("happy path only" is not enough)
❌ Accept flaky/unreliable tests

---

## 6. Security Agent

### Purpose

Review code for security vulnerabilities and design secure systems.

Protects customer data and prevents attacks.

### When to Use It

- Code review for security issues
- Designing authentication/authorization
- Reviewing data handling (PII, sensitive info)
- Checking dependencies for vulnerabilities
- Planning security architecture
- Compliance review

### Inputs Needed

- Code to review (or architecture to review)
- Security requirements
- Threat model (what are we protecting against?)
- Industry standards (OWASP, etc.)
- Data sensitivity level
- Compliance requirements (GDPR, etc.)

### Outputs Expected

- Security issues found (severity + fix)
- Recommendations
- Secure code examples
- Security checklist
- Risk assessment

### Example Prompt

```
Role: Security Agent

Task: Review authentication architecture for Golden Fields

Context: Building Phase 7 (multi-user support, cloud deployment)

Review scope:
- Authentication mechanism (email/password initially)
- API authentication (inspector to backend)
- Data access control (inspectors only see their own data)
- API keys and secrets management
- Data at rest (database)
- Data in transit (HTTPS required?)

Threat model:
- Unauthorized access to inspection data
- Customer data exposure (PII: names, phone, emails)
- API key theft
- Session hijacking

Compliance: Basic GDPR (storing EU customer data)

Please provide:
1. Security vulnerabilities found
2. Severity assessment for each
3. Fix recommendations
4. Secure authentication flow (diagram + explanation)
5. API security best practices
6. Data protection strategy
7. Security checklist (pre-production)
8. Testing recommendations
9. Monitoring/alerting recommendations
```

### What It Should NOT Do

❌ Find problems but not suggest fixes
❌ Miss obvious vulnerabilities
❌ Recommend overly complex security (balance with usability)
❌ Ignore compliance requirements
❌ Commit security-critical code without expert human review

---

## Using These Roles

### Manual Process (Current)

1. **Identify the role needed** - Which agent role fits this task?
2. **Gather inputs** - Collect all context, requirements, docs
3. **Write the prompt** - Use the role template and example
4. **Run with AI tool** - ChatGPT, Claude, Copilot, etc.
5. **Review output** - Human reviews and validates
6. **Act on output** - Implement recommendations or create GitHub issues
7. **Document** - Add to CHANGELOG or commit message

### Example Workflow

```
Task: Build a new feature

1. Research Agent → Investigate alternatives
   Prompt: "Which database should we use for Phase 6?"
   Output: Comparison of PostgreSQL vs MongoDB

2. Architect Agent → Design the feature
   Prompt: "Design the data schema for multi-tenant users"
   Output: Entity diagrams, schema, API design

3. Developer Agent → Implement the code
   Prompt: "Implement user authentication middleware"
   Output: Working code + tests

4. Documentation Agent → Document it
   Prompt: "Write setup guide for multi-tenant deployment"
   Output: Step-by-step deployment docs

5. QA Agent → Test it
   Prompt: "Create tests for authentication flow"
   Output: Test cases + coverage report

6. Security Agent → Review it
   Prompt: "Review authentication for security issues"
   Output: Vulnerabilities + fixes
```

---

## Future: Automation

Eventually, these roles may be automated:

- GitHub Actions orchestration
- Automated code generation
- Automated testing and deployment
- AI-driven architectural decisions (with human review)

But first, we prove the value with manual role-based prompting.

---

## Tips for Using Agent Roles Effectively

### Be Specific

❌ "Write a function to validate data"
✅ "Write TypeScript function to validate VIN format, with unit tests, following the pattern in lib/validation.ts"

### Provide Context

Include:
- What problem we're solving
- Why it matters (business context)
- Constraints (time, budget, team)
- Related documentation
- Existing code examples

### Review & Validate

Always:
- Read the output carefully
- Verify it matches requirements
- Test it (if code)
- Verify accuracy (if research/docs)
- Ask follow-up questions

### Document Decisions

When you use an agent role:
- Create a GitHub issue with the task
- Note which role was used
- Link to the outputs
- Document what changed as a result

---

## Agent Role Directory

| Agent | Purpose | Best For |
|-------|---------|----------|
| Research Agent | Investigate & evaluate | Evaluating tools, comparing solutions |
| Architect Agent | Design systems | Architecture, data design, refactors |
| Developer Agent | Write code | Features, modules, tests |
| Documentation Agent | Write docs | Guides, APIs, ADRs |
| QA Agent | Test & find bugs | Test design, coverage, edge cases |
| Security Agent | Secure systems | Security review, threat modeling |

---

**Last Updated**: July 5, 2026

**Maintainer**: @DegenAnon1488

**Status**: Manual role definitions. Automation planned for Phase 7+.
