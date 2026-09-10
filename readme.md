# SwarmAI — Context-Aware Multi-Agent AI for Disaster Resilience

> **Detect Faster • Respond Smarter • Protect Together**

SwarmAI is a context-aware, multi-agent artificial intelligence platform designed to improve disaster detection, verification, coordination and emergency response.

The system combines **multimodal disaster validation, geographic context, historical disaster memory, specialized AI agents, emergency resource intelligence, route optimization and real-time communication** into a unified disaster response platform.

SwarmAI is designed around a simple objective:

**Transform disaster reports into reliable, coordinated and actionable emergency decisions.**

---

## PCCOE International Grand Challenge 2026

### Theme

**AI for Climate Change**

### Focus Area

**Disaster Resilience, Public Health & Community Well-being**

### Project

**SwarmAI — Context-Aware Multi-Agent AI for Disaster Resilience**

---

# 1. Problem Statement

Climate-induced disasters such as floods, wildfires, earthquakes, landslides and extreme weather events require rapid and coordinated response.

However, disaster response systems often face several challenges:

* Incoming reports may be incomplete, inaccurate or misleading.
* Images alone cannot establish whether a reported disaster is genuine.
* Disaster information is often fragmented across different systems.
* Emergency teams may lack a unified real-time operational view.
* Selecting the right emergency infrastructure can be difficult during rapidly evolving incidents.
* Traffic conditions and road accessibility can delay emergency response.
* Historical disaster information is often not effectively incorporated into current decisions.
* Communities may not receive timely emergency notifications.

### The Idea

**SwarmAI uses AI to validate disaster reports using image, description and geographic context, then coordinates specialized AI agents to recommend resources, routes and emergency actions in real time.**

---

# 2. Objectives

SwarmAI aims to:

1. **Validate disaster reports**

   * Analyze submitted images, descriptions and coordinates.
   * Detect potentially inconsistent or unreliable reports.

2. **Perform contextual verification**

   * Cross-check visual evidence against geographic and incident context.
   * Identify geographically implausible disaster reports.

3. **Classify disasters and estimate severity**

   * Identify the type of disaster.
   * Estimate severity and potential impact.

4. **Use historical disaster memory**

   * Retrieve relevant information from previous incidents.
   * Provide historical context to the current response workflow.

5. **Coordinate specialized AI agents**

   * Enable Emergency, Traffic, Medical and Resource agents to collaboratively analyze an incident.

6. **Identify relevant emergency infrastructure**

   * Find nearby hospitals, shelters, fire stations and other response facilities according to the disaster context.

7. **Optimize emergency response routes**

   * Consider disaster location and traffic conditions while generating response routes.

8. **Provide real-time situational awareness**

   * Display incident information, agent decisions, resources and routes on a unified map-based dashboard.

9. **Support emergency communication**

   * Provide real-time dashboard updates and prototype SMS notifications.

---

# 3. Proposed Solution

SwarmAI follows a complete disaster intelligence pipeline:

```text
User / Citizen Report
        |
        v
Image + Description + Location
        |
        v
Disaster Validation
        |
        +---- Image Evidence
        +---- Description
        +---- Geographic Context
        |
        v
Disaster Classification
        |
        v
Severity Assessment
        |
        v
Historical Memory Retrieval
        |
        v
Swarm Orchestrator
        |
        +-------------------------------+
        |               |               |
        v               v               v
   Emergency        Traffic          Medical
      Agent           Agent            Agent
        |               |               |
        +---------------+---------------+
                        |
                        v
                 Resource Agent
                        |
              +---------+---------+
              |                   |
              v                   v
       Resource Selection    Route Optimization
              |                   |
              +---------+---------+
                        |
                        v
             Real-Time Command Center
                        |
             +----------+----------+
             |                     |
             v                     v
        Intelligent Map       SMS Alerts
             |
             v
      Disaster Memory Storage
```

---

