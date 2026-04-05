# PRD — ATS/LTI: Applicant Tracking System for SMEs
**Version:** 1.0  
**Date:** 2026-04-05  
**Author:** Product Management — LTI  
**Status:** Ready for Implementation  

---

## AGENT INSTRUCTIONS (read first)

> This PRD is structured for sequential execution by AI agents. Each phase is self-contained and estimable in 5–15 minutes. Before starting any phase:
> 1. Confirm all dependencies from prior phases are marked DONE.
> 2. Only touch files/entities explicitly listed in the phase scope.
> 3. Run acceptance criteria as a checklist before marking the phase complete.
> 4. Do NOT modify anything listed under "Frozen Contracts" of any phase.

---

## 1. Product Overview

**Product Name:** ATS/LTI  
**Type:** SaaS B2B  
**Target Market:** Small and medium-sized enterprises (SMEs) with high applicant volumes and lean HR teams.  
**Core Problem:** SMEs receiving high volumes of applications lack affordable, AI-powered tools to screen, rank, and communicate with candidates efficiently — wasting recruiter time on low-signal work.  
**Solution:** An AI-native ATS that automates resume parsing, candidate scoring, chatbot pre-screening, and interview scheduling while giving recruiters a clean Kanban-based pipeline view.

---

## 2. Objectives

| # | Objective | Success Signal |
|---|-----------|----------------|
| O1 | Reduce recruiter time-to-shortlist by 60% | Avg. shortlist generated in <2 hours per job posting |
| O2 | Automate >80% of initial candidate screening | ≥80% of applicants scored without manual input |
| O3 | Achieve candidate NPS ≥ 45 via chatbot experience | Candidate satisfaction survey post-chatbot interaction |
| O4 | Enable multi-job-board distribution from a single action | 1-click posting to ≥3 external boards |
| O5 | GDPR-compliant data handling from day 1 | Zero compliance findings in external audit |

---

## 3. Stakeholders

| Role | Name/Team | Interest | Influence |
|------|-----------|----------|-----------|
| Product Owner | LTI Product Team | Feature scope, roadmap | High |
| CTO | LTI Engineering | Architecture, feasibility | High |
| Recruiters (primary users) | SME HR Teams | Usability, pipeline visibility | High |
| Hiring Managers | Business Units | Candidate quality, speed | Medium |
| Candidates | External applicants | Application UX, communication | Medium |
| Legal/Compliance | LTI Legal | GDPR, data retention | High |
| DevOps | LTI Infra | AWS deployment, scalability | Medium |

---

## 4. User Personas

### P1 — Recruiter (primary)
SME HR generalist managing 5–20 open roles simultaneously. Needs fast pipeline overview, batch screening, and candidate communication tools.

### P2 — Hiring Manager
Business unit lead who reviews shortlisted candidates, provides interview feedback, and makes final decisions.

### P3 — Candidate
Job seeker applying through a company career page. Values transparency, speed of communication, and a simple application experience.

---

## 5. User Stories

### Epic E1: Candidate Application & Intake

| ID | Story | Benefit |
|----|-------|---------|
| US-01 | As a **candidate**, I want to submit my resume and personal details through a company's career page, so that I can apply to a job in under 5 minutes. | Reduces drop-off at application stage |
| US-02 | As a **candidate**, I want the system to automatically parse my resume, so that I don't have to re-enter my work history manually. | Reduces friction; increases completion rate |
| US-03 | As a **candidate**, I want to interact with a chatbot that asks me qualifying questions, so that I can demonstrate my fit before a human reviews my application. | Improves engagement and information quality |
| US-04 | As a **recruiter**, I want each new application to automatically generate a structured candidate profile, so that I can start evaluation immediately. | Eliminates manual data entry |

### Epic E2: AI Screening & Ranking

| ID | Story | Benefit |
|----|-------|---------|
| US-05 | As a **recruiter**, I want AI to score and rank candidates against a job's requirements, so that I can focus on the top 10% first. | Prioritizes high-signal candidates |
| US-06 | As a **recruiter**, I want to see AI-generated comments explaining each score, so that I can validate or override the ranking with confidence. | Builds trust in AI recommendations |
| US-07 | As a **hiring manager**, I want to view a ranked shortlist for my open positions, so that I can prepare for interviews without reading all resumes. | Reduces time spent on low-fit candidates |

