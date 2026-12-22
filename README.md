# CrimeGraph AI

## Explainable Crime Network Intelligence & Evidence Integrity Platform

**From Case Records to Connected Intelligence.**

---

## Project Overview

CrimeGraph AI is a full-stack AI-powered investigation-support web application for authorized police/investigation officers. It helps an officer investigate a new case by creating it, generating a case fingerprint, comparing it with historical records, discovering hidden relationships, detecting patterns, verifying evidence integrity, and generating professional investigation reports.

**Problem Statement:** SIH26189
**Track:** Software
**Theme:** Blockchain & Cybersecurity
**Sponsoring Ministry:** Ministry of Home Affairs (MHA)
**Event:** Smart India Hackathon 2026

---

## Ethical Safeguards

This is an INVESTIGATION SUPPORT system. The AI:
- Never declares a person is guilty or a criminal
- Never predicts someone will commit a crime
- Never recommends arrest automatically
- Uses terminology such as "Potential relationship," "Similarity score," "Investigative lead," "High-connectivity entity," "Pattern detected," "Requires officer verification"
- The final decision always belongs to the authorized officer

---

## Features

- **Dashboard** — Official NCRB 2023 Chennai cybercrime statistics + synthetic intelligence overview
- **New Case** — Create cases manually or upload documents for AI extraction; generates Case Fingerprint and NCRB context
- **Case Intelligence** — Explainable weighted similarity engine, "Why Similar?" breakdown, hidden connections, pattern detection, timeline anomaly detection, investigation assistant
- **Network Explorer** — Interactive graph visualization with React Flow; zoom, pan, filter, node details
- **Case Database** — Searchable, filterable, sortable case records with full case profiles
- **Official NCRB Data** — Dynamic CSV parsing with charts for Chennai cybercrime statistics and city comparison
- **Evidence Vault** — SHA-256 evidence hashing and integrity verification
- **Investigation Reports** — Comprehensive investigation briefs with 12 sections and text export
- **Audit & Security** — Tamper-evident chained audit ledger (blockchain prototype)
- **Settings** — Configurable similarity engine weights

---

## Architecture

