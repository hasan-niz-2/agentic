# Implementation Roadmap

## Overview

This roadmap outlines the step-by-step implementation plan for the MVP. Each phase builds on the previous one, ensuring a working system at each checkpoint.

---

## Phase 0: Project Setup (Days 1-2)

### Goals
- Repository structure established
- Development environment ready
- Basic infrastructure running

### Tasks

**Day 1: Repository and Solution Setup**
1. Create Git repository
2. Create .NET solution with four projects:
   - AgentForge.Api (Web API)
   - AgentForge.Core (Business logic)
   - AgentForge.Infrastructure (Data access, external services)
   - AgentForge.Worker (Background services)
3. Add project references (dependency hierarchy)
4. Create frontend directory with React + Vite
5. Setup .gitignore files
6. Create README.md with setup instructions

**Day 2: Infrastructure Setup**
7. Create docker-compose.yml for Postgres
8. Start Postgres container and verify connection
9. Configure Entity Framework Core in Infrastructure project
10. Create initial database migration (empty schema)
11. Test database connection from API project
12. Configure SignalR in API project
13. Add CORS configuration for frontend
14. Verify API can run and serve Swagger UI

**Deliverables**
- ✅ Git repository initialized
- ✅ .NET solution builds successfully
- ✅ Postgres running in Docker
- ✅ API can connect to database
- ✅ Frontend dev server runs

---

## Phase 1: Backend Foundation (Days 3-7)

### Goals
- Database schema created
- Basic CRUD APIs working
- SignalR hub operational

### Tasks

**Day 3: Database Schema**
1. Create Project entity model
2. Create Feature entity model
3. Configure Entity Framework DbContext
4. Generate database migration
5. Apply migration to database
6. Verify tables exist in Postgres

**Day 4: Project Management APIs**
7. Create ProjectService (business logic)
8. Create ProjectsController (REST endpoints)
9. Implement GET /api/projects (list all)
10. Implement POST /api/projects (create new)
11. Implement DELETE /api/projects/{id}
12. Test endpoints with Swagger/Postman

**Day 5: Feature Management APIs**
13. Create FeatureService (business logic)
14. Create FeaturesController (REST endpoints)
15. Implement GET /api/features?projectId={id}
16. Implement POST /api/features (create new)
17. Implement PUT /api/features/{id} (update status, title, description)
18. Implement DELETE /api/features/{id}
19. Test feature CRUD operations

**Day 6: SignalR Hub**
20. Create EventHub (SignalR hub)
21. Implement SubscribeToProject method
22. Implement basic event broadcasting
23. Test SignalR connection from browser console
24. Wire up FeatureService to emit events on CRUD operations

**Day 7: Global Settings**
25. Create SettingsService (read/write JSON file)
26. Create SettingsController (REST endpoints)
27. Implement GET /api/settings
28. Implement PUT /api/settings
29. Test settings persistence to filesystem

**Deliverables**
- ✅ Database schema created and migrated
- ✅ Project CRUD APIs working
- ✅ Feature CRUD APIs working
- ✅ SignalR hub accepts connections
- ✅ Settings API functional

---

## Phase 2: CLI Integration (Days 8-10)

### Goals
- Detect Claude Code CLI installation and authentication
- Detect GitHub CLI installation and authentication
- Provide status check APIs

### Tasks

**Day 8: CLI Detection Service**
1. Create CliDetectionService in Infrastructure
2. Implement method to check if command exists in PATH
3. Implement Claude CLI detection
4. Implement GitHub CLI detection
5. Test on different operating systems (Windows, macOS, Linux)

**Day 9: Authentication Status**
6. Implement Claude authentication check (read credentials file)
7. Implement GitHub authentication check (run `gh api user`)
8. Create CliStatus model for response
9. Test authentication detection with authenticated and unauthenticated states

**Day 10: Setup API Endpoints**
10. Create SetupController
11. Implement GET /api/setup/claude-status
12. Implement GET /api/setup/gh-status
13. Test endpoints return correct status
14. Handle errors gracefully (CLI not found, etc.)