### Epic E3: Pipeline Management

| ID | Story | Benefit |
|----|-------|---------|
| US-08 | As a **recruiter**, I want to view all candidates for a job in a Kanban board organized by interview stage, so that I can instantly see pipeline status. | Pipeline at a glance |
| US-09 | As a **recruiter**, I want to drag and drop candidates between stages, so that I can update their status without navigating away from the pipeline view. | Reduces clicks and context-switching |
| US-10 | As a **recruiter**, I want to configure custom interview stages per job posting, so that workflows match my team's hiring process. | Flexibility per team/role |

### Epic E4: Interview Scheduling & Collaboration

| ID | Story | Benefit |
|----|-------|---------|
| US-11 | As a **recruiter**, I want to schedule interviews directly from the ATS and have them sync to Google/Outlook calendars, so that coordination is eliminated. | Saves scheduling overhead |
| US-12 | As a **hiring manager**, I want to submit structured interview feedback within the ATS, so that all evaluations are centralized. | Single source of truth for decisions |
| US-13 | As a **recruiter**, I want role-based access controls, so that interviewers only see what they need. | Data security and privacy |

### Epic E5: Job Posting & Distribution

| ID | Story | Benefit |
|----|-------|---------|
| US-14 | As a **recruiter**, I want to publish a job posting to multiple external job boards in one click, so that visibility is maximized without extra effort. | More applicants, less work |
| US-15 | As a **recruiter**, I want to build and update a branded career page without developer help, so that we attract candidates proactively. | Reduces dependency on engineering |

### Epic E6: Analytics & Compliance

| ID | Story | Benefit |
|----|-------|---------|
| US-16 | As a **recruiter**, I want a dashboard showing time-to-hire, pipeline conversion, and source effectiveness, so that I can continuously improve our process. | Data-driven decisions |
| US-17 | As a **legal officer**, I want candidates to be able to request data deletion and for the system to enforce retention policies, so that we remain GDPR-compliant. | Regulatory compliance |

---

## 6. Non-Goals (Out of Scope)

The following are explicitly excluded from this PRD. Do not implement, infer, or stub these unless a future PRD supersedes this one.

- **Payroll or HRIS integration** — handled by downstream systems
- **Employee onboarding** — begins after offer acceptance; out of scope
- **Performance management** — post-hire tracking is not an ATS concern
- **Video interview hosting** — integration with Zoom/Teams is in scope; building a proprietary video platform is not
- **Background check execution** — triggering third-party checks is in scope; processing results internally is not
- **Multi-tenancy architecture migration** — the initial version targets single-tenant deployments per client
- **Native mobile applications** — the web app must be mobile-responsive; no iOS/Android apps
- **AI model training infrastructure** — consume managed AI APIs; no custom model training pipeline
- **Job offer negotiation tooling** — offer letter generation is in scope; negotiation workflows are not

---

## 7. Technical Requirements

### 7.1 Stack (Frozen — do not change without CTO sign-off)
- **Frontend:** React 18 + TypeScript + React Bootstrap
- **Backend:** Node.js + Express + TypeScript (DDD layering: domain / application / presentation / infrastructure)
- **ORM:** Prisma
- **Database:** PostgreSQL
- **File Storage:** AWS S3 (resumes/CVs)
- **Hosting:** AWS (ECS for services, RDS for database, API Gateway)
- **AI Services:** Consumed via managed APIs (OpenAI / Anthropic / AWS Bedrock) — no self-hosted models

### 7.2 Architecture Constraints
- API-first: all UI interactions go through the REST API
- AI capabilities are exposed as dedicated microservices (Resume Parser, Chatbot, Ranking Engine, Predictive Analytics)
- All inter-service communication is authenticated (JWT)
- GDPR: personal data fields are tagged and subject to retention/deletion workflows

