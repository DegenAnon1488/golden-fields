# MVP.md - Minimum Viable Product Specification

## MVP Overview

The MVP is a working mobile inspection app that captures evidence in the field and exports data for AI processing. It does NOT include cloud storage, user authentication, or report generation—those come in later phases.

**Timeline**: Phases 2-3 (8-9 weeks)

**Target Users**: Vehicle inspectors, dealers, auction houses

**Key Metric**: Inspector can capture a complete inspection offline and export JSON in <15 minutes.

---

## Core Features

### 1. Customer Information Capture

**What**: Inspector enters customer details.

**Fields:**
- Customer name
- Phone number
- Email address
- Preferred contact method (call/text/email)

**Behavior:**
- Form saved to browser storage automatically
- No validation (accepts any input)
- Can edit at any time

**Why**: Needed for report generation later. Must be captured first.

---

### 2. Vehicle Information Capture

**What**: Inspector enters vehicle details (manually or via VIN decode).

**Fields:**
- VIN (manual entry)
- Year, Make, Model, Trim
- Mileage
- Engine type
- Transmission
- Drivetrain
- Asking price
- Seller name & phone
- Vehicle location

**VIN Decode**:
- Optional placeholder button
- In MVP, just fills example data (actual decode comes later)
- Helps inspector speed up entry

**Behavior:**
- All fields auto-save to browser storage
- All data exported in JSON packet

**Why**: Vehicle identification is critical. VIN is primary key.

---

### 3. Inspection Sections (25 modules)

**What**: Structured sections for evidence collection.

**Sections:**
1. Exterior (paint, body, lights, glass)
2. Paint Thickness (gauge readings)
3. Structure/Frame (welds, rails, collision damage)
4. Engine Bay (leaks, condition, mounts)
5. Fluids (oil, coolant, transmission, brake fluid)
6. OBD-II Scan (Foxwell/diagnostic reports)
7. Live PID Analysis (fuel trim, temps, pressures)
8. PID Health Flags (issues detected by scan)
9. Cooling System (thermostat, fans, temps)
10. HVAC Health (A/C and heat performance)
11. Transmission/Driveline (shifts, engagement, fluid)
12. Suspension/Steering (play, noises, wear)
13. Brakes (pads, rotors, fluid, feel)
14. Tires/Wheels (tread, age, condition)
15. Interior (seats, carpet, odors, panels)
16. Electronics (windows, locks, radios, ports)
17. Road Test (cold start, idle, acceleration, braking)
18. Thermal Imaging (brake temps, radiator, exhaust)
19. Blow-By Test (crankcase pressure, smoke)
20. Block Test (coolant leak test)
21. Maintenance History (records, missing service)
22. Accident/Flood (water, collision, airbag evidence)
23. Known Failure Points (platform recalls, TSBs)
24. Documents (Carfax, title, seller docs)
25. Repair Matrix (cost estimates)

**For each section, inspector can:**
- Create multiple "findings"
- Add photos/videos for each finding
- Add voice notes (dictation)
- Mark as Pass/Monitor/Fail
- Mark severity (Minor/Moderate/Major)

**Why**: Inspection methodology. These sections are the backbone of the workflow.

---

### 4. Finding Creation

**What**: Inspector records an observation/issue.

**Fields per finding:**
- Title (e.g., "Valve cover seepage")
- Status (Pass / Monitor / Fail)
- Severity (Minor / Moderate / Major)
- Evidence type (Photo / Video / Foxwell Report / PID Screenshot / Thermal / Paint Reading / Document / Other)
- Notes (voice or typed)
- Risk observation (why this matters)
- Attached files (photos, videos, PDFs)

**Quick Actions:**
- Each section has "quick buttons" for common findings:
  - **Exterior**: Paint condition, dent, rust, panel gap, hood alignment, glass, lights, etc.
  - **Paint Thickness**: Readings by location (hood, roof, fenders, doors, quarters)
  - **Fluids**: Oil condition, coolant level, transmission fluid, etc.
  - **Road Test**: Cold start, idle, acceleration, braking, tracking, etc.

**Behavior:**
- Quick buttons pre-fill title and section
- Inspector can add photo, notes, severity
- Saves to browser storage immediately
- Inspector can edit/delete anytime

**Why**: Speeds up data entry. Inspector focuses on evidence, not forms.

---

### 5. Evidence Capture (Camera-First)

**What**: Rich media capture for findings.

**Supported formats:**
- Photos (JPEG/PNG) - compressed to base64
- Videos (MP4) - short clips, stored as base64
- Documents (PDF) - uploaded as base64
- Text notes - typed or voice-to-text

**Camera Integration:**
- On phone: "Choose camera" opens native camera app
- Takes photo/video → automatically attached to finding
- No cloud upload (stored locally in browser as base64)

**Voice Notes:**
- Tap microphone button → phone's keyboard dictation
- Recorded as text + timestamp
- Linked to finding

**Behavior:**
- All media stored in browser memory as base64
- If browser storage is full, warn inspector
- Can delete media from finding anytime

**Why**: Inspectors work in the field. Need fast, offline capture.

---

### 6. Inspection Status & Progress

**What**: Overview of inspection progress.

**Metrics shown:**
- Total findings
- Pass / Monitor / Fail counts
- Major / Moderate / Minor counts
- Total evidence items attached
- Sections completed (out of 25)
- Progress bar to completion

