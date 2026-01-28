# MVP Specification

## Objective

Build a minimal viable product that demonstrates core value: autonomous feature implementation with a visual Kanban interface. The MVP focuses on getting a working end-to-end flow with minimal features, deferring nice-to-have capabilities for future iterations.

---

## Guiding Principles

### 1. Simplicity First
- Single AI model (Claude Code CLI only)
- Basic three-column Kanban (Backlog, In Progress, Done)
- No worktree isolation (execute in main project directory)
- No auto mode (manual execution only)
- No plan approval (execute immediately)

### 2. Working End-to-End
- User can create a project
- User can create a feature
- User can execute a feature with AI agent
- User sees real-time output
- Feature status updates automatically

### 3. CLI-First Philosophy
- Assumes Claude Code CLI is already authenticated
- No API key management in MVP
- Show setup wizard with CLI status check

### 4. File-Light Database-Heavy
- Projects and features in Postgres
- Agent output saved to files
- No complex file storage structures

---

## In Scope

### 1. Setup Wizard

**Purpose**: Verify that required CLIs are installed and authenticated

**Steps**
1. **Welcome Screen**: Brief introduction, "Get Started" button
2. **CLI Check**:
   - Check if Claude Code CLI is installed
   - Check if Claude CLI is authenticated
   - Check if GitHub CLI is installed
   - Check if GitHub CLI is authenticated
   - Show install commands if missing
   - "Refresh" button to re-check status
   - "Continue" button (enabled when all required CLIs ready)

**Required CLIs**
- Claude Code CLI (required for AI agent)
- GitHub CLI (required for git operations)

**UI Components**
- Welcome card with branding
- CLI status cards (installed ✓/✗, authenticated ✓/✗)
- Install command display with copy button
- Refresh button to re-check
- Navigation to projects page on completion

---

### 2. Project Management

**Project Dashboard**
- List all projects in database
- Show project name, path, last opened date
- "New Project" button
- Click project card to open (navigates to board)

**Create Project Flow**
1. Click "New Project" button
2. Modal opens with form:
   - Project name (text input, required)
   - Project path (folder picker or text input, required)
   - Validate path exists and is a directory
3. Click "Create"
4. Backend:
   - Insert project into Postgres
   - Create `.agentforge/` directory in project path
   - Create `.agentforge/features/` subdirectory
   - Initialize settings file (optional)
5. Navigate to board view for new project

**Data Stored**
- Project ID (UUID)
- Project name
- Project path (absolute)
- Created timestamp
- Last opened timestamp

---

### 3. Kanban Board

**Board Layout**
- Three columns: Backlog, In Progress, Done
- Each column shows feature cards
- Drag-and-drop to move features between columns
- "Add Feature" button (floating action button)

**Feature Card**
- Title (or auto-generated from description if no title)
- Description preview (first 100 characters)
- Status badge (icon for backlog/in_progress/done)
- "Implement" button (only on backlog cards)
- Click card to view full details modal

**Add Feature Flow**
1. Click "Add Feature" button
2. Modal opens with form:
   - Title (text input, optional)
   - Description (textarea, required, 1-5000 characters)
3. Click "Create"
4. Backend:
   - Insert feature into Postgres with status="backlog"
   - Create feature directory: `.agentforge/features/{featureId}/`
5. Frontend:
   - Real-time update via SignalR
   - New card appears in Backlog column

**Drag-and-Drop**
- User drags feature card to different column
- Frontend updates feature status locally
- API call: PUT /api/features/{id} with new status
- SignalR broadcasts change to all clients

**Data Stored per Feature**
- Feature ID (UUID)
- Project ID (foreign key)
- Title (optional)
- Description (required)
- Status (backlog | in_progress | done)
- Priority (default: 0)
- Created timestamp
- Started timestamp (when moved to in_progress)
- Completed timestamp (when moved to done)

---

### 4. Agent Execution

**Execution Trigger**
- User clicks "Implement" button on feature card
- Feature status changes to "in_progress"
- Agent output modal opens

**Agent Output Modal**
- Full-screen or large modal
- Shows real-time streaming output from agent
- Output displayed as plain text (monospace font)
- Auto-scrolls to bottom as new output arrives
- "Cancel" button to abort execution
- "Close" button (disabled while running, enabled on completion)

**Backend Execution Flow**
1. Receive POST /api/features/{id}/execute
2. Update feature status to "in_progress"
3. Broadcast SignalR event: "feature_started"
4. Spawn Claude CLI subprocess:
   - Command: `claude` (uses authenticated session)
   - Working directory: project path
   - Input: Feature description via stdin
5. Stream subprocess output line-by-line:
   - For each line: Broadcast SignalR event "feature_progress" with line content