### 7.3 Performance Requirements
- Resume parsing: <10 seconds end-to-end
- AI ranking for 500 candidates: <30 seconds
- Page load (LCP): <2.5 seconds on 4G
- API p95 latency: <500ms for all non-AI endpoints

### 7.4 Security Requirements
- Auth: JWT with refresh tokens; RBAC with roles: `admin`, `recruiter`, `hiring_manager`, `interviewer`
- File uploads: PDF and DOCX only, max 10MB, virus-scanned before processing
- PII fields encrypted at rest
- Audit log for all data access and mutations on candidate records

---

## 8. Data Model (Core Entities)

```
Candidate ──< Application >── JobPosting
Application ──1 Resume
Application ──< ScreeningResult
ScreeningResult ──< Interview >── Recruiter
ChatSession ──1 Candidate
ChatSession ──< ScreeningResult
Interview ──< Feedback >── Recruiter
JobPosting ──1 InterviewFlow ──< InterviewStep
```

Key fields per entity are defined in `/LTI-LR/README.md` (ER diagram section). Prisma schema is the source of truth.

---

## 9. Metrics of Success

| Metric | Baseline | Target (6 months) |
|--------|----------|-------------------|
| Time to shortlist (per job) | ~8 hours | <3 hours |
| % candidates auto-screened | 0% | ≥80% |
| Recruiter NPS | N/A | ≥50 |
| Candidate NPS | N/A | ≥45 |
| Pipeline stage update time | Manual, ~5 clicks | 1 drag (<2 seconds) |
| Job posting distribution time | 30–60 min | <5 min |
| GDPR deletion request SLA | Manual | Automated, <72 hours |

---

## 10. Risks

| ID | Risk | Probability | Impact | Mitigation |
|----|------|-------------|--------|------------|
| R1 | AI scoring bias against protected classes | Medium | High | Audit scoring model quarterly; add bias detection layer |
| R2 | Managed AI API rate limits under peak load | Medium | High | Async queue for AI jobs; retry with backoff |
| R3 | GDPR breach due to improper data retention | Low | Critical | Automated retention policies + legal review before launch |
| R4 | Low recruiter adoption due to UX complexity | Medium | High | Usability testing with 5 SME recruiters before Phase 3 |
| R5 | Job board API deprecations breaking distribution | Medium | Medium | Abstraction layer over job board adapters |
| R6 | Resume file format diversity breaking parser | High | Medium | Support PDF + DOCX only; fail gracefully with manual fallback |

---

## 11. Implementation Phases

> **Agent execution rules (apply to all phases):**
> - Read the phase's "Scope" before writing any code.
> - Validate "Acceptance Criteria" as a checklist — all items must pass before marking DONE.
> - Never modify anything in "Frozen Contracts."
> - Phases must be executed in order. Do not parallelize across phases unless explicitly noted.

---

### Phase 1 — Data Foundation & Auth
**Estimated time:** 10–15 min  
**Depends on:** Nothing (entry point)  
**Goal:** Establish the database schema, seed data, and JWT authentication layer.

#### Scope
- Prisma schema for all core entities (Candidate, JobPosting, Application, Resume, ScreeningResult, ChatSession, Interview, Recruiter, Feedback, InterviewFlow, InterviewStep)
- Initial seed data: 1 company, 2 recruiters, 2 job postings, 3 candidates, 1 interview flow with 3 steps
- Auth endpoints: `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`
- RBAC middleware: roles `admin`, `recruiter`, `hiring_manager`, `interviewer`
- JWT issued on login, validated on every protected route

#### Acceptance Criteria
- [ ] `npx prisma migrate dev` completes without errors
- [ ] `npx prisma db seed` populates all entities with test data
- [ ] `POST /auth/login` returns a valid JWT for seeded recruiter credentials
- [ ] Protected route returns `401` when no token is provided
- [ ] Protected route returns `403` when token role is insufficient
- [ ] All entity relationships enforce referential integrity (FK constraints present)

#### Frozen Contracts (do NOT change in later phases)
- Prisma entity names and primary key types (UUID)
- JWT payload shape: `{ sub: userId, role: RoleEnum, iat, exp }`
- Auth endpoint paths: `/auth/*`