**Navigation:**
- Sidebar shows all 25 sections
- Click section to jump to it
- "Previous / Next" buttons at bottom to move through sections

**Why**: Inspector needs to know what's left. Motivates completion.

---

### 7. Risk Analysis Inputs (Inspector's View)

**What**: Inspector provides initial assessment.

**Fields:**
- Overall field impression (Select / Pass / Monitor / Fail)
- Confidence score (1-10)
- Placeholder recommendation (Select / BUY / NEGOTIATE / WALK)
- Final summary notes (voice/typed)

**Behavior:**
- Pre-fills based on findings (simple rules: if >3 Fails = red flag, etc.)
- Inspector can override
- Exported in JSON for AI engines

**Why**: Inspector judgment matters. AI will refine this later.

---

### 8. JSON Export / Formatter Packet

**What**: Complete inspection data exported as JSON.

**Contents:**
```json
{
  "inspection": {
    "id": "unique_id",
    "createdAt": "2026-07-05T...",
    "customer": { "name": "...", "phone": "...", ... },
    "vehicle": { "vin": "...", "year": "...", ... },
    "findings": [ ... ],
    "repairs": [ ... ],
    "fieldAssessment": { ... },
    "evidence": [ ... ]
  },
  "metrics": { "totalFindings": 12, ... },
  "exportedAt": "..."
}
```

**Export Options:**
- Download JSON file to computer
- Copy JSON to clipboard
- Send to AI processing endpoint (later phase)

**Why**: This is the data package that goes to Formatter + Decision engines.

---

### 9. Local Data Persistence

**What**: All data survives browser refresh.

**Storage:**
- Browser localStorage (one inspection at a time)
- Service worker cache for app shell
- Option to download as JSON backup

**Behavior:**
- Auto-save on every field change
- No sync required (offline-first)
- Inspector can manually download backups
- Can switch devices (by manually exporting/importing JSON)

**Why**: Field has no internet. Data must survive app restart.

---

### 10. Repair Estimate Matrix

**What**: Quick cost estimates for identified issues.

**Per repair item:**
- Issue description
- Severity (Minor / Moderate / Major)
- Estimated cost range ($500-$5000)
- Timing (Immediate / Near-term / Deferred)
- Notes

**Behavior:**
- Add multiple repair items
- Costs sum for total exposure
- Exported in JSON

**Why**: Buyer needs to understand financial impact.

---

## What's NOT in MVP

❌ User authentication
❌ Cloud storage
❌ Multi-user sync
❌ Real-time collaboration
❌ PDF report generation
❌ Dashboard
❌ Advanced analytics
❌ VIN decoding (placeholder only)
❌ OBD scan integration (manual upload)
❌ Thermal image special handling
❌ Mobile app store versions

---

## Success Criteria

**MVP is successful when:**

1. ✅ Inspector can capture full inspection in <20 minutes
2. ✅ All 25 sections are functional
3. ✅ Evidence (photos/videos) attached to findings
4. ✅ JSON export contains all data
5. ✅ Works completely offline
6. ✅ Works on iPhone and Android browsers
7. ✅ Can be installed as PWA
8. ✅ Data persists after app restart
9. ✅ First 5 test inspections exported successfully
10. ✅ JSON packet validated by Formatter engine (Phase 4)

---

## User Flows

### Happy Path: Completing an Inspection

1. Inspector opens app
2. Enters customer name, phone, email
3. Enters vehicle VIN, year, make, model, mileage
4. Navigates through 25 sections
5. For each section:
   - Takes photos of vehicle
   - Creates findings (e.g., "rust on frame")
   - Adds severity and status
   - Records voice notes
6. Completes repair estimate matrix
7. Provides overall assessment
8. Exports as JSON
9. Sends JSON to next stage (Formatter engine)

### Alternative: Skipping Sections

1. Inspector can skip sections (not all inspections need all sections)
2. App shows which sections are empty
3. At export, incomplete sections are marked
4. Formatter engine handles missing sections gracefully

---

## Technical Constraints

**Browser storage limit:**
- LocalStorage: ~5-10MB
- Each photo ~500KB compressed
- Supports ~15-20 high-quality photos per inspection
- If limit reached, warn inspector to export

**Performance:**
- App load: <2 seconds
- Photo upload: <1 second
- JSON export: <1 second
- Works on 4G and WiFi

**Supported browsers:**
- Chrome/Chromium (Android)
- Safari (iOS)
- Firefox (all platforms)
- Requires ES6 support

---

## Data Schema (Summary)

See `docs/architecture/data-schema.md` for complete schema.

**Top-level structure:**
- Inspection ID
- Created/Updated timestamps
- Customer (name, phone, email, contact preference)
- Vehicle (VIN, year, make, model, trim, mileage, engine, transmission, drivetrain)
- Findings (array of findings with evidence)
- Repairs (array of repair items with costs)
- Field Assessment (inspector's initial opinion)
- Evidence (array of all files, linked to findings)

---

## Next Steps

1. **Approve MVP scope** - Confirm these 10 features
2. **Create mockups** - Phase 1 deliverable
3. **Stakeholder review** - Ensure UX is acceptable
4. **Build Phase 2** - Mobile form implementation
5. **Build Phase 3** - Evidence capture enhancements

---

**Last Updated**: July 5, 2026

**Maintainer**: @DegenAnon1488
