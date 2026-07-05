# ARCHITECTURE.md - System Design

## High-Level Overview

Golden Fields is a **multi-stage inspection system** where each stage has a specific job:

```
Field Inspector (Mobile App)
        ↓
   Capture Evidence
        ↓
   Export JSON Packet
        ↓
   Formatter Engine (AI)
        ↓
   Normalize & Structure
        ↓
   Decision Engine (AI)
        ↓
   Analyze & Score Risk
        ↓
   Report Generator
        ↓
   Professional PDF
        ↓
   Customer Report
```

Each stage is **independent and loosely coupled**. The JSON packet is the contract between stages.

---

## Architecture Principles

### 1. Mobile-First, Offline-First

**Why**: Inspectors work in garages with bad WiFi. App must work completely offline.

**How**:
- All data stored in browser (LocalStorage)
- Service Worker caches app shell
- No server required for field work
- Export JSON when connected (or manually)

**Trade-off**: Can't sync across devices. Inspector works on one device per inspection.

### 2. Separation of Concerns

**Each component does ONE thing:**
- **Mobile App**: Capture evidence
- **Formatter Engine**: Normalize data
- **Decision Engine**: Analyze & score
- **Report Generator**: Create PDF

**Benefit**: Can iterate on each independently. Easy to test. Easy to replace.

### 3. JSON as Contract

**Why**: Different teams/tools can work on each stage independently.

**Format**:
```json
{
  "inspection": { /* raw inspector data */ },
  "metadata": { /* inspection info */ },
  "metrics": { /* calculated counts */ }
}
```

**Benefit**: Clear interface. Easy to validate. Easy to version.

### 4. No Database in MVP

**Why**: Don't add complexity until needed.

**How**: Data lives in browser (Phase 2-3) and on disk as JSON files (Phase 4+).

**When we add database**: Phase 6-7, after proving the model works.

### 5. AI-First, Not AI-Only

**Why**: Inspector judgment matters. AI augments, not replaces.

**How**:
- Inspector captures evidence and provides initial assessment
- AI normalizes and enhances
- Final report reviewed by inspector (future phases)

---

## Component Architecture

### Phase 2-3: Mobile Inspection App

**Technology**: Next.js + React + TailwindCSS

**Structure**:
```
app/
├── pages/
│   ├── index.tsx                 # Dashboard / inspection list
│   ├── inspection/[id].tsx       # Inspection workflow
│   └── ...
├── components/
│   ├── CustomerForm.tsx          # Customer info capture
│   ├── VehicleForm.tsx           # Vehicle info capture
│   ├── InspectionSection.tsx     # Render inspection section
│   ├── FindingCard.tsx           # Display finding
│   ├── EvidenceUpload.tsx        # Photo/video capture
│   └── ...
├── lib/
│   ├── storage.ts                # LocalStorage interface
│   ├── export.ts                 # JSON export logic
│   ├── validation.ts             # Data validation
│   └── types.ts                  # TypeScript interfaces
└── public/
    └── manifest.json             # PWA manifest
```

**Data Flow**:
1. User fills form → `storage.saveInspection()`
2. `useState` updates UI
3. Component re-renders
4. User clicks "Export" → `export.generateJSON()`
5. JSON downloaded or copied

**Key Files**:
- `lib/storage.ts` - All localStorage operations
- `lib/types.ts` - All TypeScript interfaces
- `components/InspectionSection.tsx` - Core inspection logic
- `pages/inspection/[id].tsx` - Main workflow page

### Phase 4: Formatter Engine

**Technology**: FastAPI + Python + OpenAI API

**Structure**:
```
api/
├── main.py                       # FastAPI app
├── routes/
│   ├── formatter.py              # /api/format-inspection endpoint
│   ├── decision.py               # /api/analyze-inspection endpoint (Phase 5)
│   └── report.py                 # /api/generate-report endpoint (Phase 6)
├── services/
│   ├── formatter_service.py      # Format inspection logic
│   ├── decision_service.py       # Risk analysis logic
│   └── report_service.py         # PDF generation logic
├── models/
│   ├── inspection.py             # Pydantic models for validation
│   └── findings.py               # Finding data models
├── prompts/
│   ├── formatter.txt             # GPT-4 prompt for formatting
│   ├── decision.txt              # GPT-4 prompt for analysis
│   └── report.txt                # GPT-4 prompt for report
└── tests/
    ├── test_formatter.py
    └── test_decision.py
```