**Deliverables**
- ✅ CLI detection logic working
- ✅ Authentication status checks working
- ✅ Setup API endpoints functional

---

## Phase 3: Agent Execution (Days 11-14)

### Goals
- Execute Claude CLI as subprocess
- Stream output in real-time via SignalR
- Save output to file on completion

### Tasks

**Day 11: Claude CLI Execution**
1. Create ClaudeCliService in Infrastructure
2. Implement method to spawn `claude` subprocess
3. Pass feature description via stdin
4. Set working directory to project path
5. Test subprocess spawning and basic output capture

**Day 12: Output Streaming**
6. Implement line-by-line output reading
7. Emit SignalR event for each output line
8. Handle subprocess exit and capture exit code
9. Test streaming with real feature execution
10. Handle cancellation (kill subprocess on user request)

**Day 13: Agent Service Orchestration**
11. Create AgentService in Core
12. Implement ExecuteFeatureAsync method
13. Update feature status to in_progress before execution
14. Call ClaudeCliService to execute
15. Update feature status to done on success
16. Update feature status to failed on error
17. Save output to .agentforge/features/{id}/agent-output.md

**Day 14: Execution API Endpoint**
18. Create POST /api/features/{id}/execute endpoint
19. Wire up to AgentService
20. Test full execution flow end-to-end
21. Verify SignalR events are broadcast correctly
22. Verify file is saved to correct location

**Deliverables**
- ✅ Claude CLI subprocess execution working
- ✅ Real-time output streaming via SignalR
- ✅ Output saved to file on completion
- ✅ Feature status updates correctly

---

## Phase 4: Frontend Setup (Days 15-17)

### Goals
- React app structure in place
- Routing configured
- API client ready
- SignalR client connected

### Tasks

**Day 15: App Structure**
1. Setup React app with TypeScript and Vite
2. Install dependencies (zustand, signalr, axios, tailwind, etc.)
3. Configure Tailwind CSS
4. Create folder structure (components, hooks, lib, routes, store)
5. Setup routing with React Router (/, /setup, /projects, /board)

**Day 16: API and SignalR Clients**
6. Create axios-based API client (lib/api-client.ts)
7. Create SignalR client (lib/signalr-client.ts)
8. Implement connection and reconnection logic
9. Test API calls to backend
10. Test SignalR connection and event reception

**Day 17: State Management**
11. Create Zustand app store (store/app-store.ts)
12. Create Zustand setup store (store/setup-store.ts)
13. Define state slices for projects, features, settings
14. Implement actions for CRUD operations
15. Wire up SignalR events to update store

**Deliverables**
- ✅ React app running on localhost:5173
- ✅ Routing configured
- ✅ API client making successful requests
- ✅ SignalR client connected and receiving events
- ✅ Zustand stores ready

---

## Phase 5: Setup Wizard (Days 18-19)

### Goals
- Setup wizard checks CLI status
- User can proceed when CLIs are ready
- Navigation to projects page on completion

### Tasks

**Day 18: Setup Views**
1. Create SetupView component (routes/setup/index.tsx)
2. Create WelcomeStep component (welcome screen)
3. Create CliStatusCheck component (shows CLI status)
4. Implement Claude CLI status display
5. Implement GitHub CLI status display
6. Add "Refresh" button to re-check status

**Day 19: Setup Flow**
7. Wire up API calls to /api/setup/claude-status
8. Wire up API calls to /api/setup/gh-status
9. Display install commands if CLI not found
10. Enable "Continue" button when all CLIs ready
11. Navigate to /projects on completion
12. Update global settings (setupComplete = true)

**Deliverables**
- ✅ Setup wizard UI complete
- ✅ CLI status checks working
- ✅ Navigation flow correct

---

## Phase 6: Projects Page (Days 20-21)

### Goals
- List all projects from database
- Create new project via modal
- Navigate to board on project selection

### Tasks

