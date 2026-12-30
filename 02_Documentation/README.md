# JanSahayak AI — Team LazyCoders

> Agentic AI-assisted public grievance intelligence and resolution platform  
> HackFusion 2026–27

## Repositories and live application

- **HackFusion submission:** https://github.com/gurvekartik6/Team-LazyCoders
- **Original application repository / source of truth:** https://github.com/gurvekartik6/grievance-addressable-system-hackfusion
- **Live application:** https://grievance-addressable-system-hackfu.vercel.app/

The original application repository remains the source of truth for deployed code and existing Vercel/Render deployment connections. This repository is the HackFusion submission package and must not replace the original deployment source.

## 1. Project overview

JanSahayak AI is an intelligent public grievance management and governance platform connecting citizens, helpdesk staff, departments, field officers, reviewers and administrators through a structured grievance lifecycle.

A conventional portal mainly records a complaint and displays its status. JanSahayak AI aims to assist the complete process: understand a citizen's issue, guide registration, retrieve eligible historical context, identify related incidents, route authorized work, support field execution, review evidence, communicate progress and provide operational intelligence.

AI classifications, similarity matches, scores and root-cause hypotheses are advisory. Official actions remain subject to backend authorization and appropriate human review.

## 2. Problem being addressed

Citizens may struggle to identify the correct department, write a structured complaint, repeatedly visit offices, understand progress or communicate with authorities when connectivity is poor. Helpdesk staff may need to re-enter information. Departments can receive incomplete or duplicate reports and lack historical context. Cases involving multiple departments can be difficult to coordinate. Administrators need more than complaint totals: they need visibility into recurring problems, deadlines and evidence.

JanSahayak AI addresses these gaps through assisted intake, historical intelligence, role-based workspaces, evidence-aware workflows, communication channels and operational analytics.

## 3. Citizen-facing features

### AI-assisted grievance registration
Citizens describe an issue in everyday language. Guided prompts collect details such as issue type, category, location and urgency, and ask follow-up questions when required information is missing. The system prepares a structured draft that the citizen can review and correct before explicitly confirming submission.

### Multilingual conversational and voice-assisted intake
The conversational experience is designed for people who prefer local languages or speaking rather than typing. Speech recognition and text-to-speech depend on browser/device and configured providers. Recognized text should be displayed for correction before submission. Real-device and language-specific acceptance must be checked before claiming universal voice support.

### Helpdesk and assisted registration
The helpdesk journey supports people who need human guidance to register or complete a grievance. Staff can help navigate the process and capture required information. The resulting grievance must still follow citizen review and confirmation rules; assisted entry must not become an unapproved submission on the citizen's behalf.

### Telephone / calling access
A telephone-oriented registration and calling experience supports citizens who may not be comfortable using a web form. Live call completion depends on telephony-provider configuration, approved credentials, consent, service availability and end-to-end verification.

### Citizen dashboard and tracking
The citizen workspace provides access to grievance records and recorded progress. Depending on the case and permissions, the journey includes submission, assignment/progress information, evidence milestones, resolution proposal, review, feedback, dispute and reopening information. Internal staff-only notes and restricted employee information must not be exposed in citizen views.

### JanSahayak Community
JanSahayak Community is a community-oriented feed for eligible public grievances. It helps people discover issues affecting their locality and support public issues rather than treating every grievance as isolated.
- Public visibility must be an explicit citizen choice.
- Only grievances eligible for public discovery should be considered.
- Review/moderation is required before public publication.
- Private grievances, sensitive details, contact information and protected evidence remain private.
- Community support does not replace official department review or resolution.

### Offline-friendly PWA and draft recovery
The PWA and draft-recovery work is intended to help citizens retain work during connectivity interruptions and continue later. Offline drafts and persistence foundations exist. Full device encryption/key lifecycle, all-role offline workspaces and complete synchronization behavior require separate end-to-end verification; this README does not claim those areas are universally complete.

### Evidence, feedback and dispute
Citizens can provide permitted supporting evidence and respond to a proposed resolution. Where the workflow allows, a citizen can dispute a resolution and request reopening. Case history is intended to retain relevant lifecycle events rather than silently replacing an earlier decision.

## 4. Department, officer, reviewer and administrator workspaces

### Department workspace
- Review grievances in authorized departmental queues.
- Inspect relevant case and historical context.
- Monitor workload, pending cases and deadline/SLA information.
- Coordinate supporting work where another department is involved.
- Manage work within jurisdiction and role permissions.