**Data Flow**:
1. Receive JSON packet via POST
2. Parse & validate with Pydantic
3. Call `formatter_service.format_inspection()`
4. Format uses GPT-4 to normalize notes
5. Return formatted JSON

**Key Files**:
- `services/formatter_service.py` - Core formatting logic
- `models/inspection.py` - Input validation
- `prompts/formatter.txt` - GPT-4 instructions

### Phase 5: Decision Engine

**Same structure as Formatter**

**Key addition**:
- `services/decision_service.py` - Risk scoring logic
- Calls OpenAI API to analyze formatted findings
- Produces risk score, categorization, recommendation

### Phase 6: Report Generator

**Same structure**

**Key addition**:
- `services/report_service.py` - PDF generation
- Uses ReportLab or WeasyPrint
- Generates professional PDF with findings, photos, recommendation

---

## Data Schema

### Inspection Packet (JSON)

```json
{
  "app": "golden-fields",
  "version": "1.0.0",
  "exportedAt": "2026-07-05T10:30:00Z",
  
  "inspection": {
    "id": "gf_1720173000000_abc123",
    "createdAt": "2026-07-05T10:00:00Z",
    "updatedAt": "2026-07-05T10:30:00Z",
    "status": "Draft",
    
    "customer": {
      "name": "John Buyer",
      "phone": "555-1234",
      "email": "john@example.com",
      "preferredContact": "text"
    },
    
    "vehicle": {
      "vin": "1G1FB1S58F1234567",
      "year": 2015,
      "make": "Chevrolet",
      "model": "Cruze",
      "trim": "LTZ",
      "mileage": 85000,
      "engine": "1.4L Turbo",
      "transmission": "6-speed automatic",
      "drivetrain": "FWD",
      "askingPrice": 8500,
      "sellerName": "Joe Dealer",
      "sellerPhone": "555-5678",
      "location": "New York, NY"
    },
    
    "findings": [
      {
        "id": "finding_1",
        "section": "Exterior",
        "title": "Paint mismatch on driver door",
        "status": "Monitor",
        "severity": "Minor",
        "evidenceType": "Photo",
        "notes": "Repaint evident on door, color slightly off",
        "risk": "May indicate previous collision damage",
        "files": [
          {
            "id": "file_1",
            "name": "door_paint.jpg",
            "type": "image/jpeg",
            "size": 245000,
            "data": "base64_encoded_image_data...",
            "timestamp": "2026-07-05T10:05:00Z"
          }
        ],
        "createdAt": "2026-07-05T10:05:00Z",
        "updatedAt": "2026-07-05T10:05:00Z"
      }
      // More findings...
    ],
    
    "repairs": [
      {
        "id": "repair_1",
        "issue": "Replace door paint (color match)",
        "severity": "Minor",
        "cost": "800-1200",
        "timing": "Deferred",
        "notes": "Can be done later, cosmetic only"
      }
      // More repairs...
    ],
    
    "fieldAssessment": {
      "overall": "Monitor",
      "confidence": 8,
      "placeholder": "NEGOTIATE",
      "notes": "Vehicle has minor cosmetic issues and moderate mechanical concerns. Recommend negotiation."
    }
  },
  
  "metrics": {
    "findings": 12,
    "pass": 18,
    "monitor": 8,
    "fail": 3,
    "major": 1,
    "moderate": 2,
    "minor": 9,
    "evidence": 24,
    "sections": 18
  }
}
```

### Formatted Inspection (Phase 4 output)

