# Architecture Overview

## System Architecture

### High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                             │
│  React + Vite + TypeScript + Zustand + SignalR              │
│                                                              │
│  - Setup Wizard                                             │
│  - Projects Dashboard                                       │
│  - Kanban Board                                             │
│  - Real-time Agent Output                                   │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   │ REST API + SignalR WebSocket
                   │
┌──────────────────▼──────────────────────────────────────────┐
│                      Backend API                             │
│        ASP.NET Core Web API + SignalR Hub                    │
│                                                              │
│  - Project Management                                       │
│  - Feature CRUD                                             │
│  - CLI Status Checks                                        │
│  - Event Broadcasting                                       │
└──────────────────┬──────────────────────────────────────────┘
                   │
        ┌──────────┼──────────┐
        │          │           │
        ▼          ▼           ▼
┌───────────┐ ┌─────────┐ ┌──────────────┐
│ Postgres  │ │  Files  │ │  Background  │
│ Database  │ │ System  │ │   Workers    │
│           │ │         │ │              │
│ Projects  │ │ Agent   │ │  Auto Mode   │
│ Features  │ │ Output  │ │  Pipeline    │
│ Plans     │ │ Context │ │  Execution   │
└───────────┘ └─────────┘ └──────────────┘
```

---

## Core Components

### 1. Frontend Layer

**Technology Stack**
- React 19 with TypeScript
- Vite for build tooling
- Zustand for state management
- SignalR client for real-time updates
- Tailwind CSS for styling
- @dnd-kit for drag-and-drop

**Key Views**
- Setup Wizard (CLI verification)
- Projects Dashboard (project selection)
- Kanban Board (feature management)
- Agent Output Modal (real-time execution view)

**State Management**
- Global app state (Zustand)
- Setup state (CLI status)
- Current project state
- Real-time event handling

### 2. Backend API Layer

**Technology Stack**
- ASP.NET Core 10 Web API
- SignalR for real-time communication
- Entity Framework Core for database access

**Controllers**
- ProjectsController (CRUD operations)
- FeaturesController (CRUD + execute)
- SetupController (CLI status checks)
- SettingsController (global settings)

**SignalR Hub**
- EventHub (broadcasts real-time events)
- Event types: feature_started, feature_progress, feature_complete

### 3. Background Workers

**Technology Stack**
- .NET Hosted Services (IHostedService)
- Background task processing

**Workers**
- AutoModeWorker (autonomous feature execution)
- PipelineWorker (verification steps)

### 4. Data Layer

**Postgres Database**
- Projects table
- Features table
- FeatureDependencies table
- PlanSpecs table
- AuditLogs table (optional)

**File System Storage**
- Global settings: `~/.agentforge/settings.json`
- Agent output: `{project}/.agentforge/features/{id}/agent-output.md`
- Context files: `{project}/.agentforge/context/`

### 5. CLI Integration Layer

**Supported CLIs**
- Claude Code CLI (claude)
- Cursor CLI (cursor-agent)
- GitHub CLI (gh)

**Integration Pattern**
- Detect CLI installation (check PATH)
- Verify authentication status
- Spawn subprocess for execution
- Stream JSONL output
- Parse and normalize events

---

## Data Flow

### Feature Creation Flow

```
User clicks "Add Feature"
    ↓
Frontend: Show AddFeatureModal
    ↓
User enters title + description
    ↓
POST /api/features/create
    ↓
Backend: FeatureService.CreateAsync()
    ↓
Save to Postgres (projects table)
    ↓
SignalR: Broadcast "features:changed" event
    ↓
Frontend: Zustand store updates
    ↓
Board UI re-renders with new card
```

### Feature Execution Flow

```
User clicks "Implement" button
    ↓
POST /api/features/{id}/execute
    ↓
Backend: AgentService.ExecuteAsync()
    ↓
Update feature.status = "in_progress"
    ↓
SignalR: Broadcast "feature_started" event
    ↓
Frontend: Show AgentOutputModal
    ↓
Spawn Claude CLI subprocess
    ↓
Stream JSONL output line by line
    ↓
For each output line:
    - SignalR: Broadcast "feature_progress" event
    - Frontend: Append to output modal
    ↓
CLI process exits
    ↓
Update feature.status = "done"
Save agent output to file
    ↓
SignalR: Broadcast "feature_complete" event
    ↓
Frontend: Update board, close modal
```

### Real-Time Event Flow

```
Backend Service emits event
    ↓
SignalR Hub receives event
    ↓
Hub broadcasts to all connected clients
    ↓
Frontend SignalR client receives event
    ↓
Event handler updates Zustand store
    ↓