**Day 20: Projects View**
1. Create ProjectsView component (routes/projects/index.tsx)
2. Create ProjectCard component
3. Display list of projects from Zustand store
4. Fetch projects on component mount (API call)
5. Handle empty state (no projects yet)

**Day 21: New Project Modal**
6. Create NewProjectModal component
7. Form fields: name (text), path (text with folder picker hint)
8. Implement form validation (name required, path exists)
9. Wire up POST /api/projects on form submit
10. Close modal and update project list on success
11. Navigate to /board with projectId on click

**Deliverables**
- ✅ Projects list displaying correctly
- ✅ New project modal working
- ✅ Navigation to board on project click

---

## Phase 7: Kanban Board (Days 22-26)

### Goals
- Three-column Kanban board rendering
- Feature cards display correctly
- Drag-and-drop working
- Add feature modal functional

### Tasks

**Day 22: Board Layout**
1. Create BoardView component (routes/board/index.tsx)
2. Create Column component (three columns: Backlog, In Progress, Done)
3. Fetch features for current project on mount
4. Group features by status
5. Render columns with feature cards

**Day 23: Feature Cards**
6. Create FeatureCard component
7. Display title or description preview
8. Display status badge
9. Add "Implement" button (only for backlog features)
10. Click card to show details (simple modal for now)

**Day 24: Drag-and-Drop**
11. Install @dnd-kit/core and @dnd-kit/sortable
12. Wrap board in DndContext
13. Make columns droppable
14. Make feature cards draggable
15. Handle onDragEnd event
16. Update feature status via API (PUT /api/features/{id})
17. Optimistic UI update

**Day 25: Add Feature Modal**
18. Create AddFeatureModal component
19. Form fields: title (optional), description (required textarea)
20. Implement form validation
21. Wire up POST /api/features on submit
22. Close modal on success
23. Feature appears in Backlog column via SignalR event

**Day 26: Board Polish**
24. Add floating action button for "Add Feature"
25. Implement keyboard shortcut (N key)
26. Add loading states
27. Add error handling
28. Polish drag-and-drop animations

**Deliverables**
- ✅ Kanban board displaying features
- ✅ Drag-and-drop status updates working
- ✅ Add feature modal creating features
- ✅ Real-time updates via SignalR

---

## Phase 8: Agent Execution UI (Days 27-30)

### Goals
- User can click "Implement" to execute feature
- Real-time streaming output displayed
- Feature status updates automatically

### Tasks

**Day 27: Agent Output Modal**
1. Create AgentOutputModal component
2. Full-screen or large modal layout
3. Monospace text area for output
4. Auto-scroll to bottom as output arrives
5. Loading state while agent is running

**Day 28: Execution Flow**
6. Wire up "Implement" button to POST /api/features/{id}/execute
7. Open modal on click
8. Subscribe to SignalR events (feature_started, feature_progress, feature_complete)
9. Append lines to output as events arrive
10. Update feature status in store on completion

**Day 29: Cancellation and Errors**
11. Add "Cancel" button to modal
12. Implement cancellation API (DELETE /api/features/{id}/execution)
13. Handle feature_failed event
14. Display error message in modal
15. Test cancellation mid-execution

**Day 30: Output Viewing**
16. Add "View Output" option to feature card context menu
17. Fetch saved agent-output.md file from backend
18. Display in read-only modal
19. Format markdown for better readability

**Deliverables**
- ✅ Agent execution triggered from UI
- ✅ Real-time output streaming to modal
- ✅ Cancellation working
- ✅ Saved output viewable after completion

---

## Phase 9: Testing and Polish (Days 31-35)

### Goals
- End-to-end testing of all flows
- Bug fixes and edge case handling
- UI polish and UX improvements

### Tasks

**Day 31: End-to-End Testing**
1. Test full setup wizard flow
2. Test project creation and deletion
3. Test feature creation and deletion
4. Test feature execution end-to-end
5. Test drag-and-drop status changes
6. Document any bugs found

**Day 32: Bug Fixes**
7. Fix critical bugs from testing
8. Fix UI layout issues
9. Fix API error handling
10. Fix SignalR reconnection issues