```json
{
  "inspection_id": "gf_1720173000000_abc123",
  "formatted_at": "2026-07-05T10:35:00Z",
  
  "findings": [
    {
      "section": "Exterior",
      "category": "Paint & Body",
      "title": "Paint mismatch on driver door",
      "description": "Repainting evident on driver door. Color slightly mismatched to rest of body.",
      "severity": "minor",
      "likelihood_of_issue": 0.8,
      "repair_cost_estimate": "800-1200",
      "repair_timing": "cosmetic_deferred",
      "supporting_evidence": ["photo_door_paint.jpg"],
      "potential_causes": ["previous_collision", "previous_repair"],
      "risk_to_buyer": "Cosmetic only. May indicate previous unreported accident."
    }
    // More findings...
  ],
  
  "summary": {
    "total_findings": 12,
    "critical_issues": 1,
    "major_concerns": 2,
    "minor_issues": 9,
    "total_repair_exposure": "8500-12000"
  }
}
```

### Risk Analysis (Phase 5 output)

```json
{
  "inspection_id": "gf_1720173000000_abc123",
  "analyzed_at": "2026-07-05T10:40:00Z",
  
  "risk_score": 6.5,
  "risk_level": "MODERATE",
  
  "recommendation": "NEGOTIATE",
  "reasoning": "Vehicle has evidence of previous accident repair (paint mismatch) and several mechanical concerns (transmission fluid discoloration). Recommend negotiating $2000-3000 discount.",
  
  "key_findings": [
    {
      "title": "Previous collision repair evident",
      "severity": "major",
      "impact": "Structural integrity unknown. Airbags may be affected.",
      "action": "Recommend pre-purchase inspection by certified technician."
    },
    {
      "title": "Transmission fluid shows signs of overheating",
      "severity": "moderate",
      "impact": "May indicate transmission stress or towing history.",
      "action": "Monitor transmission for shifting issues during test drive."
    }
  ],
  
  "financial_impact": {
    "asking_price": 8500,
    "estimated_repairs": 5000,
    "suggested_offer": 5500,
    "negotiation_range": "5000-6500"
  }
}
```

---

## API Endpoints (Phases 4-6)

### Formatter Engine

**POST /api/format-inspection**
- Input: Raw inspection JSON
- Output: Formatted inspection JSON
- Uses GPT-4 to normalize and structure data

### Decision Engine

**POST /api/analyze-inspection**
- Input: Formatted inspection JSON
- Output: Risk analysis JSON
- Calculates risk score, recommendation, financial impact

### Report Generator

**POST /api/generate-report**
- Input: Risk analysis JSON + inspection JSON
- Output: PDF file (binary)
- Generates professional customer-facing PDF

---

## Database Schema (Phase 6+)

**Not in MVP. Placeholder for Phase 6:**

Tables:
- `inspections` - Main inspection records
- `findings` - Individual findings per inspection
- `evidence` - Attached files and media
- `reports` - Generated reports
- `users` - Inspector users (Phase 7)
- `vehicles` - VIN database (Phase 7)

---

## Deployment Architecture (Phase 7+)

**Not in MVP. Future plan:**

```
┌─────────────────┐
│  Mobile App     │ (Next.js deployed to Vercel)
│  (PWA)          │
└────────┬────────┘
         │
         │ JSON Packet
         ↓
┌─────────────────┐
│  FastAPI API    │ (Deployed to AWS/Render)
│  - Formatter    │
│  - Decision     │
│  - Report Gen   │
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  PostgreSQL DB  │ (AWS RDS or managed service)
└─────────────────┘
```

---

## Key Design Decisions

See `docs/decisions/` for detailed ADRs:

- **ADR-001**: Why offline-first mobile app (not cloud-first)
- **ADR-002**: Why JSON packets (not real-time sync)
- **ADR-003**: Why separate engines (not monolith)
- **ADR-004**: Why FastAPI (not Django/Flask)
- **ADR-005**: Why Next.js (not vanilla React)

---

## Scaling Considerations

**MVP**: Single user, single device, ~100 inspections in browser

**Phase 5**: Move data to files on disk, ~10,000 inspections

**Phase 7**: Add database, multi-user support, ~1M inspections

No premature optimization. Add database only when needed.

---

**Last Updated**: July 5, 2026

**Maintainer**: @DegenAnon1488