6. On completion:
   - Save output to `.agentforge/features/{id}/agent-output.md`
   - Update feature status to "done"
   - Set completed timestamp
   - Broadcast SignalR event: "feature_complete"

**Real-Time Updates**
- SignalR connection established on page load
- Frontend subscribes to project-specific channel
- Events received:
  - `feature_started`: Show modal, clear output
  - `feature_progress`: Append line to output
  - `feature_complete`: Enable close button, update card status
  - `feature_failed`: Show error, enable close button

---

### 5. CLI Integration

**Claude Code CLI**
- Detection: Check if `claude` command exists in PATH
- Authentication check: Attempt to read `~/.claude/.credentials.json` or run `claude login status`
- Execution: Spawn subprocess with project path as working directory
- Output format: Assume plain text output (no JSONL parsing in MVP)

**GitHub CLI**
- Detection: Check if `gh` command exists in PATH
- Authentication check: Run `gh api user` and check exit code
- Not actively used in MVP (reserved for future PR creation)

---

## Out of Scope (Future Versions)

### Deferred to Phase 2
- Auto mode (continuous autonomous execution)
- Plan approval workflow
- Cursor CLI integration
- Multiple AI models (OpenAI, Codex)
- Dependency resolution between features
- Worktree isolation
- Feature images/attachments
- Custom themes (use default dark theme)
- Keyboard shortcuts

### Deferred to Phase 3
- Code review functionality
- PR import from GitHub
- Security scanning
- Pipeline verification (tests, linting)

### Deferred to Phase 4
- Multi-user support
- Team collaboration
- Sandboxed container execution
- Advanced security features
- SSO integration

---

## Data Schema (Postgres)

### Projects Table

```
Column         | Type      | Constraints
---------------|-----------|---------------------------
id             | UUID      | PRIMARY KEY
name           | TEXT      | NOT NULL
path           | TEXT      | NOT NULL
created_at     | TIMESTAMP | NOT NULL DEFAULT NOW()
last_opened    | TIMESTAMP | NULL
```

### Features Table

```
Column         | Type      | Constraints
---------------|-----------|---------------------------
id             | UUID      | PRIMARY KEY
project_id     | UUID      | NOT NULL, FOREIGN KEY (projects.id) ON DELETE CASCADE
title          | TEXT      | NULL
description    | TEXT      | NOT NULL
status         | TEXT      | NOT NULL DEFAULT 'backlog'
priority       | INTEGER   | NOT NULL DEFAULT 0
created_at     | TIMESTAMP | NOT NULL DEFAULT NOW()
started_at     | TIMESTAMP | NULL
completed_at   | TIMESTAMP | NULL
summary        | TEXT      | NULL
error          | TEXT      | NULL
```

**Status Values**: backlog, in_progress, done

**Indexes**
- project_id (for filtering features by project)
- status (for filtering by status)
- priority (for sorting)

---

## File Storage Structure

### Global Settings

**Location**: `~/.agentforge/settings.json`

**Contents**
```
{
  "Version": 1,
  "SetupComplete": true,
  "Theme": "dark",
  "CurrentProjectId": "uuid-here"
}
```

### Per-Project Storage

**Location**: `{projectPath}/.agentforge/`

**Structure**
```
{projectPath}/.agentforge/
└── features/
    └── {featureId}/
        └── agent-output.md    # Saved after execution
```

**Agent Output File Format**
```
# Feature: {title or first 50 chars of description}

## Description
{full description}

## Execution Output
{raw output from Claude CLI}

## Completed At
{timestamp}
```

---

## API Endpoints

### Setup
- GET /api/setup/claude-status → Returns CLI detection and auth status
- GET /api/setup/gh-status → Returns GitHub CLI status

### Projects
- GET /api/projects → List all projects
- POST /api/projects → Create new project
- GET /api/projects/{id} → Get project details
- DELETE /api/projects/{id} → Delete project

### Features
- GET /api/features?projectId={id} → List features for project
- POST /api/features → Create new feature
- GET /api/features/{id} → Get feature details
- PUT /api/features/{id} → Update feature (status, title, description)
- DELETE /api/features/{id} → Delete feature
- POST /api/features/{id}/execute → Execute feature with AI agent

### Settings
- GET /api/settings → Get global settings
- PUT /api/settings → Update global settings

---

## SignalR Events

### Hub: /hubs/events

**Client → Server**
- `SubscribeToProject(projectId)` → Subscribe to project-specific events
- `UnsubscribeFromProject(projectId)` → Unsubscribe

**Server → Client**
- `feature_started` → { featureId, timestamp }
- `feature_progress` → { featureId, line, timestamp }
- `feature_complete` → { featureId, status, timestamp }
- `feature_failed` → { featureId, error, timestamp }
- `features_changed` → { features[] } (for CRUD operations)

