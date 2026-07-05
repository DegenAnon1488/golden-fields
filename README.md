# Golden Fields Vehicle Risk Analysis

**An AI-first inspection platform for vehicle risk assessment.**

## What is Golden Fields?

Golden Fields is a mobile-first, camera-first inspection platform designed for vehicle risk analysts, dealers, and buyers. Inspectors capture evidence in the field—photos, videos, OBD scans, paint gauge readings, thermal images—and the platform uses AI to generate professional risk assessments and buyer recommendations.

## Who is it for?

- **Vehicle Inspectors** - Field technicians who need fast, mobile evidence collection
- **Used Car Dealers** - Dealerships wanting professional, AI-backed risk assessments
- **Auction Houses** - High-volume vehicle evaluation
- **Buyers** - Consumers wanting independent vehicle health reports

## MVP Scope (3-4 months)

A working mobile inspection app that:
- Captures customer & vehicle info
- Records evidence (25 inspection sections)
- Generates JSON inspection packet
- Exports data for AI processing
- Produces a basic risk report

## How it Works

1. **Field Inspector** - Uses mobile app to capture evidence (photos, videos, OBD scans)
2. **Inspection Packet** - App exports structured JSON with all evidence
3. **Formatter Engine** - AI normalizes notes, groups findings
4. **Decision Engine** - AI analyzes findings, scores risks
5. **Customer Report** - Professional PDF with recommendation (BUY / NEGOTIATE / WALK)

## Repository Structure

```
golden-fields/
├── README.md              # This file
├── VISION.md              # Long-term vision & values
├── ROADMAP.md             # Development phases
├── MVP.md                 # MVP scope & features
├── ARCHITECTURE.md        # System design
├── TECH_STACK.md          # Technologies used
├── AI_RULES.md            # Rules for AI-first development
├── OPEN_SOURCE.md         # Open-source philosophy
├── PROMPTS.md             # AI prompts for common tasks
├── CHANGELOG.md           # Release history
│
├── docs/
│   ├── workflows/         # User workflows
│   ├── features/          # Feature documentation
│   ├── architecture/      # Technical architecture
│   ├── business/          # Business model
│   ├── research/          # Market research
│   ├── decisions/         # Architecture Decision Records
│   └── templates/         # Document templates
│
├── prompts/               # AI development prompts
├── mockups/               # UI mockups & wireframes
└── issues/                # Issue templates
```

## Getting Started

1. Read VISION.md for the long-term goal
2. Read ROADMAP.md for the development timeline
3. Read MVP.md for what we're building first
4. Read ARCHITECTURE.md to understand the system

## Status

**Phase**: Foundation (documentation & architecture)

**Next**: Phase 1 - Clickable workflow mockup

## License

MIT License