#### What Must NOT Change
- Core entity field names once seeded (rename via migration only)
- Database port (5432) and connection string format

---

### Phase 2 — Candidate Intake API
**Estimated time:** 10–15 min  
**Depends on:** Phase 1 DONE  
**Goal:** Build the REST endpoints for candidate application submission, resume upload, and profile creation.

#### Scope
- `POST /candidates` — create candidate + application record
- `POST /upload` — upload resume (PDF/DOCX, max 10MB) to S3, return file URL
- `GET /candidates/:id` — retrieve candidate profile with education, experience, resumes
- Input validation: email regex, phone format, required fields
- Resume file stored in S3; `Resume` record linked to `Application`
- Virus scan hook on upload (can be stubbed for non-prod)

#### Acceptance Criteria
- [ ] `POST /candidates` with valid payload returns `201` with candidate UUID
- [ ] `POST /candidates` with missing email returns `400` with field-level error message
- [ ] `POST /upload` with PDF <10MB returns `200` with `{ fileUrl, fileKey }`
- [ ] `POST /upload` with `.exe` file returns `400 Unsupported file type`
- [ ] `POST /upload` with file >10MB returns `413`
- [ ] `GET /candidates/:id` returns nested education and work experience arrays
- [ ] `GET /candidates/:nonexistent` returns `404`
- [ ] All endpoints require valid JWT (Phase 1 auth middleware applied)

#### Frozen Contracts
- `POST /candidates` request body shape (additions allowed; removals require version bump)
- `Resume.fileUrl` field — S3 URL format
- Upload endpoint path: `POST /upload`

#### What Must NOT Change
- File type whitelist: PDF and DOCX only
- Candidate UUID generation strategy (Prisma `uuid()` default)

---

### Phase 3 — AI Resume Parsing Microservice
**Estimated time:** 10–15 min  
**Depends on:** Phase 2 DONE  
**Goal:** Implement the resume parsing microservice that extracts structured data from uploaded resumes.

#### Scope
- Dedicated AI microservice (separate Express app or Lambda function): `POST /ai/parse-resume`
- Input: `{ fileUrl: string, applicationId: UUID }`
- Calls managed AI API (OpenAI/Anthropic) with resume text extracted from file
- Output: structured JSON `{ name, email, phone, skills[], education[], workExperience[] }`
- Writes parsed data back to the `Candidate` and related records via internal API call
- Core ATS Service triggers parsing async after upload completes (event or direct call)
- Parsing errors logged; candidate profile flagged as `parse_status: "failed"` — does NOT block application

#### Acceptance Criteria
- [ ] `POST /ai/parse-resume` with valid PDF URL returns structured JSON within 10 seconds
- [ ] Parsed `skills` array contains at least 1 item for a resume with listed skills
- [ ] On AI API error, endpoint returns `502` and logs the error; candidate is flagged `parse_status: failed`
- [ ] Parsed data is written to the correct `Candidate` record in the database
- [ ] Service endpoint is not publicly accessible (internal network only or requires service token)
- [ ] Parsing does not block the candidate application flow (async invocation confirmed)

#### Frozen Contracts
- Microservice internal API contract: `POST /ai/parse-resume` input/output schema
- `parse_status` field on Candidate: `pending | completed | failed`

#### What Must NOT Change
- Resume parsing must remain async — never block the candidate submission response
- AI provider abstraction layer: swap provider without changing caller code

---

### Phase 4 — AI Candidate Screening & Ranking
**Estimated time:** 10–15 min  
**Depends on:** Phase 3 DONE  
**Goal:** Implement AI-driven scoring and ranking of candidates per job posting.

#### Scope
- AI microservice endpoint: `POST /ai/rank-candidates`
- Input: `{ jobPostingId: UUID }`
- Fetches all `Application` records for the job with parsed candidate profiles
- Calls AI API with job description + candidate profiles to generate scores
- Output: ranked list `[{ applicationId, score: float 0–100, comments: string }]`
- Writes `ScreeningResult` records (score + comments) to the database
- Recruiter-facing API: `GET /positions/:id/candidates` returns candidates sorted by AI score
- Ranking can be triggered manually by recruiter OR automatically after N applications