# 4. System Workflow

### Step 1 — Disaster Reporting

A user provides:

* Disaster image(s)
* Incident description
* Location
* Geographic coordinates

The system accepts the incident as an initial report rather than immediately treating it as a confirmed disaster.

---

### Step 2 — Context-Aware Validation

SwarmAI evaluates the report using multiple signals:

```text
Visual Evidence
      +
Incident Description
      +
Geographic Context
      =
Validation Decision
```

This prevents the system from relying only on image classification.

For example, an image representing a coastal high-tide event should be considered inconsistent if the reported location is geographically incapable of experiencing that phenomenon.

---

### Step 3 — Disaster Classification

Once the evidence passes validation, the system identifies:

* Disaster type
* Severity
* Estimated impact
* Potential emergency requirements

---

### Step 4 — Historical Memory Retrieval

Relevant historical incidents are retrieved from the disaster memory system.

The retrieved information can provide context about:

* Previous incidents
* Similar disaster types
* Historical response patterns
* Location-specific information
* Previous operational decisions

The current incident is treated separately from historical records to prevent the system from using the current event as its own historical evidence.

---

### Step 5 — Multi-Agent Reasoning

The validated disaster is passed to the SwarmAI orchestration layer.

Specialized agents analyze different dimensions of the incident:

| Agent               | Responsibility                                              |
| ------------------- | ----------------------------------------------------------- |
| **Emergency Agent** | Severity, hazard assessment and emergency actions           |
| **Traffic Agent**   | Traffic conditions, infrastructure and emergency routing    |
| **Medical Agent**   | Casualty impact, medical requirements and healthcare access |
| **Resource Agent**  | Resource availability, selection and allocation             |

The agents communicate through the orchestration workflow to produce a coordinated response.

---

# 5. Agentic Architecture

SwarmAI uses a specialized multi-agent architecture instead of relying on a single general-purpose AI response.

```text
                 Swarm Orchestrator
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
   Emergency         Traffic          Medical
      Agent           Agent            Agent
       |                |                |
       +----------------+----------------+
                        |
                        v
                 Resource Agent
                        |
                        v
                 Response Decision
```

### Emergency Agent

Analyzes:

* Disaster severity
* Hazard propagation
* Emergency requirements
* Evacuation considerations

### Traffic Agent

Analyzes:

* Traffic conditions
* Disaster-area accessibility
* Nearby emergency infrastructure
* Emergency response routes

### Medical Agent

Analyzes:

* Estimated casualties
* Medical requirements
* Healthcare accessibility
* Medical response priorities

### Resource Agent

Analyzes:

* Available emergency units
* Required resources
* Resource allocation
* Operational priorities

---

# 6. Intelligent Map Intelligence

The SwarmAI map is designed to become **disaster-aware rather than simply displaying coordinates**.

The identified disaster determines what infrastructure and response information becomes relevant.

```text
Disaster Type
      |
      v
Incident Location
      |
      v
Relevant Infrastructure
      |
      v
Resource Selection
      |
      v
Emergency Route
      |
      v
Live Operational Map
```

Depending on the incident, the system can consider nearby:

* Hospitals
* Shelters
* Fire stations
* Emergency facilities
* Response resources
* Disaster-affected zones

The map provides a unified visual representation of the incident and response strategy.

---

# 7. Historical Disaster Memory

SwarmAI incorporates memory into the disaster-response workflow.

```text
Current Incident
      |
      v
Historical Memory Retrieval
      |
      v
Relevant Previous Incidents
      |
      v
AI Agent Reasoning
      |
      v
Response Decision
      |
      v
Store New Incident
```

This allows future incidents to benefit from previously stored operational knowledge.

The memory layer can be extended in the future to incorporate:

* Disaster response history
* Location-specific patterns
* Weather events
* Infrastructure information
* IoT sensor observations
* Government emergency data

---

# 8. Real-Time Command Center