**Day 33: Edge Cases**
11. Handle no projects state
12. Handle no features state
13. Handle CLI not installed
14. Handle CLI not authenticated
15. Handle network errors gracefully
16. Handle long-running executions (timeout handling for future)

**Day 34: UI Polish**
17. Add loading spinners for all async operations
18. Add success/error toasts
19. Improve error messages (user-friendly)
20. Add empty state illustrations
21. Polish animations and transitions

**Day 35: Documentation**
22. Write user guide (how to use the app)
23. Write developer guide (how to run locally)
24. Document API endpoints
25. Create demo video or screenshots
26. Prepare for user testing

**Deliverables**
- ✅ All major bugs fixed
- ✅ Edge cases handled
- ✅ UI polished and user-friendly
- ✅ Documentation complete

---

## Post-MVP: Iteration and Feedback

### Week 7: User Testing
- Invite 5-10 users to test the MVP
- Collect feedback via surveys and interviews
- Observe users performing tasks
- Identify pain points and confusion

### Week 8: Prioritization
- Analyze feedback and usage data
- Prioritize features for Phase 2
- Update roadmap based on learnings
- Decide on next milestone (auto mode? plan approval? code review?)

### Week 9+: Phase 2 Development
- Begin implementing highest-priority features
- Continue iterating based on user feedback

---

## Risk Mitigation Plan

### Technical Risks

**Risk**: SignalR connection drops during long executions
- **Mitigation**: Implement reconnection logic, buffer events on backend

**Risk**: Claude CLI output format changes
- **Mitigation**: Abstract CLI output parsing, easy to update

**Risk**: Database migration fails in production
- **Mitigation**: Test migrations in staging environment, keep backups

**Risk**: Large agent outputs crash browser
- **Mitigation**: Implement pagination or truncation for very long outputs

### Schedule Risks

**Risk**: Frontend development takes longer than expected
- **Mitigation**: Simplify UI, use pre-built component library (shadcn/ui)

**Risk**: CLI integration more complex than anticipated
- **Mitigation**: Allocate buffer days, consider fallback to API keys

**Risk**: Testing reveals major architectural issues
- **Mitigation**: Start testing early (Day 20), iterate quickly

---

## Success Metrics

### Day 35 Goals
- ✅ Setup wizard completes successfully for new user
- ✅ User can create project in under 30 seconds
- ✅ User can create and execute feature in under 2 minutes
- ✅ Real-time output latency under 200ms
- ✅ No data loss or corruption during execution
- ✅ Zero critical bugs in happy path

### Quality Metrics
- Unit test coverage: 60%+ (Core and Infrastructure projects)
- Integration test coverage: Key API endpoints tested
- E2E test: One full user flow automated
- Code review: All PRs reviewed by peer
- Documentation: README, API docs, user guide complete

---

## Team Responsibilities

### Backend Developer
- Phases 1, 2, 3 (APIs, CLI integration, agent execution)
- Database schema and migrations
- SignalR hub implementation
- Code review for frontend PRs

### Frontend Developer
- Phases 4, 5, 6, 7, 8 (React app, UI components)
- State management and API integration
- Real-time event handling
- UI polish and animations

### Full-Stack Developer (Solo)
- All phases sequentially
- Testing and bug fixes
- Documentation
- DevOps (Docker, deployment)

**Note**: For solo developer, timeline extends to 7-9 weeks for MVP completion.

---

## Next Steps After MVP

### Immediate (Week 7-8)
- User testing and feedback collection
- Bug fixes and stability improvements
- Documentation updates

### Short-term (Month 3-4)
- Auto mode implementation
- Plan approval workflow
- Cursor CLI integration
- Dependency resolution

### Medium-term (Month 5-6)
- Code review feature
- Worktree isolation
- Multiple AI model support
- Custom themes

### Long-term (Month 7+)
- Multi-user support
- Team collaboration
- Advanced security (sandboxing)
- Cloud deployment