#### Acceptance Criteria
- [ ] `POST /ai/rank-candidates` returns ranked list within 30 seconds for ≤500 candidates
- [ ] Each result contains `applicationId`, `score` (0–100 float), and non-empty `comments`
- [ ] `ScreeningResult` records are persisted to the database after ranking
- [ ] `GET /positions/:id/candidates` returns candidates ordered by descending AI score
- [ ] If AI API fails mid-batch, completed scores are saved; failed ones are retried
- [ ] Ranking job is idempotent: re-running updates existing `ScreeningResult` rather than duplicating
- [ ] `hiring_manager` and `recruiter` roles can view rankings; `interviewer` cannot

#### Frozen Contracts
- `ScreeningResult` schema: `{ id, applicationId, ai_score: float, ai_comments: string, screened_date }`
- Score range: 0.0–100.0 (not 0–1, not 1–5)

#### What Must NOT Change
- Candidate data used for ranking must come only from parsed profile — not raw resume file
- Scores must be explainable (comments field is mandatory, not optional)

---

### Phase 5 — Conversational Chatbot Screening
**Estimated time:** 10–15 min  
**Depends on:** Phase 2 DONE (can run in parallel with Phase 3–4 if agents available)  
**Goal:** Implement the AI chatbot that conducts initial candidate screening and generates a structured report.

#### Scope
- AI microservice endpoint: `POST /ai/chat` (streaming or polling)
- Input: `{ candidateId: UUID, jobPostingId: UUID, message: string, sessionId?: UUID }`
- Maintains `ChatSession` with full transcript
- Bot asks 5–8 qualifying questions derived from job requirements
- Bot answers candidate questions about the role
- On session completion (`POST /ai/chat/complete`): generates `ScreeningResult` from transcript
- Chatbot embedded on the candidate-facing career page (React widget)
- Session timeout: 30 minutes of inactivity closes session

#### Acceptance Criteria
- [ ] New `ChatSession` created on first message with a new `sessionId`
- [ ] Chatbot response arrives within 5 seconds per message
- [ ] `ChatSession.transcript` is updated after each exchange
- [ ] `POST /ai/chat/complete` generates a `ScreeningResult` linked to the session
- [ ] Chatbot gracefully handles off-topic questions with a redirect response
- [ ] Session expires after 30 min inactivity (subsequent messages start a new session)
- [ ] Chatbot UI is accessible (WCAG 2.1 AA: keyboard navigable, screen-reader compatible)
- [ ] Candidate identity is verified via application token before chat starts (prevents anonymous sessions)

#### Frozen Contracts
- `ChatSession` schema: `{ id, candidateId, transcript: JSONB, started_at, ended_at }`
- Chat completion endpoint: `POST /ai/chat/complete`

#### What Must NOT Change
- Transcript stored as JSONB array of `{ role: "user"|"assistant", content: string, timestamp }`
- Chatbot must not store PII beyond what is already in the candidate profile

---

### Phase 6 — Pipeline Management UI (Kanban)
**Estimated time:** 10–15 min  
**Depends on:** Phase 4 DONE, Phase 1 DONE  
**Goal:** Build the recruiter-facing Kanban board for pipeline visualization and candidate stage management.

#### Scope
- React component: `KanbanBoard` — columns = `InterviewStep` names for a given `InterviewFlow`
- Candidate cards display: name, AI score badge, application date, current stage
- Drag-and-drop between columns updates `Application.current_stage` via `PUT /candidates/:id/stage`
- `GET /positions/:id/candidates` feeds the board (grouped by stage)
- `GET /positions/:id/interviewflow` fetches column definitions
- Filter bar: by AI score range, date range, application status
- Recruiter can open a candidate detail drawer without leaving the board

