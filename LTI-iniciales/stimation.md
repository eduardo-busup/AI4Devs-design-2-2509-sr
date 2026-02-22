# LTI – Product Backlog Estimation Matrix

Scoring scale used:

- **Impact**: Low / Medium / High / Very High  
- **Urgency**: Low / Medium / High  
- **Complexity**: Low / Medium / High / Very High  
- **Effort Estimate**: S (≤2 weeks), M (2–4 weeks), L (1–2 months), XL (2+ months)  

---

| # | User Story | Impact (User & Business Value) | Urgency | Complexity & Effort | Risks & Dependencies |
|---|------------|--------------------------------|---------|--------------------|----------------------|
| 1 | Create and Configure Job Position | **Very High** – Core platform functionality; enables hiring workflows | High | Medium – **M** | Dependency on data model, RBAC, and automation engine foundation |
| 2 | Unified Hiring Dashboard | **High** – Operational visibility & efficiency | High | Medium – **M** | Depends on Job, Application, Stage tracking; real-time infra |
| 3 | Submit Application | **Very High** – Critical entry point for candidates | Very High | Medium – **M** | Dependency on resume parsing, storage, notification system |
| 4 | Automatic Candidate Ranking | **Very High** – Major differentiation via AI | High | High – **L** | AI model quality risk, bias mitigation, data availability |
| 5 | Manage Candidate Stage | **Very High** – Core ATS functionality | Very High | Medium – **M** | Depends on job pipeline model & automation triggers |
| 6 | Structured Interview Feedback | **High** – Improves decision quality | High | Medium – **M** | Depends on Interview entity, RBAC, AI summarization |
| 7 | Live Hiring Decision Workspace | **High** – Collaboration differentiator | Medium | High – **L** | Requires WebSockets, AI comparison, feedback integration |
| 8 | Configure Hiring Automation Rule | **Very High** – Automation-first differentiation | Medium | Very High – **XL** | Complex workflow engine; event-driven architecture dependency |
| 9 | Automatic Candidate Notifications | **High** – Efficiency & candidate experience | High | Medium – **M** | Depends on automation engine & email infrastructure |
| 10 | Generate Optimized Job Description | Medium – AI value-add but not core MVP blocker | Medium | Medium – **M** | Depends on AI text generation integration |
| 11 | Compare Candidates with AI | High – Decision intelligence differentiator | Medium | High – **L** | Requires structured candidate data & ranking engine |
| 12 | Predict Hiring Outcomes | Medium–High – Strategic intelligence layer | Low (Phase 2) | Very High – **XL** | Needs historical data; ML maturity risk |
| 13 | Access Hiring Metrics | High – Required for leadership visibility | Medium | Medium – **M** | Depends on analytics data pipeline & tracking events |
| 14 | Manage User Roles and Permissions | **Very High** – Security & compliance critical | Very High | Medium – **M** | Must precede enterprise rollout; affects all modules |

---

# Key Observations

### 🚀 MVP-Critical Stories (High Impact + High Urgency + Moderate Effort)
- Create Job Position
- Submit Application
- Manage Candidate Stage
- Unified Hiring Dashboard
- Manage User Roles and Permissions
- Automatic Candidate Ranking (if AI is part of MVP positioning)

### 🧠 Differentiation Layer (Phase 1.5 – 2)
- Live Hiring Decision Workspace
- Compare Candidates with AI
- Configure Automation Rule (full engine)
- Generate Optimized Job Description

### 📊 Advanced Intelligence (Phase 2+)
- Predict Hiring Outcomes
- Advanced Analytics Optimization

---

If you’d like, I can now:

- Convert this into a **prioritized roadmap (Now / Next / Later)**  
- Add **RICE scoring** for quantitative prioritization  
- Or generate a **release plan across 3 milestones**  