### Field-officer workspace
- View authorized assignments and work orders.
- Review the issue and relevant linked context.
- Record field progress and inspection information.
- Submit evidence and propose a resolution.
- Keep work-order progress distinct from final grievance acceptance.

### Reviewer workspace
- Review evidence and resolution proposals.
- Record authorized review outcomes and notes.
- Handle cases requiring additional scrutiny.
- Keep protected evidence and internal remarks within authorized views.

### Administrator workspace
- Monitor grievance and department-level operational information.
- Review workload, overdue cases and SLA warnings.
- Inspect approximate geographic hotspots and recurring categories.
- Review disputes, audit events and operational health.
- Use resource and scenario insights as decision support, not guaranteed forecasts.

## 5. Seven HackFusion showcase extensions

These are the seven numbered HackFusion showcase areas. They are distinct from communication channels such as calling, SMS, WhatsApp and email. The order 01–07 is intentional.

### 01 — Live policy and schema changes
Policy/category configuration is versioned so changes can be managed and their context retained. The intended behavior includes controlled re-evaluation of open grievances when applicable. Production policy or database changes must be reviewed and migrated deliberately; a policy update must not bypass citizen or human-review safeguards.

### 02 — Adversarial inputs and prompt injection
Citizen-provided text and retrieved content are untrusted input. The agent workflow uses controlled tools, policy gates and backend authorization rather than allowing model text to perform unrestricted administrative actions. Prompt-injection resistance is an ongoing security requirement and must continue to be tested; complete immunity is not claimed.

### 03 — Department dependencies and hand-off loops
A grievance may require a primary department and supporting departments. Work orders and dependency context help staff coordinate hand-offs and follow related work. Assignment authority remains in the backend. Cross-department evidence sharing and the complete escalation lifecycle remain bounded by permissions and the implementation status in the project's audit material.

### 04 — Resolution evidence and visual comparison
The workflow supports evidence submission and human comparison of associated before/after material. Evidence can be linked to a case and reviewed as part of a proposed resolution. A server-side record timestamp does not prove when a camera captured an image; automated visual authenticity, camera verification and complete anti-spoofing are not claimed.

### 05 — Silent citizens and poor connectivity
Offline drafts and persistence/outbox foundations help address intermittent connectivity. The design also considers citizens who may not respond to every update. Automatic reminder coverage, delivery confirmation and complete synchronization across all user workspaces need independent end-to-end verification.

### 06 — Recurring hotspots and possible root causes
Historical grievances can be aggregated by approximate locality, category, time and status to surface recurring patterns. The platform can present root-cause hypotheses and investigation suggestions. These are advisory signals, not causal proof or calibrated probabilities. Ambiguous or unknown localities should not be presented as precise geographic facts.

### 07 — Reopening and escalating missed deadlines
The grievance lifecycle includes dispute/reopening concepts, case history, SLA/deadline state and deadline alerts. Reopening and deadline-monitoring foundations exist. A complete multi-step escalation ladder and fully verified end-to-end escalation chain should not be claimed until remaining acceptance evidence is complete.

## 6. Communication agents and channels

Communication channels provide relevant receipts or progress updates and support accessible service. Delivery is separated from the core grievance transaction so a provider outage does not silently change the grievance's business state.

| Channel / agent | Purpose | Important boundary |
|---|---|---|
| Calling / telephone agent | Telephone access and assisted registration journeys | Live call success depends on provider, consent, configuration and verification. |
| SMS agent | Short receipts, status alerts and action prompts | Provider acceptance is not necessarily handset delivery. |
| WhatsApp agent | Eligible citizen communication and updates | Requires approved business/provider setup, templates where applicable, consent and recipient eligibility. |
| Email agent | Registration receipts and transactional updates | Provider events and delivery outcomes must be reconciled; an API request alone does not prove inbox delivery. |
| n8n workflow automation | Orchestrates selected backend events and delivery-status workflows | Activation and production URL must be verified independently. |
| Langfuse observability | Agent execution tracing and diagnostic visibility | A local trace or integration code does not prove a public live dashboard is accessible. |

The integration documentation describes an assignment-event workflow and a communication delivery-status monitor. The team has identified **three active n8n workflow URLs** for submission; insert their exact URLs only after verification. Do not publish webhook tokens, callback secrets, API keys or credential screenshots. Add the Langfuse live project URL only after the exact URL and access scope are confirmed.

## 7. AI and intelligence capabilities