---

## User Flows

### First-Time User Flow

1. Launch application → Navigate to /setup
2. See welcome screen → Click "Get Started"
3. See CLI status checks:
   - Claude Code CLI: Not installed → Show install command
   - User installs Claude CLI
   - User clicks "Refresh" → Status shows installed + authenticated
   - GitHub CLI: Already installed and authenticated ✓
4. Click "Continue" → Navigate to /projects
5. See empty project list → Click "New Project"
6. Enter project details → Click "Create"
7. Navigate to /board → See empty Kanban board
8. Click "Add Feature" → Enter description → Click "Create"
9. See feature card in Backlog column
10. Click "Implement" → Agent modal opens, streaming output
11. Wait for completion → Feature moves to Done column
12. Click card to view output → See markdown summary

---

## Success Criteria

### Functional Requirements
✅ User can create a project
✅ User can create a feature
✅ User can execute a feature with AI agent
✅ User sees real-time streaming output
✅ Feature status updates automatically (backlog → in_progress → done)
✅ Agent output saved to markdown file
✅ User can view agent output after completion

### Non-Functional Requirements
✅ Setup wizard completes in under 1 minute
✅ Feature execution starts within 2 seconds
✅ Real-time output latency under 100ms
✅ No crashes or data loss during execution
✅ Responsive UI (no blocking operations)

---

## Technical Constraints

### Authentication
- Assumes Claude Code CLI already authenticated (`claude login`)
- Assumes GitHub CLI already authenticated (`gh auth login`)
- No API key input or storage in MVP
- No OAuth flows

### AI Model
- Claude Code CLI only (no Cursor, OpenAI, etc.)
- Uses default model from CLI (likely claude-sonnet)
- No model selection in UI

### Git Operations
- No git integration in MVP (agent makes changes, user commits manually)
- No worktree isolation
- No automatic branching
- No PR creation

### Execution Environment
- Agent runs in project directory (no sandboxing)
- No resource limits (CPU, memory)
- No timeout limits
- No retry logic on failure

### Error Handling
- Basic error display in UI
- Log errors to console
- No structured error categories
- No automatic recovery

---

## Development Timeline

### Week 1: Foundation
- Setup .NET solution structure
- Create Postgres database and migrations
- Implement Project and Feature CRUD APIs
- Setup SignalR hub

### Week 2: Frontend Foundation
- Setup React + Vite app
- Implement routing (setup, projects, board)
- Create API client and SignalR client
- Setup Zustand stores

### Week 3: Setup Wizard + Projects
- Build CLI status check components
- Implement setup wizard flow
- Build projects dashboard
- Implement create project flow

### Week 4: Kanban Board
- Build board layout with columns
- Implement drag-and-drop
- Create feature cards
- Implement add feature modal

### Week 5: Agent Execution
- Implement CLI detection service
- Build agent execution service
- Implement real-time streaming via SignalR
- Build agent output modal

### Week 6: Testing and Polish
- End-to-end testing
- Bug fixes
- UI polish (loading states, error messages)
- Documentation

**Total Duration**: 6 weeks

---

## Risks and Mitigations

### Risk: Claude CLI not widely adopted
**Mitigation**: Add fallback to Anthropic API with API key in Phase 2

### Risk: Real-time streaming is unreliable
**Mitigation**: Implement reconnection logic in SignalR client, buffer messages on backend

### Risk: User creates project in invalid directory
**Mitigation**: Validate directory exists and has write permissions before creating project

### Risk: Agent execution hangs indefinitely
**Mitigation**: Add timeout and cancel button in UI (timeout in Phase 2)

### Risk: Postgres connection issues
**Mitigation**: Use connection pooling, retry logic, graceful degradation

---

## Deployment Plan

### Local Development
- Docker Compose for Postgres
- Frontend: Vite dev server (http://localhost:5173)
- Backend: Kestrel (http://localhost:5000)
- SignalR: WebSocket on same port as API

### Production (Future)
- Frontend: Static files on CDN or nginx
- Backend: Docker container on cloud platform
- Database: Managed Postgres (Azure, AWS, GCP)
- SSL/TLS for WebSocket connections

---

## Post-MVP Evaluation

### Key Questions
1. Do users find the Kanban workflow intuitive?
2. Is the real-time output streaming reliable?
3. Do users trust the AI agent's implementation?
4. What features are most requested?
5. Are users willing to authenticate via CLI?

### Metrics to Track
- Number of projects created
- Number of features executed
- Success rate of agent executions
- Time to first successful execution
- User retention (7-day, 30-day)
- Setup wizard completion rate

### Decision Points
- Add auto mode if users request autonomous execution
- Add plan approval if users want more control
- Add Cursor/OpenAI if users request alternative models
- Add code review if users want PR analysis