#### Acceptance Criteria
- [ ] Kanban board renders within 2.5 seconds for 100 candidates
- [ ] Dragging a card to a new column calls `PUT /candidates/:id/stage` and updates UI optimistically
- [ ] If stage update fails, card snaps back to original column with an error toast
- [ ] AI score badge is color-coded: green ≥70, yellow 40–69, red <40
- [ ] Filter by score range correctly hides/shows cards without a page reload
- [ ] Board is responsive: columns scroll horizontally on mobile (<768px)
- [ ] Only `recruiter` and `admin` roles can drag cards; `hiring_manager` is read-only

#### Frozen Contracts
- Stage update endpoint: `PUT /candidates/:id/stage` with body `{ stageId: UUID }`
- Column order is driven by `InterviewStep.order` field (ascending)

#### What Must NOT Change
- Optimistic UI update pattern on drag — do not wait for API response to move card
- Column definitions come from the backend, not hardcoded in the frontend

---

### Phase 7 — Interview Scheduling & Feedback
**Estimated time:** 10–12 min  
**Depends on:** Phase 6 DONE  
**Goal:** Enable interview scheduling with calendar sync and structured feedback collection.

#### Scope
- `POST /interviews` — schedule interview (links `ScreeningResult`, `Recruiter`, `scheduled_time`, `interview_mode`)
- Calendar sync: create Google Calendar event via OAuth2 (Outlook via Microsoft Graph is a stretch goal)
- Email notification sent to candidate on scheduling (template-based, not custom HTML)
- `POST /interviews/:id/feedback` — submit structured feedback `{ score: 1–5, comments: string }`
- `GET /interviews/:id/feedback` — retrieve all feedback for an interview (accessible to `recruiter` and `hiring_manager`)
- Interview modes: `video` | `phone` | `in_person`

#### Acceptance Criteria
- [ ] `POST /interviews` creates an `Interview` record and returns `201` with interview UUID
- [ ] Google Calendar event created within 5 seconds of scheduling (or queued if API is slow)
- [ ] Candidate receives email notification within 2 minutes of scheduling
- [ ] `POST /interviews/:id/feedback` rejects score outside 1–5 with `400`
- [ ] `GET /interviews/:id/feedback` returns all feedback entries for authorized roles
- [ ] `interviewer` role can submit feedback only for interviews they are assigned to
- [ ] Calendar OAuth token refresh is handled transparently (no manual re-auth required within 30 days)

#### Frozen Contracts
- Feedback score range: integer 1–5 (not float, not 0-based)
- Interview modes enum: `video | phone | in_person`

#### What Must NOT Change
- Email notifications are triggered server-side — never client-side
- Calendar integration uses OAuth2 — no hardcoded credentials

---

### Phase 8 — Job Posting, Distribution & Career Page
**Estimated time:** 10–15 min  
**Depends on:** Phase 1 DONE (can run in parallel with Phases 3–7 if agents available)  
**Goal:** Enable job creation, multi-board distribution, and branded career page generation.

#### Scope
- `POST /job-postings` — create job posting with title, description, requirements, salary range, status
- `POST /job-postings/:id/publish` — distribute to configured job boards (LinkedIn, Indeed, Glassdoor via adapters)
- Job board adapter pattern: each board is an isolated adapter implementing `{ publish(job): Promise<result> }`
- `GET /career-page/:companySlug` — public career page listing open positions (no auth required)
- Career page builder: recruiter can set logo, colors, tagline via `PUT /company/career-page-settings`
- `GET /job-postings/:id/stats` — application source tracking (which board drove applications)

#### Acceptance Criteria
- [ ] `POST /job-postings` creates record with status `draft` by default
- [ ] `POST /job-postings/:id/publish` calls at least 1 job board adapter and returns per-board results
- [ ] If one job board adapter fails, others still execute (fan-out, not sequential)
- [ ] `GET /career-page/:companySlug` returns only `status: open` postings without auth
- [ ] Career page renders in <2 seconds and is mobile-responsive
- [ ] Source tracking links are unique per job board (UTM or similar)
- [ ] Adding a new job board requires only a new adapter file — no changes to the publish endpoint