The SwarmAI dashboard provides a unified operational interface for monitoring the disaster response process.

### Dashboard Components

* Disaster information
* Incident severity
* AI agent status
* Agent reasoning
* Agent communication
* Emergency resources
* Intelligent map
* Response routes
* Historical context
* Real-time workflow updates
* SMS notification status

Real-time updates are delivered through WebSockets so that changes in the response workflow can be reflected on the dashboard.

---

# 9. Key Innovations

## 9.1 Context-Aware Disaster Validation

Traditional visual classification can identify what an image looks like.

SwarmAI additionally asks:

**Does this disaster make sense in the reported location and context?**

It combines:

**Image + Description + Geography**

to improve report reliability.

---

## 9.2 Multi-Agent Collaborative Response

Instead of asking a single AI system to perform every task, SwarmAI distributes responsibilities among specialized agents.

This enables:

**Specialization → Collaboration → Coordinated Decision**

---

## 9.3 Disaster-Adaptive Resource Intelligence

The system does not treat every disaster identically.

The identified disaster influences:

* Required resources
* Relevant infrastructure
* Medical requirements
* Emergency priorities
* Routing decisions

---

## 9.4 Location-Aware Emergency Routing

Emergency routing is connected to the disaster context.

The Traffic Agent considers the incident location and traffic conditions to determine an appropriate emergency response path.

---

## 9.5 Historical Memory for Better Decisions

Previous incidents can be retrieved and incorporated into the reasoning process, creating a foundation for increasingly informed disaster response.

---

## 9.6 Unified Disaster Intelligence

Instead of separate systems for:

**Detection → Resources → Traffic → Medical → Communication**

SwarmAI brings these components into a single operational workflow.

---

# 10. Expected Outcomes

SwarmAI is designed to deliver the following outcomes:

### Faster Disaster Verification

Reduce dependence on manual validation of incoming reports.

### Reduced False Responses

Use contextual and geographic consistency checks before treating reports as confirmed incidents.

### Better Situational Awareness

Provide responders with a unified real-time view of the disaster and operational response.

### Intelligent Resource Selection

Identify emergency infrastructure and resources according to the incident context.

### Improved Emergency Coordination

Enable specialized AI agents to collaborate on response decisions.

### More Informed Routing

Support emergency route planning using disaster and traffic information.

### Community Communication

Enable prototype SMS notifications for critical emergency information.

---

# 11. Future Scope

SwarmAI provides a foundation for integrating additional climate and disaster data sources.

### Potential Future Integrations

```text
IoT Sensors
     |
Weather Data
     |
Satellite Imagery
     |
Drone Intelligence
     |
Government Data
     |
Historical Disaster Data
     |
     v
       SwarmAI
     |
     v
Predictive Disaster Intelligence
```

Future development can include:

* Real-time weather feeds
* IoT-based disaster sensing
* Satellite imagery analysis
* Drone-based emergency assessment
* Predictive disaster-risk models
* Government emergency infrastructure APIs
* Community-level early warning systems
* Climate-risk forecasting
* Multilingual citizen reporting
* Large-scale regional deployment

---

# 12. Technology Stack

| Layer                         | Technologies               |
| ----------------------------- | -------------------------- |
| **Frontend**                  | React, Vite, Tailwind CSS  |
| **Map & Visualization**       | MapLibre GL, MapTiler      |
| **Backend**                   | Python, FastAPI, Uvicorn   |
| **AI / Vision**               | Groq Vision / LLM          |
| **Multi-Agent Orchestration** | LangGraph                  |
| **Database / Memory**         | MongoDB                    |
| **Knowledge Graph**           | Neo4j                      |
| **Routing**                   | NetworkX, OpenRouteService |
| **Real-Time Communication**   | WebSockets                 |
| **Notifications**             | Twilio SMS                 |
| **Image Storage**             | Cloudinary                 |

---

# 13. Project Structure