React components re-render automatically
```

---

## Authentication Strategy

### CLI-First Approach

**Priority Order**
1. Check for authenticated CLI (claude login, gh auth login)
2. Fall back to API keys (stored in settings)
3. Prompt user to authenticate if neither exists

**Claude Code CLI**
- Check authentication: Read `~/.claude/.credentials.json`
- Detection: Look for `claude` command in PATH
- Usage: Spawn subprocess with authenticated session

**Cursor CLI**
- Check authentication: Read `~/.cursor/credentials.json`
- Detection: Look for `cursor-agent` command in PATH
- Usage: Spawn subprocess with authenticated session

**GitHub CLI**
- Check authentication: Run `gh api user`
- Detection: Look for `gh` command in PATH
- Usage: All git operations via `gh` commands

**Fallback: API Keys**
- Stored in: `~/.agentforge/credentials.json`
- Only used if CLI not available
- Optional for users who prefer direct API access

---

## File Storage Structure

### Global Application Data

**Location**: `~/.agentforge/` (or `%APPDATA%/agentforge/` on Windows)

```
~/.agentforge/
├── settings.json              # Global user settings
├── credentials.json           # Optional API keys (fallback)
└── logs/                      # Application logs
    └── app.log
```

### Per-Project Data

**Location**: `{projectPath}/.agentforge/`

```
{projectPath}/.agentforge/
├── features/                  # Feature execution outputs
│   └── {featureId}/
│       ├── agent-output.md    # Human-readable summary
│       └── raw-output.jsonl   # Debug output (optional)
├── context/                   # AI context files
│   ├── CLAUDE.md              # Project instructions
│   └── README.md              # Project documentation
└── settings.json              # Project-specific settings
```

---

## Security Considerations

### MVP (Minimal Security)
- No sandboxing (agent runs with full file system access)
- No resource limits (CPU, memory, network)
- Trust-based model (assumes authenticated user)

### Future Enhancements
- Docker container execution
- Resource limits (cgroups)
- Network isolation
- File system whitelist
- Audit logging
- Permission system

---

## Scalability Considerations

### Current Architecture
- Single-user desktop application
- Local Postgres database
- File-based storage for outputs

### Future Multi-User Support
- Shared Postgres instance
- Authentication/authorization layer
- Multi-tenancy (project isolation)
- Collaboration features (shared projects)
- Cloud storage for outputs (S3, Azure Blob)

---

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend | React 19 + Vite | UI framework |
| State Management | Zustand | Client-side state |
| Styling | Tailwind CSS | Utility-first CSS |
| Real-time | SignalR Client | WebSocket communication |
| Backend | ASP.NET Core 10 | REST API + WebSocket server |
| Background Jobs | .NET Hosted Services | Autonomous execution |
| Database | PostgreSQL 17 | Relational data storage |
| ORM | Entity Framework Core | Database access |
| AI Integration | CLI Subprocesses | Claude, Cursor execution |
| Git Integration | GitHub CLI | Git operations |
| Containerization | Docker Compose | Local development |

---

## Deployment Architecture

### Development Environment
- Frontend: Vite dev server (http://localhost:5173)
- Backend: Kestrel (http://localhost:5000)
- Database: Docker Postgres (localhost:5432)

### Production Deployment (Future)
- Frontend: Static files served by nginx
- Backend: Deployed as Docker container
- Database: Managed Postgres (Azure, AWS RDS)
- Reverse proxy: nginx or cloud load balancer

---

## Monitoring and Observability

### MVP
- Console logging (structured logging)
- Basic error tracking

### Future
- Application Insights / Serilog
- Distributed tracing (OpenTelemetry)
- Metrics (Prometheus)
- Dashboards (Grafana)
- Error tracking (Sentry)

---

## Key Design Decisions

### Why SignalR over raw WebSocket?
- Automatic reconnection handling
- Fallback to long-polling
- Built-in group/broadcast support
- Type-safe client generation
- Better developer experience

### Why Postgres over file-based storage?
- Better query performance (filtering, sorting)
- Transaction safety
- Concurrent access support
- Relational integrity (foreign keys)
- Future multi-user support

### Why CLI-first authentication?
- Zero configuration for users
- Leverages existing developer workflow
- No credential management burden
- Seamless integration with Claude Code, Cursor
- Better security (no API keys in config files)

### Why monorepo over separate repos?
- Simpler development workflow
- Single version control
- Easier to keep frontend/backend in sync
- Reduced complexity for MVP
- Can split later if needed

---

## Evolution Path

### Phase 1: MVP (Current Spec)
- Basic Kanban board
- Single project support
- Manual feature execution
- Claude CLI integration only

### Phase 2: Enhanced Features
- Auto mode (continuous execution)
- Plan approval workflow
- Dependency resolution
- Multiple AI providers

### Phase 3: Code Review
- Import PRs from GitHub
- AI-powered code analysis
- Security vulnerability detection
- Review comment tracking

### Phase 4: Enterprise
- Multi-user support
- Team collaboration
- Cloud deployment
- SSO integration
- Advanced security (sandboxing)
