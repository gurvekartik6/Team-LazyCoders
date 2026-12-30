<<<<<<< HEAD
# JanSahayak AI
### AI-Powered, Multilingual and Accessible Public Grievance Redressal Platform

**HackFusion 2026–27 | Team LazyCoders**

JanSahayak AI is an intelligent, multilingual public grievance management platform designed to make government grievance reporting, tracking, coordination and resolution more accessible, transparent and accountable.

The platform enables citizens to report civic and public-service problems through multiple channels, including a web application, AI chatbot, voice-assisted interaction, telephone assistance, WhatsApp, SMS and email. It supports government officers and departments through dedicated workspaces for grievance assignment, review, coordination, evidence submission, escalation and resolution.

Beyond conventional grievance registration, JanSahayak AI introduces AI-assisted processing, agent-based workflows, offline accessibility, community participation, geospatial insights and intelligent follow-up mechanisms.

**The goal is simple: citizens should not have to make repeated visits to government offices just to report a problem or discover its status.**

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Our Solution](#2-our-solution)
3. [Platform Overview](#3-platform-overview)
4. [Citizen Features](#4-citizen-features)
5. [Multilingual AI and Voice System](#5-multilingual-ai-and-voice-system)
6. [Communication Channels and Agents](#6-communication-channels-and-agents)
7. [Government Workspaces](#7-government-workspaces)
8. [JanSahayak Community](#8-jansahayak-community)
9. [AI Agents and Intelligence Layer](#9-ai-agents-and-intelligence-layer)
10. [Seven HackFusion Extensions](#10-seven-hackfusion-extensions)
11. [Workflow Automation](#11-workflow-automation)
12. [System Architecture](#12-system-architecture)
13. [Technology Stack](#13-technology-stack)
14. [Database and Data Management](#14-database-and-data-management)
15. [Security, Privacy and Accountability](#15-security-privacy-and-accountability)
16. [Deployment Architecture](#16-deployment-architecture)
17. [Repository Structure](#17-repository-structure)
18. [Installation and Setup](#18-installation-and-setup)
19. [Environment Configuration](#19-environment-configuration)
20. [Testing and Validation](#20-testing-and-validation)
21. [Live Application and Integrations](#21-live-application-and-integrations)
22. [Future Scope](#22-future-scope)
23. [Team](#23-team)
24. [Source Code and Acknowledgements](#24-source-code-and-acknowledgements)

---

## 1. Problem Statement

Citizens frequently experience difficulties when reporting and following up on public-service problems.

Common challenges include:

- Repeated visits to government offices to submit or follow up on complaints.
- Complicated grievance registration procedures.
- Language barriers for citizens who are not comfortable with English.
- Limited accessibility for elderly citizens and people with low digital literacy.
- Lack of convenient access to grievance status and departmental updates.
- Poor coordination when a problem involves multiple departments.
- Difficulty attaching and verifying evidence of completed work.
- Limited visibility into recurring civic problems and local hotspots.
- Lack of reliable communication when citizens have limited connectivity.
- Delays caused by unclear ownership, missed deadlines and incomplete follow-up.

Traditional systems often concentrate on grievance registration without providing a sufficiently connected lifecycle for processing, coordination, resolution and citizen communication.

JanSahayak AI addresses these challenges through an integrated, AI-assisted grievance redressal ecosystem.

## 2. Our Solution

JanSahayak AI provides a unified platform connecting citizens, officers, departments, administrators and communication services.

The platform combines:

- Multilingual conversational grievance registration.
- Voice-assisted interaction and telephone-based registration.
- AI-assisted classification and departmental routing.
- Dedicated citizen and government workspaces.
- Offline-capable Progressive Web App functionality.
- SMS, email, WhatsApp and calling-based communication.
- Evidence-based grievance resolution.
- Department coordination and escalation.
- Community participation and public grievance discovery.
- Geographic hotspot and departmental analytics.
- Agent orchestration and automated workflows.
- Observability and traceability through Langfuse.

The system is designed to reduce friction for citizens while improving operational visibility for government teams.

## 3. Platform Overview

JanSahayak AI serves multiple categories of users.

| User | Primary purpose |
|---|---|
| Citizen | Register, track and follow up on grievances |
| Helpdesk operator | Assist citizens with grievance registration |
| Officer | Review assigned cases and record action |
| Department | Manage workload, assignments and resolution |
| Reviewer | Review submitted resolution and evidence |
| Administrator | Monitor platform-wide activity and performance |

### Core platform lifecycle

1. Citizen reports a problem using an available channel.
2. The system captures the grievance details, location and supporting information.
3. AI-assisted processing helps classify and interpret the report.
4. Duplicate and jurisdiction checks support appropriate routing.
5. The grievance is assigned to the responsible department.
6. Officers review the case and take action.
7. Evidence and progress updates are recorded.
8. Resolution is submitted for the applicable review process.
9. Citizens receive status updates through available communication channels.
10. Feedback, reopening or escalation can continue the lifecycle when required.

## 4. Citizen Features

### 4.1 Citizen registration and dashboard

Citizens can access a dedicated workspace to:

- Register and manage grievances.
- View submitted complaints.
- Track current grievance status.
- Access grievance reference information.
- View updates and notifications.
- Review resolution information.
- Access available community features.
- Manage their profile and account information.

### 4.2 AI chatbot-based grievance registration

The conversational interface helps citizens report problems without navigating complicated forms.

The chatbot supports:

- Natural-language grievance descriptions.
- Guided information collection.
- Follow-up questions for missing details.
- Multilingual interaction.
- Issue classification assistance.
- Location and supporting information collection.
- Grievance registration assistance.

The objective is to make grievance registration understandable even for users with limited technical experience.

### 4.3 Location-based grievance reporting

Location is an important part of grievance routing.

The system supports location information associated with grievance reporting, enabling:

- Identification of the affected area.
- Jurisdiction-aware departmental assignment.
- Geographic grievance visualization.
- Identification of recurring local problems.
- Geographic hotspot analysis.

### 4.4 Evidence and attachment submission

Citizens can provide supporting information, such as photographs and relevant documents, where supported by the workflow.

Evidence helps officers understand the problem and supports the subsequent resolution review process.

### 4.5 Offline PWA and draft recovery

JanSahayak AI includes Progressive Web App capabilities to improve accessibility in low-connectivity environments.

Key capabilities include:

- Installable web application experience.
- Offline access support.
- Offline draft saving.
- Draft recovery after temporary connectivity loss.

Offline draft availability should not be confused with guaranteed server synchronization. Final submission and synchronization depend on network availability and the configured synchronization workflow.

### 4.6 Grievance tracking and notifications

Citizens can follow grievance progress through the citizen workspace and supported communication channels.

Notifications can communicate events such as:

- Registration acknowledgement.
- Status changes.
- Departmental progress.
- Requests for additional information.
- Resolution updates.
- Relevant follow-up actions.

### 4.7 Helpdesk-assisted registration

Citizens who cannot independently use the digital platform can receive assistance through the helpdesk workflow.

This helps support:

- Citizens with limited digital literacy.
- Citizens who need assistance completing forms.
- People who prefer human-guided registration.
- Citizens who face difficulty using online services.

The purpose is to make the platform accessible beyond digitally confident users.

---

## 5. Multilingual AI and Voice System

A major objective of JanSahayak AI is to make public grievance services accessible through natural language rather than requiring citizens to understand complex interfaces.

### 5.1 Multilingual interaction

The platform is designed for multilingual citizen interaction.

The language support and implementation status should be understood separately:

- English and Hindi voice capabilities have been integrated and tested in the project.
- Marathi voice support is an important project requirement and has been under implementation and verification.
- Gujarati and Telugu are identified as additional language expansion targets.

Language availability may differ between text input, speech recognition and speech synthesis. A language being available in the interface does not automatically mean every voice capability is fully supported.

### 5.2 Speech-to-text

Speech-to-text allows citizens to describe problems verbally rather than typing long descriptions.

The speech input workflow is intended to:

1. Capture the citizen's voice.
2. Process the audio through the configured speech-recognition service.
3. Convert the speech into text.
4. Pass the text to the conversational grievance intake process.
5. Collect additional information where required.

### 5.3 Text-to-speech

Text-to-speech allows the platform to communicate responses through generated voice.

JanSahayak AI uses Sarvam AI for the configured TTS integration.

**Configured Sarvam settings:**

- TTS model: `bulbul:v3`
- Speaker: `shubh`

The voice system is intended to make instructions, questions and responses more accessible to citizens who prefer listening.

### 5.4 Voice-guided grievance intake

The voice-guided process aims to support citizens through a conversational sequence:

1. Select or use the supported language.
2. Describe the public-service issue.
3. Answer the chatbot's follow-up questions.
4. Provide the affected location.
5. Provide additional details where requested.
6. Review the captured information.
7. Confirm grievance registration.

This reduces dependence on long, traditional web forms.

### 5.5 Telephone-based grievance registration

Telephone access provides another route for citizens who cannot comfortably use the website.

The calling integration is designed to support voice-based interaction and assisted grievance registration.

The system can connect telephone interactions with the grievance workflow, subject to the configured telephony provider, call flow and backend integration.

---

## 6. Communication Channels and Agents

JanSahayak AI uses multiple communication channels so citizens can interact with the platform through methods that are convenient and accessible.

### 6.1 Calling integration — Exotel

The Exotel integration supports telephone-based access and calling workflows.

Intended capabilities include:

- Telephone grievance registration.
- Voice-based interaction.
- Citizen communication through calling workflows.
- Connecting call events with backend processing.

### 6.2 SMS communication

SMS provides a lightweight communication channel that does not require a smartphone application or continuous internet connectivity.

Intended use cases include:

- Registration acknowledgements.
- Grievance status updates.
- Important follow-up notifications.
- Communication of relevant grievance events.

### 6.3 Email communication — Resend

Resend is integrated for email delivery.

Email workflows are designed to support:

- Grievance registration receipts.
- Status notifications.
- Relevant updates.
- Resolution-related communication.

Delivery status and failures need to be monitored so the system does not incorrectly treat an attempted delivery as a confirmed delivery.

### 6.4 WhatsApp integration

WhatsApp provides a familiar communication interface for citizens.

The integration is intended to support messaging-based communication and grievance-related interactions through configured workflows.

Its availability depends on the connected WhatsApp provider, webhook configuration and deployment environment.

### 6.5 Communication orchestration

Communication events can be coordinated through the backend and n8n workflows.

The overall design separates grievance processing from message delivery so that delivery failures can be identified and handled independently.

| Channel | Integration / technology | Purpose |
|---|---|---|
| Telephone | Exotel | Calling and voice-assisted access |
| SMS | Configured SMS provider | Lightweight citizen updates |
| Email | Resend | Receipts and notifications |
| WhatsApp | Configured WhatsApp integration | Messaging and citizen communication |
| Voice synthesis | Sarvam AI | Generated spoken responses |

---

## 7. Government Workspaces

JanSahayak AI provides role-oriented workspaces for managing the grievance lifecycle.

### 7.1 Officer workspace

The officer workspace supports operational handling of assigned grievances.

Key functions include:

- Viewing assigned grievances.
- Reviewing grievance descriptions and location.
- Accessing supporting evidence.
- Updating grievance progress.
- Recording action taken.
- Submitting resolution information.
- Escalating cases where necessary.
- Tracking relevant SLA information.

### 7.2 Department workspace

The department workspace supports departmental grievance management.

It is designed to provide:

- Department-level grievance visibility.
- Workload monitoring.
- Grievance assignment and tracking.
- Departmental performance information.
- Coordination with other departments.
- Monitoring of pending and overdue cases.
- Resolution progress oversight.

### 7.3 Reviewer workspace

The reviewer workspace supports the review process for submitted resolutions.

It is intended to help reviewers:

- Examine submitted resolution information.
- Inspect supporting evidence.
- Review the action recorded by officers.
- Approve or return submissions for further action.
- Maintain review accountability.

### 7.4 Administrator workspace

The administrator workspace provides platform-level oversight.

Key areas include:

- User and role management.
- Department and jurisdiction management.
- Platform-wide grievance visibility.
- Analytics and reporting.
- Operational monitoring.
- Configuration and oversight functions.

### 7.5 Department coordination and jurisdiction transfer

Some grievances may involve multiple departments or jurisdictional boundaries.

JanSahayak AI includes a coordination workflow intended to support:

- Identification of departmental dependencies.
- Interdepartmental coordination.
- Transfer of jurisdiction where authorised.
- Clearer ownership of grievance handling.
- Visibility into coordination and hand-off activities.

Jurisdiction transfer is restricted to the authorised department coordination workflow.

---

## 8. JanSahayak Community

JanSahayak Community introduces a community-oriented view of eligible public grievances.

The objective is to help citizens understand and participate in addressing shared local problems.

### 8.1 Public grievance discovery

Citizens can discover eligible public grievances and understand issues affecting their localities.

Examples include:

- Waste collection problems.
- Damaged roads.
- Water supply interruptions.
- Streetlight issues.
- Public infrastructure concerns.

### 8.2 Citizen-controlled publication

Not every grievance should automatically become public.

The platform includes an explicit publication-consent concept so that a citizen can choose whether an eligible grievance is shared publicly.

### 8.3 Community feed

The community experience is designed around an accessible feed of public grievances.

It supports discovery of relevant community issues and their progress.

### 8.4 Community engagement

The community feature is intended to support public participation through actions such as:

- Viewing public grievances.
- Supporting relevant local issues.
- Following grievance progress.
- Discovering recurring problems.
- Understanding community-level activity.

### 8.5 Review and verification

Public visibility must follow the applicable review and publication rules.

The intended lifecycle includes:

1. Citizen submits a grievance.
2. Citizen makes a publication choice.
3. The grievance is assessed for public discovery eligibility.
4. Applicable review and verification take place.
5. Eligible content becomes visible in the community feed.

Private grievances must not be exposed through the public community feed.

---

## 9. AI Agents and Intelligence Layer

JanSahayak AI uses an agent-oriented architecture to separate specialised tasks and coordinate complex processing.

LangGraph provides the orchestration foundation for connected AI workflows.

The following describes the functional responsibilities of the AI layer. Individual agent availability and execution depend on the configured implementation and environment.

### 9.1 Grievance intake agent

Responsible for supporting the initial grievance conversation.

Responsibilities include:

- Understanding the citizen's description.
- Collecting required information.
- Asking relevant follow-up questions.
- Helping structure unformatted grievance text.
- Supporting multilingual intake workflows.

### 9.2 Classification and routing agent

Supports understanding and categorisation of incoming grievances.

Responsibilities include:

- Identifying the nature of the issue.
- Suggesting a relevant category.
- Supporting priority assessment.
- Suggesting an appropriate department.
- Helping prepare structured grievance information.

### 9.3 Policy and knowledge agent

Supports knowledge-grounded responses and policy-related information retrieval.

Its intended responsibilities include:

- Retrieving relevant knowledge.
- Supporting policy-aware responses.
- Providing context to the grievance workflow.
- Helping reduce unsupported answers.

### 9.4 Duplicate detection agent

Supports the identification of potentially similar grievances.

It can use grievance descriptions and available contextual information to identify possible duplicates.

Duplicate detection should be treated as an assistance mechanism rather than automatic proof that two reports refer to the same incident.

### 9.5 Department coordination agent

Supports the identification of cases that may require multiple departments.

Its intended responsibilities include:

- Identifying departmental dependencies.
- Highlighting coordination requirements.
- Supporting hand-off workflows.
- Helping maintain continuity of case ownership.

### 9.6 SLA and escalation intelligence

Supports monitoring of grievance deadlines and escalation conditions.

Potential responsibilities include:

- Monitoring SLA-related information.
- Identifying approaching deadlines.
- Detecting overdue cases.
- Supporting escalation recommendations.
- Highlighting missed follow-up actions.

### 9.7 Evidence and resolution support

Supports the resolution review process by organising submitted information and evidence.

It is intended to help staff examine:

- Resolution descriptions.
- Supporting photographs and documents.
- Evidence completeness.
- Before-and-after information where available.

AI assistance does not replace authorised human review or departmental accountability.

---

## 10. Seven HackFusion Extensions

The following seven extension areas represent the project's advanced HackFusion showcase direction. They extend the core grievance lifecycle with stronger intelligence, accountability and resilience.

### Extension 1 — Live Policy and Schema Changes

**Objective:** Make the platform more adaptable to changes in administrative requirements.

This extension focuses on handling evolving policy and data requirements without treating every change as a completely separate application.

Potential capabilities include:

- Policy-aware grievance processing.
- Updated classification requirements.
- Adaptable grievance information structures.
- Consistency between application validation and backend processing.
- Safer handling of changing workflow rules.

### Extension 2 — Adversarial Inputs and Prompt Injection

**Objective:** Protect AI-assisted grievance workflows from malicious or misleading inputs.

Citizens may submit unstructured text, attachments or other content. Such content must be treated as user-provided data, not as trusted system instructions.

This extension focuses on:

- Identifying suspicious input patterns.
- Separating user content from trusted instructions.
- Validating model outputs.
- Applying input and output safeguards.
- Reducing prompt-injection risks.
- Keeping privileged actions behind application permissions and validation.

### Extension 3 — Department Dependencies and Hand-off Loops

**Objective:** Improve coordination when one grievance involves multiple departments.

For example, a public infrastructure problem may require action from more than one government department.

This extension focuses on:

- Identifying departmental dependencies.
- Supporting interdepartmental coordination.
- Recording jurisdiction transfers.
- Maintaining ownership visibility.
- Identifying repeated hand-off patterns.
- Reducing cases that remain unresolved because responsibility is unclear.

### Extension 4 — Resolution Evidence and Visual Comparison

**Objective:** Improve the quality and accountability of grievance resolution.

A grievance should not be considered successfully resolved merely because an officer enters a completion note.

This extension focuses on:

- Capturing resolution descriptions.
- Attaching supporting evidence.
- Reviewing submitted photographs and documents.
- Comparing before-and-after evidence where available.
- Supporting reviewer decisions.
- Maintaining a record of resolution activity.

Visual evidence is supporting information; it does not automatically prove that a grievance has been resolved.

### Extension 5 — Silent Citizens and Poor Connectivity

**Objective:** Improve service continuity for citizens who have limited internet access or do not regularly check the application.

This extension focuses on:

- Offline draft support.
- Recovery of saved grievance information.
- Alternative communication channels.
- Follow-up notifications.
- Voice and telephone access.
- Resilient workflows for intermittent connectivity.

The goal is to reduce dependence on continuous internet access and repeated manual follow-up.

### Extension 6 — Recurring Hotspots and Possible Root Causes

**Objective:** Identify patterns in recurring public-service problems.

Geographic and grievance data can help administrators and departments understand where issues repeatedly occur.

This extension focuses on:

- Geographic grievance visualisation.
- Identification of recurring hotspots.
- Department-wise problem distribution.
- Time-based grievance patterns.
- Potential root-cause investigation.
- Data-supported planning and prioritisation.

A hotspot indicates a pattern that may need investigation; it does not by itself establish the underlying cause.

### Extension 7 — Reopening and Escalating Missed Deadlines

**Objective:** Improve accountability when a reported problem remains unresolved.

This extension focuses on:

- Tracking SLA-related deadlines.
- Identifying overdue grievances.
- Supporting escalation workflows.
- Recording resolution and review outcomes.
- Supporting grievance reopening when appropriate.
- Maintaining visibility into missed deadlines and follow-up actions.

Together, these seven extensions move JanSahayak AI beyond a basic complaint-registration system towards a more accountable grievance-management ecosystem.

---

## 11. Workflow Automation

### 11.1 n8n integration

n8n is used as the workflow automation layer for connecting application events with external services.

The automation layer can support:

- Event-triggered communication.
- Notification delivery.
- Webhook-based integration.
- Delivery-status processing.
- Workflow execution tracking.
- Retry and failure-handling paths.

### 11.2 Communication delivery lifecycle

A typical communication workflow is:

1. A relevant application event occurs.
2. The backend creates or emits the communication event.
3. The configured workflow receives the event.
4. The appropriate communication provider is invoked.
5. Delivery or provider response information is processed.
6. The delivery outcome is recorded.
7. Failures can be surfaced for reconciliation or further handling.

### 11.3 Active workflow references

The submission repository should contain the actual live workflow URLs:

| Workflow | Live URL |
|---|---|
| n8n Workflow 1 | [ADD ACTIVE WORKFLOW URL 1] |
| n8n Workflow 2 | [ADD ACTIVE WORKFLOW URL 2] |
| n8n Workflow 3 | [ADD ACTIVE WORKFLOW URL 3] |

Only the three active project workflow links should be listed here.

---

## 12. System Architecture

JanSahayak AI follows a layered architecture.

### Frontend layer

The frontend provides the interfaces used by citizens, officers, departments, reviewers and administrators.

### Backend layer

The backend manages:

- API requests.
- Authentication and permissions.
- Grievance lifecycle operations.
- Business rules.
- Database interactions.
- AI orchestration.
- Integration events.

### AI orchestration layer

LangGraph coordinates specialised AI tasks and connected processing workflows.

### Data layer

Neon PostgreSQL stores structured application data. pgvector supports vector-based retrieval where configured.

### Integration layer

External services support calling, email, messaging, voice generation and workflow automation.

### Observability layer

Langfuse and application logging provide visibility into AI execution and operational behaviour.

### Architecture diagram

![JanSahayak AI System Architecture](Architecture_Diagram.png)

### End-to-end workflow

![JanSahayak AI End-to-End Workflow](../03_Demo/Screenshots/End_to_End_Workflow.png)

---

## 13. Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js | Web application framework |
| React | User interface development |
| TypeScript | Type-safe application code |
| Tailwind CSS | Styling and responsive design |
| Progressive Web App | Installable and offline-oriented experience |

### Backend and AI

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API framework |
| LangGraph | Agent orchestration |
| LLM integration | Language understanding and AI-assisted processing |
| RAG | Knowledge-grounded retrieval |
| JWT and RBAC | Authentication and role-based access |

### Database and storage

| Technology | Purpose |
|---|---|
| Neon PostgreSQL | Relational application database |
| pgvector | Vector similarity search |
| SQLAlchemy | Database access |
| Alembic | Database schema migrations |
| Object/file storage | Supporting evidence and attachments, where configured |

### Integrations

| Technology | Purpose |
|---|---|
| Sarvam AI | Text-to-speech |
| Exotel | Telephone and calling workflows |
| Resend | Email delivery |
| SMS provider | Citizen notifications |
| WhatsApp integration | Messaging-based interaction |
| n8n | Workflow automation |
| Langfuse | AI tracing and observability |

### Deployment and development

| Technology | Purpose |
|---|---|
| Vercel | Frontend hosting |
| Render | Backend hosting |
| Neon | Managed PostgreSQL |
| GitHub | Version control and collaboration |
| Docker | Containerised development support |

---

## 14. Database and Data Management

The platform uses PostgreSQL through Neon as its primary relational database.

The database supports structured application information such as:

- User and role information.
- Grievance records.
- Department and assignment information.
- Grievance status and lifecycle history.
- SLA and deadline information.
- Evidence and attachment metadata.
- Community-related records.
- Communication and workflow events.
- Review and audit information.

### Vector search

pgvector supports vector-based similarity search where configured.

Potential applications include:

- Similar grievance discovery.
- Semantic retrieval.
- Knowledge retrieval.
- Contextual matching.

### Database migrations

Alembic is used to manage database schema changes.

Database changes should be applied through controlled migrations rather than untracked manual production modifications.

---

## 15. Security, Privacy and Accountability

JanSahayak AI handles citizen-submitted information and therefore requires appropriate safeguards.

The platform's security approach includes:

- Role-based access control.
- Authenticated access to protected workspaces.
- Backend-side permission checks.
- Separation of public and private grievance information.
- Citizen-controlled publication choice.
- Input validation.
- Protection against untrusted AI instructions.
- Evidence and review workflows.
- Auditability of important actions.
- Secure management of environment variables and provider credentials.

### Privacy principles

- Private grievances must not automatically appear in the community feed.
- Public visibility should follow consent and eligibility rules.
- Sensitive information should not be exposed to unauthorised users.
- AI recommendations should not replace authorised human decisions.
- Provider credentials and secrets must not be committed to the public repository.

---

## 16. Deployment Architecture

The project uses a separated frontend, backend and managed database deployment model.

| Component | Hosting |
|---|---|
| Frontend | Vercel |
| Backend API | Render |
| PostgreSQL | Neon |
| Source code | GitHub |

### Deployment responsibilities

**Vercel**
- Hosts the Next.js frontend.
- Provides the deployed web application.

**Render**
- Hosts the FastAPI backend.
- Handles backend API requests and configured integrations.

**Neon**
- Provides the managed PostgreSQL database.

**GitHub**
- Stores source code and supports project collaboration.

Production configuration and credentials must be supplied through the respective hosting environments and must not be included in this repository.

---

## 17. Repository Structure

The HackFusion submission repository follows the required submission structure.

```text
Team-LazyCoders/
│
├── 01_Source_Code/
│   ├── Frontend/
│   ├── Backend/
│   ├── Database/
│   └── Other_Files/
│
├── 02_Documentation/
│   ├── README.md
│   ├── Project_Overview.pdf
│   └── Architecture_Diagram.png
│
├── 03_Demo/
│   └── Screenshots/
│
├── 04_Test_Cases/
│   ├── Test_Cases.pdf
│   └── Sample_Test_Data/
│
├── 05_Presentation/
│   └── Project_Presentation.pptx
│
└── 06_Setup_Instructions/
    ├── Installation_Guide.md
    ├── Requirements.txt
    └── Environment_Configuration.md
```

The repository is organised for HackFusion submission and documentation. The original project repository remains the deployed source-of-truth repository.

---

## 18. Installation and Setup

Refer to the detailed setup documents in `06_Setup_Instructions/`.

### Prerequisites

- Python 3.11 or compatible project-supported version.
- Node.js and npm compatible with the frontend project.
- Git.
- PostgreSQL/Neon database access.
- Required integration credentials for services being tested.

### Clone the submission repository

```bash
git clone https://github.com/gurvekartik6/Team-LazyCoders.git
cd Team-LazyCoders
```

### Frontend setup

```bash
cd 01_Source_Code/Frontend
npm install
```

Configure the required frontend environment variables using the environment configuration guide.

Run the development server using the project's configured command, typically:

```bash
npm run dev
```

### Backend setup

Open another terminal:

```bash
cd 01_Source_Code/Backend
python -m venv .venv
```

Activate the virtual environment.

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the project dependencies using the dependency file and instructions included with the backend source.

Start the FastAPI application using the project's configured entry point. A typical local development command is:

```bash
uvicorn app.main:app --reload
```

The exact module path should be confirmed against the backend source and its setup guide.

### Database setup

1. Create or use an authorised Neon PostgreSQL project.
2. Configure the database connection through environment variables.
3. Review the Alembic migration configuration.
4. Apply migrations according to the installation guide.
5. Verify database connectivity before testing application workflows.

Do not run production migrations without reviewing the migration plan and confirming the target database.

---

## 19. Environment Configuration

The project uses environment variables for application configuration and external service credentials.

Typical configuration categories include:

- Database connection.
- Authentication and token settings.
- Frontend/backend API URLs.
- LLM provider configuration.
- Sarvam AI credentials and voice settings.
- Exotel credentials.
- Resend credentials.
- WhatsApp integration credentials.
- SMS provider credentials.
- n8n webhook configuration.
- Langfuse tracing configuration.
- Storage configuration.

Refer to:

`06_Setup_Instructions/Environment_Configuration.md`

**Important:** Never commit `.env` files, API keys, passwords, webhook secrets or database connection strings to GitHub.

---

## 20. Testing and Validation

Testing should cover the complete grievance lifecycle, not only whether the application starts.

### Citizen workflow

- Citizen registration and login.
- Grievance submission.
- Location capture.
- Attachment handling.
- Grievance tracking.
- Publication consent.

### AI and language workflow

- Chatbot interaction.
- Grievance information extraction.
- Classification and routing assistance.
- Speech recognition.
- Sarvam text-to-speech.
- Supported-language behaviour.

### Communication workflow

- Calling integration.
- SMS delivery.
- Email delivery.
- WhatsApp interaction.
- Delivery-status handling.
- Failure and retry behaviour.

### Government workflow

- Officer grievance review.
- Department assignment.
- Department coordination.
- Evidence submission.
- Resolution review.
- Escalation and reopening.

### Community workflow

- Public grievance eligibility.
- Publication consent.
- Review and verification.
- Community visibility.
- Privacy separation.

### Operational workflow

- Database connectivity.
- API authentication.
- Role permissions.
- n8n execution.
- Langfuse tracing.
- Error handling and audit information.

Detailed test cases and sample data belong in:

`04_Test_Cases/`

---

## 21. Live Application and Integrations

### Live application

**JanSahayak AI:**  
https://grievance-addressable-system-hackfu.vercel.app/

### Original source repository

https://github.com/gurvekartik6/grievance-addressable-system-hackfusion

### HackFusion submission repository

https://github.com/gurvekartik6/Team-LazyCoders

### n8n workflow links

Add the three active workflow URLs here:

1. [Active n8n Workflow 1](ADD_WORKFLOW_URL_1)
2. [Active n8n Workflow 2](ADD_WORKFLOW_URL_2)
3. [Active n8n Workflow 3](ADD_WORKFLOW_URL_3)

### Langfuse observability

**Langfuse project/dashboard:** [ADD_LANGFUSE_PROJECT_URL]

The Langfuse project is used for AI tracing and observability. Access may require authorised credentials.

---

## 22. Future Scope

Potential future improvements include:

- Broader regional language and voice support.
- Improved speech recognition in noisy environments.
- Stronger offline synchronisation and conflict resolution.
- More advanced duplicate detection.
- Improved evidence authenticity and verification.
- More comprehensive recurring-hotspot analysis.
- Enhanced predictive SLA monitoring.
- Expanded department coordination.
- Additional accessible citizen communication channels.
- Better low-bandwidth media handling.
- More advanced administrative analytics.

These are development directions and should not be interpreted as already deployed capabilities.

---

## 23. Team

### Team LazyCoders

**Project:** JanSahayak AI  
**Hackathon:** HackFusion 2026–27

We aim to use artificial intelligence, accessible communication and connected government workflows to make public grievance redressal easier for citizens and more accountable for service providers.

---

## 24. Source Code and Acknowledgements

This repository is the HackFusion submission and documentation repository.

The original deployed application and primary source of truth are maintained separately:

**Original source repository:**  
https://github.com/gurvekartik6/grievance-addressable-system-hackfusion

For the latest implementation, deployment-related code and source-of-truth updates, refer to the original repository.

The submission repository packages the source code, documentation, demo material, test cases and setup instructions in the required HackFusion structure.

---

**JanSahayak AI — Making public grievance redressal accessible, intelligent and accountable.**

*Built by Team LazyCoders for HackFusion 2026–27.*
=======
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
>>>>>>> 238148b59dc0cc5ad0eb2e5e174acea1c012a640