- **Agent orchestration:** LangGraph coordinates multi-step intake and agent workflows.
- **Adaptive intake:** guides the citizen through missing or ambiguous fields.
- **Historical retrieval:** multilingual embeddings and hybrid retrieval surface eligible past grievance context.
- **Incident matching:** suggests potentially related reports; human confirmation is required where the workflow requires it.
- **Policy and category checks:** deterministic backend rules constrain classification and action eligibility.
- **Predictive risk and SLA insights:** provide operational warnings and estimates, not guarantees.
- **District insights and hotspots:** summarize recurring categories and approximate locality-level patterns.
- **Evidence-aware review:** presents evidence and relevant case context to authorized reviewers.
- **Tracing and diagnostics:** configured observability components support inspection of agent and service execution.

## 8. Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Agent orchestration | LangGraph and controlled backend tools |
| Database | PostgreSQL / Neon PostgreSQL |
| Semantic retrieval | pgvector, multilingual embeddings, hybrid retrieval |
| Migrations | Alembic |
| Workflow automation | n8n |
| Email | Resend integration |
| Telephony / messaging | Configured calling, SMS and WhatsApp provider adapters |
| Observability | Langfuse and application telemetry |
| Hosting | Vercel frontend, Render backend, Neon database |

Provider availability depends on environment configuration. Optional AI provider calls are advisory and may not be enabled in every environment.

## 9. Architecture and grievance lifecycle

See [Architecture_Diagram.png](Architecture_Diagram.png) for the high-level architecture.

Typical lifecycle:
1. Citizen starts a web, PWA, helpdesk or telephone-assisted journey.
2. Intake assistance collects and structures the issue.
3. Citizen reviews and confirms the grievance.
4. FastAPI validates permissions and business rules and persists the grievance.
5. Retrieval and incident intelligence provide eligible historical context.
6. Authorized routing creates department work and officer work orders.
7. Field staff record progress and submit evidence.
8. An authorized reviewer evaluates the resolution proposal.
9. The citizen receives an update and can provide feedback or dispute/reopen where allowed.
10. Analytics aggregate permitted operational data for department and administrator views.

## 10. Privacy, security and responsible AI

- Enforce role-based and resource-level authorization in backend services.
- Keep private grievance details and evidence out of public community views.
- Require explicit consent for public publication and appropriate communication.
- Keep credentials and webhook secrets in secure environment configuration; never commit them.
- Validate webhook signatures and use idempotency for event processing.
- Avoid placing personal complaint text, contact information or sensitive evidence in external workflow payloads unless explicitly required and approved.
- Treat AI classifications, similarity matches, risk estimates and root-cause hypotheses as advisory.
- Require human review for sensitive decisions, evidence disagreements and official resolution decisions.
- Preserve relevant audit and case-history events.

## 11. Deployment

| Component | Deployment role |
|---|---|
| Frontend | Vercel |
| Backend API | Render |
| Database | Neon PostgreSQL |
| Workflow automation | Configured n8n instance |
| Agent observability | Configured Langfuse project |

**Deployment-source rule:** the original repository, https://github.com/gurvekartik6/grievance-addressable-system-hackfusion, remains the source of truth for the deployed application. Do not connect this submission repository as a replacement Vercel or Render source.

## 12. Known limitations and verification boundaries

The project's traceability/audit record distinguishes passing isolated tests from incomplete or externally unverified behavior. Real-device multilingual voice validation, full reminder and supervisor receipt evidence, complete cross-department coordination, camera authenticity/anti-spoofing, the full escalation ladder, remote Langfuse trace receipt/public dashboard access and live provider delivery require independent verification. A source file, workflow export, mock test or provider API acceptance is not proof of end-to-end production delivery.

## 13. Local setup

See:
- [Installation Guide](../06_Setup_Instructions/Installation_Guide.md)
- [Requirements](../06_Setup_Instructions/Requirements.txt)
- [Environment Configuration](../06_Setup_Instructions/Environment_Configuration.md)

For current application code and the latest implementation, use the original source repository. Never use real citizen data or production credentials in local demos or test fixtures.

## 14. Expected impact

- **Citizens:** simpler registration, assisted access, clearer progress and a consent-based community channel.
- **Departments:** structured reports, historical context, workload visibility and coordination support.
- **Field officers:** traceable assignments, work orders and evidence submission.
- **Administrators:** recurring-pattern and SLA visibility to support investigation and resource planning.
- **Governance:** a more accountable workflow separating AI assistance from authorized human decisions.

---

**JanSahayak AI — Making public grievance services more accessible, intelligent and accountable.**

Built by **Team LazyCoders** for HackFusion 2026–27.