```
Frontend: React + TypeScript + Vite
Styling:  Tailwind CSS
Charts:   Recharts
Graph:    React Flow
Backend:  Supabase (PostgreSQL + Edge Functions)
Database: PostgreSQL (via Supabase)
Auth:     Demo authentication with role-based access
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS 3 |
| Charts | Recharts |
| Graph Visualization | React Flow |
| Icons | Lucide React |
| Database | PostgreSQL (Supabase) |
| Edge Functions | Deno (Supabase) |
| Hashing | Web Crypto API (SHA-256) |

---

## Database Structure

### Official NCRB Data
- `ncrb_city_stats` — City-level cybercrime statistics from NCRB CSV

### Synthetic Investigation Data
- `cases` — Case records
- `persons` — Fictional persons linked to cases
- `vehicles` — Fictional vehicles linked to cases
- `communications` — Communication identifiers
- `locations` — Area locations
- `events` — Timeline events
- `evidence` — Evidence items with SHA-256 hashes
- `audit_logs` — Tamper-evident chained audit ledger
- `investigation_reports` — Generated investigation briefs
- `app_settings` — Configurable similarity weights

---

## NCRB Dataset Information

- **Source:** National Crime Records Bureau
- **Dataset:** Crime in India 2023
- **Table:** 9B.2
- **Coverage:** Metropolitan city cybercrime statistics
- **File:** `NCRB_CII_2023_Table_9B.2_0.csv`
- **Cities:** 19 metropolitan cities + total row

The application reads the CSV dynamically. Chennai values are extracted at runtime, not hardcoded.

---

## NCRB vs Synthetic Data

| Aspect | NCRB Data | Synthetic Data |
|--------|-----------|----------------|
| Source | Official government statistics | Computer-generated demo records |
| Level | Aggregated city-level | Individual case-level |
| Purpose | Statistics, comparison, context | Investigation demo, similarity, network |
| Badge | `[NCRB 2023 — OFFICIAL]` | `[SYNTHETIC — DEMO]` |

The NCRB dataset is aggregated city-level data — it does NOT contain individual FIRs, real people, phone numbers, or individual evidence. The synthetic case-level database is clearly labeled and never mixed with official statistics without source attribution.

---

## AI Similarity Methodology

The similarity engine uses a transparent, explainable weighted algorithm:

| Feature | Default Weight | Method |
|---------|---------------|--------|
| Crime Type | 20% | Exact match |
| Geographic | 20% | Haversine distance |
| Time | 10% | Time-of-day comparison |
| Modus Operandi | 25% | TF-IDF cosine similarity |
| Shared Entities | 20% | Person/vehicle/comm/location overlap |
| Other Context | 5% | Sub-category + year proximity |

Weights are configurable in Settings. The algorithm is fully transparent — no black-box model.

---

## Graph Methodology

- Nodes: CASE, PERSON, VEHICLE, LOCATION, COMMUNICATION, EVENT, EVIDENCE
- Edges represent relationships between entities
- Hidden connections discovered through shared entities (same vehicle, person, or communication ID across cases)
- High-connectivity entities identified by counting case connections
- Pattern detection: geographic clustering, time-of-day clustering, repeated M.O., repeated vehicles/persons/communications/locations
- Timeline anomaly detection: flags unrealistic travel distances between case locations in short time windows

---

## Evidence Hashing

- SHA-256 hash computed on upload using Web Crypto API
- Original hash stored at upload time
- Current hash compared on verification
- Status: VERIFIED (match) or INTEGRITY MISMATCH (difference)

---

## Tamper-Evident Audit Ledger

- Each audit record contains: block number, timestamp, officer ID, action, case ID, previous hash, current hash
- Current hash = SHA-256(block_number + timestamp + officer_id + action + case_id + previous_hash + data)
- Each block references the previous block's hash, forming a chain
- Verification recomputes all hashes and checks chain integrity
- Any tampering breaks the chain and is immediately detected
- This is a local prototype — structured for future blockchain/smart-contract integration

---

## Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Type checking
npm run typecheck
```

---

## Environment Variables

Supabase credentials are pre-configured:
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_DB_URL`

---

## Demo Credentials

| Role | Officer ID | Password | Access |
|------|-----------|----------|--------|
| Admin | ADMIN | admin123 | Full access |
| Investigator | INVESTIGATOR | invest123 | Cases, Network, Evidence, Reports |
| Analyst | ANALYST | analyst123 | Case analysis, Network, Read-only evidence |

---

## Demo Workflow

1. **Login** as ADMIN, INVESTIGATOR, or ANALYST
2. **Dashboard** — View official NCRB Chennai 2023 statistics
3. **New Case** — Click "Load Demo Case" for OTP Fraud case
4. **Case Fingerprint** — Auto-generated with NCRB context
5. **Case Intelligence** — Run similarity analysis
6. **Why Similar?** — View similarity breakdown
7. **Hidden Connections** — Discover shared entity networks
8. **Network Explorer** — Visualize investigation graph
9. **Pattern Detection** — View detected patterns
10. **Timeline Anomaly** — Check for inconsistencies
11. **Evidence Vault** — Verify SHA-256 integrity
12. **Audit Chain** — Verify tamper-evident ledger
13. **Investigation Brief** — Generate and export report

---

## Limitations

- The NCRB dataset is aggregated city-level data, not individual case records
- Synthetic case data is computer-generated for demonstration purposes
- Demo authentication is for hackathon demonstration only
- The audit ledger is a local hash chain prototype, not a real blockchain
- Document extraction uses a local parser, not a full NLP service

---

## Privacy Considerations

- No real personal data is stored or processed
- All person names, vehicle registrations, and communication identifiers are fictional
- Chennai area labels are used without real residential addresses
- No sensitive real-world data is present in the application
- The system is designed to support — not replace — officer judgment