#### Frozen Contracts
- Job board adapter interface: `{ name: string, publish(job: JobPosting): Promise<{ success, externalId?, error? }> }`
- Career page public route: `GET /career-page/:companySlug`

#### What Must NOT Change
- Public career page requires NO authentication
- Job posting status machine: `draft → open → closed` (no skipping states)

---

### Phase 9 — Analytics Dashboard & GDPR Compliance
**Estimated time:** 10–15 min  
**Depends on:** Phases 6, 7, 8 DONE  
**Goal:** Deliver recruiter analytics and implement GDPR data subject rights.

#### Scope
- Analytics endpoints:
  - `GET /analytics/time-to-hire` — avg. days from application to offer, per job posting
  - `GET /analytics/pipeline-conversion` — conversion rate per stage per job posting
  - `GET /analytics/source-effectiveness` — applications and hires per source channel
- Frontend: analytics dashboard with charts (Chart.js or Recharts)
- GDPR:
  - `DELETE /candidates/:id/data` — anonymizes PII fields, deletes resume files from S3
  - `GET /candidates/:id/export` — returns full data export as JSON (data portability)
  - Automated retention: candidates with no activity for 24 months are auto-anonymized (cron job)
  - Audit log: all access and mutations on candidate records stored in `AuditLog` table

#### Acceptance Criteria
- [ ] `GET /analytics/time-to-hire` returns data within 2 seconds for up to 1,000 job postings
- [ ] Analytics dashboard charts render correctly for empty data states (no crashes)
- [ ] `DELETE /candidates/:id/data` replaces name/email/phone with `[REDACTED]` and deletes S3 files
- [ ] `GET /candidates/:id/export` returns valid JSON with all stored fields within 5 seconds
- [ ] Cron job runs nightly and processes candidates matching the 24-month retention rule
- [ ] Every `GET /candidates/:id` access creates an `AuditLog` entry with `userId`, `timestamp`, `action`
- [ ] `DELETE /candidates/:id/data` is restricted to `admin` role only

#### Frozen Contracts
- Anonymization strategy: replace PII with `[REDACTED]` — do NOT delete the record (preserves hiring analytics integrity)
- Audit log schema: `{ id, actorId, action, entityType, entityId, timestamp, metadata: JSONB }`

#### What Must NOT Change
- Retention period: 24 months of inactivity (legal requirement — do not change without legal sign-off)
- Data export format: JSON (not CSV, not PDF)

---

## 12. Global Acceptance Criteria (must pass before any production release)

- [ ] All Phase acceptance criteria are marked DONE
- [ ] API p95 latency <500ms measured under 200 concurrent users (non-AI endpoints)
- [ ] AI resume parsing completes in <10 seconds for 95% of submissions
- [ ] Zero high-severity findings in OWASP ZAP scan
- [ ] GDPR deletion flow verified by legal team
- [ ] Accessibility audit: WCAG 2.1 AA for candidate-facing pages
- [ ] Load test: 500 simultaneous candidates submitting applications without service degradation
- [ ] All RBAC rules verified: each role tested against each endpoint

---

## 13. Definition of Done (per phase)

A phase is DONE when:
1. All acceptance criteria in the phase checklist are passing.
2. No regressions introduced to previously passing phases (run the full test suite).
3. The phase's frozen contracts are intact (verified by diff review).
4. Code is reviewed (or self-reviewed by agent with a structured checklist).
5. Relevant API documentation is updated (OpenAPI spec in `/LTI-LR/openapi-spec.yaml`).

---

## 14. Appendix — Key File Locations

| Artifact | Location |
|----------|----------|
| Architecture diagrams (C4) | `LTI-LR/C4_*.svg` |
| ER diagram | `LTI-LR/README.md` (mermaid block) |
| Use case diagrams | `LTI-LR/*.svg` |
| AWS architecture | `LTI-LR/ats_architecture_on_aws.png` |
| Lean Canvas | `LTI-LR/lean-canvas.html` |
| PlantUML source | `LTI-LR/diagrams.puml` |
| User Stories | `LTI-LR/UserStories-LR.md` |
| This PRD | `LTI-LR/PRD-LR.md` |