```text
swarm-ai/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── models/
│   │   ├── pages/
│   │   └── services/
│   │
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── ai-services/
│   ├── agents/
│   ├── api/
│   ├── config/
│   ├── database/
│   ├── orchestrator/
│   ├── scenarios/
│   ├── schemas/
│   ├── services/
│   ├── shared/
│   ├── websocket/
│   ├── requirements.txt
│   └── main.py
│
├── .gitignore
└── README.md
```

---

# 14. Quick Start

## Prerequisites

* Python 3.11+
* Node.js 18+
* npm
* MongoDB
* Groq API access
* MapTiler API key

Optional integrations:

* OpenRouteService
* Twilio
* Cloudinary
* Neo4j

---

## Backend Setup

```powershell
cd ai-services

python -m venv .venv

.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

Create an environment file:

```dotenv
MONGODB_URI=your_mongodb_connection_string
MONGODB_DATABASE=swarmai
GROQ_API_KEY=your_groq_api_key
ORS_API_KEY=your_openrouteservice_key
MAPTILER_KEY=your_maptiler_key
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number
ADMIN_PHONE_NUMBER=your_admin_phone_number
```

Never commit real credentials or `.env` files to GitHub.

Start the backend:

```powershell
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

Swagger:

```text
http://127.0.0.1:8000/docs
```

---

# 15. Frontend Setup

```powershell
cd frontend

npm install
```

Create:

```text
frontend/.env
```

Example:

```dotenv
VITE_BACKEND_URL=http://127.0.0.1:8000
VITE_MAPTILER_KEY=your_maptiler_key
```

Start the frontend:

```powershell
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

# 16. Main API Surfaces

The current system exposes API surfaces for:

| Endpoint                 | Purpose                                 |
| ------------------------ | --------------------------------------- |
| `/disaster/analyze`      | Disaster report analysis and validation |
| `/route`                 | Emergency route processing              |
| `/dashboard/data`        | Dashboard information                   |
| `/agents/status`         | Agent status                            |
| `/ws/disaster`           | Real-time disaster workflow updates     |
| `/uploads/...`           | Evidence image access                   |
| `/api/incidents/...`     | Incident management                     |
| `/api/notifications/...` | Notification operations                 |
| `/api/delegation/...`    | Delegation and assignment operations    |

> Exact routes may evolve as the prototype develops.

---

# 17. Testing

### Backend

```powershell
cd ai-services

python -m pytest
```

### Frontend

```powershell
cd frontend

npm run lint
npm run build
```

Testing should cover:

* Disaster validation
* Disaster classification
* Agent execution
* Agent communication
* Resource selection
* Route generation
* Memory operations
* API endpoints
* WebSocket communication

---

# 18. Why SwarmAI?

Disaster management requires more than simply detecting an emergency.

It requires answering:

**Is the report genuine?**

**What happened?**

**How severe is it?**

**What resources are needed?**

**Which infrastructure should respond?**

**What route should be taken?**

**How should responders coordinate?**

**How should communities be informed?**

SwarmAI connects these decisions into one intelligent workflow.

### From:

**Detection → Fragmented Response**

### To:

**Detection → Validation → Reasoning → Coordination → Action**

---

# 19. Impact

SwarmAI is designed to contribute toward more resilient communities by improving the speed and reliability of disaster intelligence.

Its architecture can support future applications in:

* Flood response
* Wildfire management
* Earthquake response
* Landslide monitoring
* Extreme weather events
* Public health emergencies
* Urban disaster management
* Climate-induced emergency response

---

# 20. Conclusion

**SwarmAI transforms disaster management from a fragmented and reactive process into a context-aware, collaborative and intelligent response workflow.**

By combining **multimodal validation, historical memory, specialized AI agents, location intelligence, resource selection, emergency routing and real-time communication**, the platform aims to help responders make faster and better-informed decisions.

> **Detect Faster • Respond Smarter • Protect Together**

---


