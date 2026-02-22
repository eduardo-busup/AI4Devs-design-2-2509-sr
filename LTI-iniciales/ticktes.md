# LTI – Sprint Planning Technical Task Breakdown  
*Scope: Core MVP Sprint (Foundational Hiring Workflow + AI Ranking)*

---

# USER STORY 1 – Create and Configure Job Position

---

## Task 1.1 – Design JobPosition Data Model

### 1. Clear and Concise Title  
Design and Implement JobPosition Database Schema

### 2. Detailed Description  
**Purpose:**  
To create the foundational data structure that supports job creation, hiring stages, and manager assignments.

**Specific Details:**  
- Fields: id (UUID), title, department, location, employmentType, description, status, createdAt, updatedAt  
- Relationship with User (Hiring Manager)  
- Support configurable hiring stages (stored as JSON or separate table)

### 3. Acceptance Criteria  
- JobPosition table created in DB  
- Hiring stages stored and retrievable  
- Relationships properly indexed  
- Migration scripts executed successfully  
- Unit tests validate CRUD operations  

### 4. Priority  
🔴 High

### 5. Effort Estimate  
5 Story Points

### 6. Assignment  
Backend Team

### 7. Tags  
`backend` `database` `core-feature` `sprint-1`

---

## Task 1.2 – Build Job Creation API Endpoint

### 1. Clear and Concise Title  
Develop Job Creation REST Endpoint

### 2. Detailed Description  
**Purpose:**  
Allow recruiters to create and configure job positions via API.

**Specific Details:**  
- POST /jobs endpoint  
- Input validation  
- Role-based permission check  
- Trigger automation event on creation  

### 3. Acceptance Criteria  
- Endpoint secured with RBAC  
- Returns 201 on success  
- Automation event emitted  
- API tests written and passing  

### 4. Priority  
🔴 High

### 5. Effort Estimate  
5 Story Points

### 6. Assignment  
Backend Team

### 7. Tags  
`backend` `api` `security`

---

## Task 1.3 – Implement Job Creation UI

### 1. Clear and Concise Title  
Create Job Creation Form UI

### 2. Detailed Description  
**Purpose:**  
Enable recruiters to create jobs through an intuitive interface.

**Specific Details:**  
- Form with validation  
- Stage configuration UI  
- Manager selection dropdown  
- Responsive design  

### 3. Acceptance Criteria  
- Form validates required fields  
- Successfully calls API  
- Displays success/error states  
- Mobile compatible  

### 4. Priority  
🔴 High

### 5. Effort Estimate  
5 Story Points

### 6. Assignment  
Frontend Team

### 7. Tags  
`frontend` `ui` `core-feature`

---

# USER STORY 2 – Unified Hiring Dashboard

---

## Task 2.1 – Aggregate Pipeline Metrics Service

### Title  
Develop Hiring Metrics Aggregation Service

### Description  
**Purpose:** Provide real-time overview of candidate stages and job metrics.

**Details:**  
- Query Applications by stage  
- Calculate bottlenecks  
- Provide workload metrics  

### Acceptance Criteria  
- Returns metrics per job  
- Handles pagination  
- Response time < 300ms  
- Unit tests passing  

### Priority  
🔴 High  

### Effort  
8 Story Points  

### Assignment  
Backend Team  

### Tags  
`backend` `analytics` `dashboard`

---

## Task 2.2 – Implement Real-Time Dashboard Updates

### Title  
Enable WebSocket-Based Live Updates

### Description  
**Purpose:** Ensure dashboard reflects stage changes instantly.

**Details:**  
- Integrate WebSocket service  
- Emit events on stage updates  
- Update UI dynamically  

### Acceptance Criteria  
- Stage changes reflected < 2 seconds  
- Multiple users see consistent updates  
- Load tested for concurrency  

### Priority  
🟠 Medium  

### Effort  
8 Story Points  

### Assignment  
Backend + Frontend  

### Tags  
`realtime` `websocket` `frontend` `backend`

---

# USER STORY 3 – Submit Application

---

## Task 3.1 – Application Submission API

### Title  
Develop Candidate Application Endpoint

### Description  
**Purpose:** Allow candidates to submit applications.

**Details:**  
- File upload handling (resume)  
- Create Application record  
- Trigger resume parsing event  

### Acceptance Criteria  
- File stored securely  
- Application saved in DB  
- Confirmation email sent  
- API integration tested  

### Priority  
🔴 Very High  

### Effort  
8 Story Points  

### Assignment  
Backend Team  

### Tags  
`backend` `file-upload` `candidate`

---

## Task 3.2 – Resume Parsing Integration

### Title  
Integrate AI Resume Parsing Service

### Description  
**Purpose:** Convert resume to structured data for ranking.

**Details:**  
- Extract skills, experience  
- Store structured fields  
- Handle parsing errors gracefully  

### Acceptance Criteria  
- Resume parsed successfully  
- Structured data saved  
- Fallback for failed parsing  
- Test cases implemented  

### Priority  
🔴 High  

### Effort  
13 Story Points  

### Assignment  
AI / Backend Team  

### Tags  
`ai` `nlp` `backend`

---

# USER STORY 4 – Automatic Candidate Ranking

---

## Task 4.1 – Candidate Scoring Engine

### Title  
Develop Candidate Matching & Scoring Logic

### Description  
**Purpose:** Generate AI-based match score between candidate and job.

**Details:**  
- Compare structured skills vs job requirements  
- Generate score (0–100)  
- Provide explainability summary  

### Acceptance Criteria  
- Score stored in Application  
- Ranking visible via API  
- Explanation returned  
- Performance benchmarked  

### Priority  
🔴 High  

### Effort  
13 Story Points  

### Assignment  
AI Team  

### Tags  
`ai` `ranking` `ml`

---

# USER STORY 5 – Manage Candidate Stage

---

## Task 5.1 – Stage Transition API

### Title  
Implement Candidate Stage Update Endpoint

### Description  
**Purpose:** Allow stage changes with automation triggers.

**Details:**  
- PATCH /applications/{id}/stage  
- Validate stage transitions  
- Emit automation event  

### Acceptance Criteria  
- Stage updated correctly  
- Event emitted  
- Audit log stored  
- API secured  

### Priority  
🔴 Very High  

### Effort  
8 Story Points  

### Assignment  
Backend Team  

### Tags  
`backend` `workflow` `automation`

---

## Task 5.2 – Drag-and-Drop Pipeline UI

### Title  
Implement Kanban Pipeline with Drag-and-Drop

### Description  
**Purpose:** Provide intuitive stage movement UI.

**Details:**  
- Drag-and-drop functionality  
- Optimistic UI updates  
- Real-time synchronization  

### Acceptance Criteria  
- Stage updates persist  
- Errors handled gracefully  
- Works on modern browsers  

### Priority  
🔴 High  

### Effort  
8 Story Points  

### Assignment  
Frontend Team  

### Tags  
`frontend` `ui` `kanban`

---

# Sprint Capacity Overview (Estimated Total)

- Backend: ~34 SP  
- Frontend: ~18 SP  
- AI: ~26 SP  
- Total: ~78 Story Points  

---

# Sprint Recommendation

For a 2-week sprint (assuming 40–50 SP capacity):

**Sprint 1 Focus (Core Flow MVP):**
- Job Creation (Backend + UI)
- Application Submission
- Stage Management API
- Basic Dashboard (without real-time)
- Initial Resume Parsing (basic version)

Advanced AI ranking and real-time updates can be Sprint 2.

---

This breakdown enables realistic sprint planning, dependency awareness, and clear team accountability.